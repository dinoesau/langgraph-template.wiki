# 02 Architecture - arc42 Lite

- Version: 1.0
- Owner: dinoesau
- Status: Draft
- Source: Issue #1 plus wiki 01-Requirements plus docs structure and service guides
- Last updated: 2026-10-17

## 1. Goals

- Fresh-clone trust wins first and is measured by install plus default gate plus studio greeting plus health green.
- Demo without studio wins second and is measured by HTTP invoke plus stream chat working against the loop.
- Safe growth wins third and is measured by persisted threads plus isolated memory plus traced calls plus layered tests.
- When goals conflict fresh-clone trust wins over new patterns.
- When trust is green safe growth wins over demo convenience.

## 2. Constraints

- Technical: Python 3.11 or newer with uv-only toolchain for install plus dev plus test plus lint plus format.
- Technical: Loop-first layout with deploy contract in `langgraph.json:1` mapping agent to `./src/agent/graph.py:graph`.
- Technical: Relational store plus vector extension plus shared cache as backing modules.
- Technical: Three model providers from env placeholders bound the fallback registry for this round.
- Technical: Current truth is empty loop in `src/agent/__init__.py:1` plus missing graph module plus placeholder tests.
- Organizational: Single owner with thin slices S0 to S8 worked blockers-first from #2 upward.
- Organizational: Decision records for auth plus persistence boundary plus model fallback land with their slices.
- External: Model providers are rate limited and fallible and need bounded retries plus fallback.
- External: Production sets real env values and never commits `.env`.

## 3. Context C1

```mermaid
graph TB
    templateUser[Template user] --> system[Template system]
    agentUser[Agent user] --> system
    system --> openai[[OpenAI via HTTPS for chat completions]]
    system --> anthropic[[Anthropic via HTTPS for fallback completions]]
    system --> google[[Google via HTTPS for fallback completions]]
    system --> langfuse[[Trace backend for long term traces]]
    system --> langsmith[[LangSmith for local traces]]
    system --> prometheusExt[[Prometheus for scraping metrics]]
```

- External: OpenAI via HTTPS for primary chat completions.
- External: Anthropic via HTTPS for first fallback completions.
- External: Google via HTTPS for second fallback completions.
- External: LangSmith via HTTPS for local traces.
- External: Langfuse via HTTPS for long term traces.
- External: Prometheus via scrape of `GET /metrics` for latency and error signals.

## 4. Containers C2

```mermaid
graph TB
    studio[Studio browser] --> dev[Dev server]
    client[HTTP client] --> http[HTTP module]
    dev --> loop[Loop module]
    http --> loop
    loop --> fallback[Model fallback module]
    loop --> tools[Tool modules]
    loop --> memory[Memory module]
    fallback --> openai[[OpenAI]]
    fallback --> anthropic[[Anthropic]]
    fallback --> google[[Google]]
    http --> identity[Identity tables]
    loop --> ckpt[Checkpointer adapter]
    ckpt --> pg[(Postgres plus pgvector)]
    memory --> cache[(Shared cache)]
    memory --> pg
    identity --> pg
    http --> traces[Trace backend]
    http --> prom[Prometheus]
    prom --> grafana[Grafana]
```

- Module: loop - Responsibility: Owns GraphState plus nodes plus tools plus pure routing - Depends on: model fallback interface plus memory string plus injected checkpointer.
- Module: http - Responsibility: Translates HTTP into loop invoke or stream and enforces token scopes - Depends on: loop interface plus identity reads plus settings.
- Module: settings - Responsibility: Loads typed env values with documented defaults - Depends on: process environment only.
- Module: persistence - Responsibility: Provides checkpointer adapter via lifespan and app data access - Depends on: Postgres connection string.
- Module: memory - Responsibility: Returns per-user recall as plain context and stores in background - Depends on: vector store plus shared cache plus local fallback.
- Module: model-fallback - Responsibility: Exposes one call entry with retries plus circular fallback plus tool rebind - Depends on: provider keys plus registry order.
- Module: identity - Responsibility: Owns user plus session rows and token issue plus scope checks - Depends on: Postgres plus hash plus JWT secret.
- Module: observability - Responsibility: Emits traces plus structured logs plus metrics plus debug profiles - Depends on: request identifier propagated from http.
- Module: eval-runner - Responsibility: Scores stored trajectories into timestamped JSON reports - Depends on: traces plus metric prompts.
- Module: stack - Responsibility: Defines local topology plus per-stage env files plus CI gates - Depends on: compose plus toolchain.
- Seam S1: Caller to loop via invoke or stream with thread identifier.
- Seam S1 ownership: Loop owns GraphState shape plus graph variable and caller owns request mapping.
- Seam S2: Loop to model-fallback via `call` with messages plus optional response format.
- Seam S2 ownership: Loop owns message content and fallback owns retries plus fallback plus rebind.
- Seam S3: Nodes to tool modules via shared tools list with concurrent execution.
- Seam S3 ownership: Tool modules own capability behavior and nodes own orchestration.
- Seam S4: Graph to routes via pure next-node function with no side effects.
- Seam S4 ownership: Routes own routing decision and graph owns edge wiring.
- Seam S5: Loop factory `make_the_agent` receiving checkpointer adapter.
- Seam S5 ownership: Loop owns factory signature and persistence owns adapter construction via lifespan.
- Seam S6: Alembic owning app tables only with exclusion of loop and vector tables.
- Seam S6 ownership: App owns `User` plus `Session` and loop owns `checkpoints` plus `checkpoint_blobs` plus `checkpoint_writes` and memory owns vector tables.
- Seam S7: Loop to memory via search scoped by user identifier returning plain string.
- Seam S7 ownership: Memory owns retrieval plus cache plus background writes and loop owns prompt insertion.
- Seam S8: HTTP to identity via user token for session management and session token for chat.
- Seam S8 ownership: Identity owns token issue plus validation and HTTP owns scope enforcement per route.
- Seam S9: Observability to eval-runner via stored traces as scoring input.
- Seam S9 ownership: Observability owns trace capture and eval-runner owns scoring plus reports.
- Seam S10: Stack to app via `GET /metrics` scrape plus health probe.
- Seam S10 ownership: App owns signal emission and stack owns scrape plus dashboards.
- Constraint: Loop never imports HTTP or storage directly.
- Constraint: HTTP never defines nodes or edges or prompts.
- Constraint: ORM types never cross the HTTP seam and validation schemas own the wire shape.
- Constraint: Large payloads stay in tools or the store and never in persisted loop state.
- Constraint: Migrations never touch loop persistence tables or vector tables.
- Constraint: Memory recall is scoped per requesting end user with no cross-user reads.
- Constraint: Cache stores only successful non-empty recall with short TTL and never stores errors.
- Constraint: Tool rebind plus structured-output chaining repeat on every retry and every model switch.
- Constraint: Secrets stay out of images and local uses env file while deployed uses real environment.

## 5. Runtime

```mermaid
sequenceDiagram
    participant U as Agent user
    participant H as HTTP module
    participant L as Loop module
    participant F as Model fallback module
    participant T as Tool modules
    participant M as Memory module
    participant P as Persistence module

    U->>H: POST chat with session token
    H->>H: Validate session scope
    H->>M: Search recall by user identifier
    M-->>H: Plain context string
    H->>L: Invoke with messages plus recall plus thread identifier
    L->>F: Call with messages
    F-->>L: Reply with possible tool calls
    alt tool calls present
        L->>T: Run tools concurrently
        T-->>L: Tool results
        L->>F: Call again with tool results
    end
    L->>P: Persist state per thread
    L-->>H: Final reply
    H-)M: Store memories in background
    H-->>U: Reply plus request identifier
```

- On retryable model error the fallback retries the same model with bounded backoff.
- On exhausted retries the fallback moves circularly once through the registry then raises a clear error.
- On non-retryable error the call fails fast with no retry.
- On memory failure the chat reply still succeeds and the failure is logged and ignored.
- On unknown policy question the loop answers unknown instead of hallucinating.
- 15-factor I codebase is fixed here as uv-only plus src layout plus loop-first growth.
- 15-factor II API first is fixed here as HTTP translating to loop invoke or stream with no graph logic in HTTP.
- 15-factor III dependencies is fixed here as pinned deps plus Postgres plus vector plus shared cache as attached backing modules.
- 15-factor IV build release run is fixed here as toolchain gates plus compose stack plus CI before merge.
- 15-factor V config in env is fixed here as typed settings with documented defaults and no committed env file.
- 15-factor VI logs to stdout is fixed here as readable console in dev and structured JSON in production.
- 15-factor VII disposability is fixed here as stateless app processes with state in Postgres.
- 15-factor VIII backing services is fixed here as Postgres plus cache plus model providers treated as replaceable resources.
- 15-factor IX parity is fixed here as per-stage env files with compose hostnames distinct from localhost dev.
- 15-factor X admin is fixed here as Alembic migrations plus on-demand eval runner.
- 15-factor XI port binding is fixed here as app 8000 plus db 5432 plus cache 6379 plus metrics 9090 plus dashboards 3000.
- 15-factor XII stateless is fixed here as JWT identity plus thread identifier with no sticky instance state.
- 15-factor XIII concurrency is fixed here as concurrent tool calls plus parallel workers with aggregator plus background memory writes.
- 15-factor XIV telemetry is fixed here as traces plus metrics plus logs joined by request identifier.
- 15-factor XV auth is fixed here as hashed passwords plus JWT user and session scopes plus rate limits.

## 6. Decisions

- ADR-001 - Status: accepted - Context: Need smallest deploy contract for Studio plus HTTP growth - Decision: Keep loop-first with graph name mapped to exported variable - Consequences: Small seam for Studio and HTTP plus delayed HTTP scaffolding / Minus: Dev server fails until graph module lands.
- ADR-002 - Status: accepted - Context: Loop needs resume without hardcoding storage - Decision: Inject checkpointer by factory via lifespan - Consequences: Testable loop with swappable adapter plus clear ownership / Minus: Factory shape must be frozen in S2a.
- ADR-003 - Status: accepted - Context: App schema and framework tables evolve independently - Decision: Alembic owns app tables only and excludes loop plus vector tables - Consequences: Safe migrations with no framework data loss / Minus: Exclusion list must be maintained in env config.
- ADR-004 - Status: accepted - Context: Providers fail with rate limits and outages - Decision: One model entry with registry order plus bounded retries plus circular fallback plus tool rebind - Consequences: Degraded gracefully with tool ability preserved / Minus: Timeout budget and retry values need tuning in S3.
- ADR-005 - Status: accepted - Context: Memory must help without slowing chat - Decision: Recall as plain context plus background writes with cache front - Consequences: Fast chat path with isolated per-user recall / Minus: Recall can be stale within TTL window.
- ADR-006 - Status: accepted - Context: Conversations need per-person and per-chat credentials - Decision: Dual JWT scopes with user token for sessions and session token for chat - Consequences: Least scope per route with clear lifecycle / Minus: Token lifetimes and hash choice are hard to reverse and need a record in S4.
- Rejected: Loop importing storage directly lost because it couples graph logic to Postgres and breaks factory tests.
- Rejected: Single token for identity plus chat lost because it grants chat access wherever session listing is needed.
- Rejected: Synchronous memory writes lost because vector queries add latency to every chat turn.
- Rejected: Long term trace backend for local runs lost because offline work needs a disable flag and fast local traces.

## 7. Risks

- Risk: Factory seam drifts between loop and persistence - Probability: M - Impact: H - Mitigation: Freeze factory signature in S2a design and cover with invoke plus checkpointer wiring tests.
- Risk: Migration touches loop or vector tables - Probability: M - Impact: H - Mitigation: Enforce exclusion list in Alembic config and add a migration boundary test.
- Risk: Memory leaks across users through cache keys - Probability: M - Impact: H - Mitigation: Scope keys by user identifier and test cross-user isolation explicitly.
- Risk: Provider outage exceeds timeout budget - Probability: M - Impact: M - Mitigation: Enforce total budget plus circular-once fallback and surface a clear error.
- Risk: pgvector image drifts from plain Postgres - Probability: L - Impact: M - Mitigation: Pin vector image in stack definition and gate S8 stack bring-up in CI.
- Risk: Secrets leak into images or committed env - Probability: L - Impact: H - Mitigation: Keep env file local only and verify no secret in image layers during S8 review.
- Risk: Eval cost grows with stored traces - Probability: M - Impact: L - Mitigation: Keep eval runner on demand only and never run it in the default unit gate.
