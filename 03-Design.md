# 03 System Design

- Scope: Full target across slices S0 to S8, counterpart to wiki `02-Architecture`.
- Sources: Issues #1 to #15 plus `docs/database.md` plus `docs/llm-service.md` plus `docs/memory.md` plus `docs/docker.md` plus `docs/observability.md` plus `docs/configuration.md`.
- Last updated: 2026-10-21
- Status: Active

## Overview

Fresh clones need a path from dev-machine greeting to full-stack production without re-architecture.
This document applies the 02 constraints to real infrastructure across slices S0 to S8.
Software architecture lives in wiki `02-Architecture`, per-module detail in its section 5.5 cards, task split in wiki `04-Plan`.

---

## Document Navigation

| Sections | Content | Audience |
|----------|---------|----------|
| 1-2 | Capacity, SLOs, data and storage | Architects,developers |
| 3-5 | Caching, concurrency, resilience | Developers |
| 6-8 | Topology, operability, security boundaries | DevOps, SRE |
| 9 | Scale risks and open items | Tech leads, architects |

---

## 1. Capacity and SLOs

- Load starts at one developer plus Studio in S0 and grows to HTTP clients in S1 and the full stack in S8.
- No serving load numbers are locked in S0 because no serving path exists yet beyond the dev server.
- Latency budget for the model layer is 60 seconds total via `LLM_TOTAL_TIMEOUT_SECONDS` with per-model backoff from 2 to 10 seconds.
- The unit gate stays fast with fake models and fixed state and no network.

| SLO | Target | Verified by |
|-----|--------|-------------|
| Fresh install plus default gate | Pass with no network stores | 06 gate in S0 per wiki 04-Plan T1 |
| Studio greeting | Reply on a fresh thread | 06 smoke in S0 per wiki 04-Plan T3 |
| HTTP chat | Both invoke and stream delegate to the loop | 06 journeys in S7a |
| Thread resume | Prior messages return after restart | 06 journeys in S7a |
| Fallback survival | Retry plus fallback keeps tool ability on provider errors | 06 journeys in S7a |
| Stack bring-up | One command brings all services healthy | 06 gate in S8 |

- S0 rows are verifiable now and the rest stay planned per slice until 06-Review-QA exists.

---

## 2. Data and Storage

- Engine is Postgres plus pgvector extension for app rows plus checkpoints plus embeddings.
- Current truth is plain `postgres:15-alpine` with no vector extension yet per `docker-compose.yml:1`.
- Checkpointer is AsyncPostgresSaver per thread identifier injected through `make_the_agent` via lifespan, landed in S2a.
- App rows are User plus Session owned by Alembic, tables landed in S2a with identity scopes in S4.
- Vectors are memory embeddings owned by the memory layer, landing in S2b.
- Migration rule is Alembic owns app tables only and excludes `checkpoints` plus `checkpoint_blobs` plus `checkpoint_writes` plus `checkpoint_migrations` plus vector tables.
- Consistency is single primary with no replica planned in this round.
- Ownership plus retention per entity lives in wiki `02-Architecture` section 5.4.
- S1 adds no stores and settings load from the environment only.

---

## 3. Caching

- Layers are a shared cache front with a local in-memory TTL fallback for single-instance runs.
- Keys follow `memory:{user_id}:{query_hash}` so recall stays scoped per requesting end user.
- TTL comes from `CACHE_TTL_SECONDS` with a 60 second default.
- Only successful non-empty recall is cached and errors are never cached.
- S0 runs with no cache and recall lands in S2b.

---

## 4. Concurrency and Messaging

- Tool calls run concurrently per turn with results fed back into the loop in S3.
- Ticket summarization fans out to parallel workers for sentiment plus urgency plus category merged by an aggregator in S5c.
- Memory writes run in the background after the reply, owned by the loop with failures logged and ignored in S2b.
- The grader loop carries a guard below 3 iterations that accepts the last draft in S5d.
- S0 runs a single greeting turn with no shared mutable state so turns stay isolated.

---

## 5. Resilience

- Per-model retries use `MAX_LLM_CALL_RETRIES` of 3 with exponential backoff from 2 to 10 seconds plus jitter, landed in S3 with provider clients at `max_retries` 0.
- Retryable errors are rate limit plus timeout plus API errors and non-retryable errors fail fast.
- Fallback walks the registry circularly once in registry order then raises a clear `RuntimeError`.
- Tool bindings reattach on every model switch and structured output chaining repeats on every retry.
- Total budget is `LLM_TOTAL_TIMEOUT_SECONDS` of 60 seconds for the whole call.
- Degradation answers unknown for off-policy questions in S5a and reports `MEMORY_DEGRADED` while the reply stays correct.
- S0 calls no downstream Module so invalid input fails fast with `ValueError` and no degradation path exists yet.

---

## 6. Deployment Topology

```mermaid
graph TB
    subgraph planned[Planned full stack]
        app[App on 8000]
        db[(Postgres plus pgvector on 5432)]
        valkey[(Shared cache on 6379)]
        prom[Prometheus on 9090]
        graf[Grafana on 3000]
    end

    app --> db
    app --> valkey
    prom --> app
    graf --> prom
```

| Service | Port | Purpose |
|---------|------|---------|
| App | 8000 | HTTP layer |
| Postgres plus pgvector | 5432 | App rows plus checkpoints plus embeddings |
| Shared cache | 6379 | Memory recall front |
| Prometheus | 9090 | Metrics scrape target |
| Grafana | 3000 | Latency and error dashboards |

- Current truth is a single Postgres service on 5432 and app plus cache plus metrics plus dashboards land with S8.
- Per-stage env files select behavior and compose hostnames differ from localhost dev.
- S0 topology is the dev machine only with `uv sync` plus `langgraph dev`.
- S1 topology is the local app via uvicorn plus the loop in-process with no containers yet.
- Rollout staging plus rollback detail lives in future 07-Staging and 08-Release, not here.

---

## 7. Operability

- Logs are readable console output in development and structured JSON in production with request plus session context on every line.
- Metrics expose request plus model plus store signals at `GET /metrics` for Prometheus starting in S6.
- Traces record inputs plus outputs plus usage plus latency plus model identity for every model call starting in S6.
- LangSmith covers local runs and Langfuse is the planned long term backend with `LANGFUSE_TRACING_ENABLED=false` for offline work.
- Traces feed the eval runner starting in S7b.
- Slow-request profiles stay debug only and join to logs and traces by request identifier.
- S1 starts structured logs with request plus session context and echoes the request identifier on every response.
- S0 observability is dev-server stdout only.

---

## 8. Security Boundaries

- Network is localhost dev server only in S0 and full-stack boundaries land in S8.
- Secrets come from the environment only with `.env` never committed and nothing baked into image layers.
- Scopes split user tokens for session management from session tokens for chat, enforced per route starting in S4.
- Auth endpoints carry rate limits against brute force starting in S4.
- HTTP inputs are sanitized and ORM types never cross the seam.
- S1 exposes health plus chat with no auth and tokens land in S4.
- Code-level auth rules live in wiki `02-Architecture` sections 7 and 8.

---

## 9. Risks and Open Items

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| pgvector image drifts from plain Postgres | Low | Medium | Pin the vector image and gate stack bring-up in CI in S8 |
| Provider outage exceeds the 60 second budget | Medium | Medium | Enforce the total budget plus circular-once fallback with a clear error in S3 |
| Secrets leak into images or committed env | Low | High | Keep the env file local only and verify no secret in layers during S8 review |
| Eval cost grows with stored traces | Medium | Low | Keep the runner on demand only and out of the default unit gate in S7b |
| Cache keys leak recall across users | Medium | High | Scope keys by user identifier and test isolation explicitly in S2b |
| Migration touches loop or vector tables | Medium | High | Enforce the exclusion list and add a boundary test in S2a |

- Resolved (S3, #6 merged): 3 attempts per model, backoff 2 to 10s with jitter, 60s total budget.
- Open: Token lifetimes plus hash algorithm plus rate-limit scope - Owner: S4 slice - Due: when #7 lands with a decision record.
- Open: Long term trace backend plus metric names plus dashboard contents plus log levels plus profile threshold - Owner: S6 slice - Due: when #12 lands.
- Open: Factory signature shape - Owner: S2a slice - Due: when #4 lands with a decision record.

---

## Traceability

- S2a persisted threads plus migration boundary is issue #4.
- S2b semantic memory plus cache is issue #5.
- S3 tool loop plus model fallback is issue #6.
- S4 auth lifecycle is issue #7.
- S5 example patterns are issues #8 to #11.
- S6 traces plus logs plus metrics is issue #12.
- S7 journeys plus evals are issues #13 and #14.
- S8 full stack plus CI is issue #15.
