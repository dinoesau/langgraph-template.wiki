# langgraph-template - Architecture Documentation

- Version: 3.5
- Owner: dinoesau
- Status: Active
- Last updated: 2026-10-21

## Overview

Fresh clones claim a production-ready FastAPI plus agent foundation but ship scaffold only with no loop and no HTTP surface.
This document describes the loop-first software architecture that makes the claim true across slices S0 to S8.
It covers code organization plus modules plus seams plus quality attributes with C4 diagrams plus ADRs plus quality scenarios plus risks.
Scale and deployment live in wiki `03-Design`, not here.

---

## Document Navigation

| Sections | Content | Audience |
|----------|---------|----------|
| 1-4 | Goals, constraints, context, strategy | Product, new team members |
| 5-7 | Building blocks, runtime flows, code rules | Developers, DevOps |
| 8 | Security, observability, error handling | All technical roles |
| 9-11 | ADRs, quality scenarios, risks | Tech leads, architects |
| 12 | Glossary | Everyone |

---

## 1. Goals and Scope Pointer

### 1.1 Scope Pointer

- Requirements source is wiki `01-Requirements.md` with REQ-01 to REQ-21 and AC-01 to AC-21.
- In scope for this architecture are slices S0 to S8 from issues #2 to #15.
- Deferred detail lives in section 5.5 module cards, scale and deployment in wiki `03-Design`, task split in wiki `04-Plan`.

### 1.2 Quality Goals

| Priority | Goal | Metric |
|----------|------|--------|
| 1 | **Fresh-clone trust** | Install plus default gate plus Studio greeting plus health green on a fresh clone |
| 2 | **Demo without Studio** | HTTP invoke plus stream chat working against the loop |
| 3 | **Safe growth** | Persisted threads plus isolated memory plus traced calls plus layered tests green |
| 4 | **Operability** | One stack command plus per-stage env files plus CI gates before merge |

When goals conflict fresh-clone trust wins over new patterns.
When trust is green safe growth wins over demo convenience.

---

## 2. Constraints

### 2.1 Technical Constraints

- **Language**: Python 3.11 or newer with uv-only toolchain for install plus dev plus test plus lint plus format.
- **Deploy contract**: `langgraph.json:1` maps agent to `./src/agent/graph.py:graph` for Studio and CLI.
- **Layout**: Loop-first with flat `src/agent/` start and growth into `src/api/` plus `src/core/` plus `src/services/` only when shipping.
- **Database**: Relational store plus vector extension for checkpoints plus app rows plus embeddings.
- **Cache**: Shared cache with local in-memory fallback for memory recall.
- **Protocol**: HTTP with JSON plus JWT for identity and session scopes.
- **Current truth**: Echo loop in `src/agent/graph.py:1` plus HTTP skeleton in `src/api/` plus persisted threads via `make_the_agent` in S2a plus per-user recall via `get_store` with cache front in S2b. Tool loop with model fallback is live in S3; auth stays planned.

### 2.2 Organizational Constraints

- **Team**: Single owner working thin slices S0 to S8 blockers-first.
- **Process**: Decision records for auth plus persistence boundary plus model fallback land with their slices.
- **Docs**: Matching doc updates ship in the same diff as code plus config plus layout changes.

### 2.3 External Constraints

- **Compliance**: Passwords stored as hashes only with enforced strength.
- **Standards**: JWT with expiry plus least scope plus uniqueness claim.
- **SLAs**: Model providers are rate limited and fallible and need bounded retries plus fallback.
- **Secrets**: Production sets real environment values and never commits `.env`.

---

## 3. Context and Scope

### 3.1 System Context (C1)

```mermaid
graph TB
    templateUser[👤 Template user]
    agentUser[👤 Agent user]

    system[langgraph-template<br/>Loop-first agent starter]

    openai[[OpenAI]]
    anthropic[[Anthropic]]
    google[[Google]]
    langsmith[[LangSmith]]
    langfuse[[Langfuse]]
    prometheus[[Prometheus]]

    templateUser --> system
    agentUser --> system
    system --> openai
    system --> anthropic
    system --> google
    system --> langsmith
    system --> langfuse
    system --> prometheus
```

### 3.2 Technical Context

| External System | Protocol | Purpose |
|-----------------|----------|---------|
| OpenAI | HTTPS | Primary chat completions |
| Anthropic | HTTPS | First fallback completions |
| Google | HTTPS | Second fallback completions |
| LangSmith | HTTPS | Local traces through the CLI |
| Langfuse | HTTPS | Long term trace backend |
| Prometheus | Scrape of `GET /metrics` | Latency and error signals |

### 3.3 Responsibility Boundary

The loop owns GraphState plus nodes plus tools plus pure routing.
The HTTP layer owns auth plus session scoping plus request schemas.
The persistence layer owns the checkpointer adapter plus app data access.
Storage arrives by factory and the loop never imports storage directly.

The loop handles conversation plus tool orchestration plus recall insertion.
The loop does NOT handle HTTP translation.
The loop does NOT handle token issue or scope enforcement.
The loop does NOT handle migration ownership.

---

## 4. Solution Strategy

### 4.1 Architectural Approach

| Pattern | Rationale |
|---------|-----------|
| Loop-first thin seam | Small deploy contract serves Studio now and HTTP later with no rework |
| Factory-injected persistence | Loop stays testable with swappable adapters and clear ownership |
| Migration exclusion | App schema and framework tables evolve independently with no data loss |
| Single model entry with circular fallback | Degrades gracefully across providers while keeping tool ability |
| Background memory writes | Recall helps without adding vector latency to the chat path |

### 4.2 Technology Choices

| Aspect | Choice | Rationale |
|--------|--------|-----------|
| Packaging | uv with `src` layout and `uv.lock` | One tool covers install plus run plus lint plus test with no drift |
| Graph | LangGraph with `MessagesState` base | Stateful threads with checkpointer resume come built in. Framework types in the center are an accepted tradeoff for S0-S3 per SVG v2 |
| Checkpointer | AsyncPostgresSaver per thread identifier | Persisted multi-turn state with no custom storage code in the loop |
| Vectors | Postgres plus pgvector extension | One backing store covers app rows plus checkpoints plus embeddings |
| Cache | Shared cache with TTL plus local fallback | Repeated recall avoids repeated vector queries with single-instance support |
| Metrics | Prometheus scrape plus Grafana dashboards | Standard latency and error signals with no custom collector |
| Traces | LangSmith local plus Langfuse long term | Fast local runs plus durable audit input for evals |

### 4.3 Why Loop-First Over App-First

App-first starts with HTTP plus services and grows the loop inside them.
Loop-first starts with the deploy contract plus GraphState and grows HTTP around it.
Loop-first keeps the Studio path working from S0 with no HTTP scaffolding.
App-first would delay the first greeting until the HTTP layer exists.
The reference template is therefore used as a feature checklist only.

---

## 5. Building Block View

### 5.1 Container Diagram (C2)

```mermaid
graph TB
    studio[👤 Studio browser]
    client[👤 HTTP client]

    subgraph system[langgraph-template]
        dev[🌐 Dev server]
        http[🌐 HTTP layer]
        loop[⚙️ Loop]
        fallback[⚙️ Model fallback]
        tools[⚙️ Tools]
        memory[⚙️ Memory]
        persist[⚙️ Persistence]
        identity[(Identity rows)]
        pg[(Postgres plus pgvector)]
        cache[(Shared cache)]
    end

    studio --> dev
    dev --> loop
    client --> http
    http --> loop
    loop --> fallback
    loop --> tools
    loop --> memory
    loop --> persist
    persist --> pg
    memory --> pg
    memory --> cache
    http --> identity
    identity --> pg
```

### 5.2 Component Diagram (C3)

```mermaid
graph TB
    subgraph loop[Loop container]
        gState[GraphState]
        wiring[graph wiring]
        nodes[chat plus tool_call nodes]
        routes[pure routes]
        prompts[prompt templates]
        config[context schema]
    end

    subgraph httpc[HTTP container]
        chatH[chat handler]
        authH[auth handlers]
        healthH[health handler]
        metricsH[metrics handler]
    end

    subgraph support[Supporting modules]
        settings[typed settings]
        llmReg[model registry]
        dbAccess[database access]
        memSvc[memory search plus store]
        cacheMod[cache front]
    end

    chatH --> wiring
    authH --> dbAccess
    wiring --> nodes
    nodes --> routes
    nodes --> llmReg
    wiring --> gState
```

### 5.2c Target rings (S0 to S8 build reference)

![Clean architecture target rings with all planned modules](clean-architecture-target.svg)

This is the destination map: every module from the §5.5 cards placed on its ring, marked exists (`●`) or planned (`○`).
Full-turn recall flow is target-only: shipped flow is token to loop(thread) with no recall until S2b.
New slices add modules inside their ring without moving seams S1 to S10.
Cross-seam reads in the HTTP layer arrive through request-scoped dependencies, never by direct import from supporting modules.

### 5.3 Component Responsibilities

| Component | Responsibility | Dependencies |
|-----------|---------------|--------------|
| Loop | Owns GraphState plus nodes plus tools plus pure routing | Model fallback interface plus memory string plus injected checkpointer |
| HTTP layer | Translates HTTP into loop invoke or stream and enforces token scopes | Loop interface plus identity reads plus settings |
| Settings | Loads typed env values with documented defaults | Process environment only |
| Persistence | Provides checkpointer adapter via lifespan plus app data access | Postgres connection string |
| Memory | Returns per-user recall as plain context and stores in background | Vector store plus shared cache plus local fallback |
| Model fallback | Exposes one call entry with retries plus circular fallback plus tool rebind | Provider keys plus registry order |
| Identity | Owns user plus session rows and token issue plus scope checks | Postgres plus hash plus JWT secret |
| Observability | Emits traces plus structured logs plus metrics plus debug profiles | Request identifier propagated from HTTP |
| Eval runner | Scores stored trajectories into timestamped JSON reports | Stored traces plus metric prompts |
| Stack | Defines local topology plus per-stage env files plus CI gates | Compose plus toolchain |

Seam S1 lets callers reach the loop via invoke or stream with a thread identifier.
Seam S2 lets the loop call the fallback with messages plus optional response format.
Seam S3 shares the tools list with concurrent execution behind node orchestration.
Seam S4 keeps routing pure with no side effects behind graph edge wiring.
Seam S5 injects the checkpointer adapter through the loop factory via lifespan.
Seam S6 excludes loop persistence tables plus vector tables from Alembic ownership.
Seam S7 scopes memory search by user identifier and returns a plain string.
Seam S8 separates user tokens for session management from session tokens for chat.
Seam S9 feeds stored traces into the eval runner as scoring input.
Seam S10 exposes latency plus error signals to the scrape target.

### 5.4 Data Model

```mermaid
erDiagram
    USER ||--o{ SESSION : has-many
    USER {
        int id PK
        string email UK
        string username
        string hashed_password
        datetime created_at
    }
    SESSION {
        string id PK
        int user_id FK
        string name
        string username
        datetime created_at
    }
```

| Entity | Owner | Retention | Notes |
|--------|-------|-----------|-------|
| User | Identity | Forever or until deletion | Email unique plus hash only |
| Session | Identity | Until user deletes | One row per conversation scope |
| Thread state | Loop via checkpointer | Per thread until expired or deleted | Lives in `checkpoints` plus blobs plus writes |
| Checkpointer tables | Framework, excluded from Alembic | Managed by LangGraph | Never touched by app migrations |
| Memory vectors | Memory layer, excluded from Alembic | Per user until replaced or deleted | Scoped by user identifier on every read |

Cross-module constraints travel with the model.
ORM types never cross the HTTP seam and validation schemas own the wire shape.
Large payloads stay in tools or the store and never in persisted loop state.
Migrations never touch loop persistence tables or vector tables.
Memory recall is scoped per requesting end user with no cross-user reads.
Cache stores only successful non-empty recall with short TTL and never stores errors.

### 5.5 Module Cards

#### Card: echo-loop

- Interface: `graph.invoke(state)` returns updated state with one appended assistant message.
- Interface: `graph.stream(state)` yields the same update as a stream for Studio compatibility.
- Preconditions: State carries a `messages` list with at least one human message containing non-empty text.
- Postconditions: Output appends exactly one assistant message echoing the last human text with input unchanged.
- Invariants: Calls are deterministic with no configuration and no network and no side effects.
- Errors: `ValueError` when `messages` is missing or empty or the last human text is blank.
- Data owned: GraphState with `messages: list`, ephemeral per turn with no checkpointer yet.
- Behavior: Studio greeting flows from dev server to graph to echo node and back with no model and no storage and no HTTP.
- Behavior: Empty plus missing inputs are rejected before the echo runs.
- Behavior: No downstream Module is called by the echo loop so no degradation path exists yet.
- Dependencies: `langgraph>=0.6` plus `langchain-core>=0.3` pinned through `uv.lock` and installed with `uv sync`.
- Dependencies: `langgraph-cli` from the dev group for the Studio path.
- Dependencies: No model keys and no Postgres and no cache in the echo loop.
- Test hook: Invoke with a fixed greeting proves the echo text matches exactly with no network.
- Test hook: Invoke with empty plus missing inputs proves `ValueError` is raised.
- Test hook: Studio smoke proves the dev server loads the loop and answers a greeting.
- Factory shape `make_the_agent` landed in S2a and is owned by the persistence card, not this card.

#### Card: settings

- Interface: `get_settings()` returns validated `Settings` with every field typed.
- Preconditions: Process environment is present and local runs provide an `.env` file.
- Postconditions: Every field carries a documented default and invalid types or ranges are rejected at startup.
- Invariants: No code change between local and deployed runs, only the environment changes.
- Errors: Validation error at startup when a value has the wrong type or range.
- Data owned: None persisted, values live in process memory only.
- Behavior: Local runs read the `.env` file and deployed runs read real environment values.
- Dependencies: `pydantic-settings` pinned through `uv.lock` for typed env loading.
- Test hook: Setting an env var proves the typed value loads and a bad value proves startup rejection.

#### Card: http

- Interface: `GET /health` returns service plus dependency readiness for containers and humans.
- Interface: `POST /chat` accepts a message plus optional thread identifier and returns the loop reply.
- Interface: `POST /chat/stream` returns the same reply as a stream of chunks.
- Preconditions: The loop graph is importable and settings are loaded.
- Postconditions: Chat delegates to loop invoke or stream with identity plus text plus thread only and every response carries `X-Request-ID`.
- Invariants: HTTP never defines nodes or edges or prompts and never assembles recall and the skeleton carries no auth.
- Errors: `422` on an invalid request shape and `500` with request id on loop failure.
- Data owned: None persisted, threads stay ephemeral until the checkpointer lands.
- Behavior: Request-id middleware assigns and echoes the identifier on every response.
- Behavior: Logs carry request plus session context on every line.
- Dependencies: FastAPI plus uvicorn pinned through `uv.lock`, plus the loop interface, plus settings.
- Test hook: TestClient journeys prove health green plus chat roundtrip plus stream chunks with no network.

#### Card: persistence

- Interface: `make_the_agent(checkpointer, *, store, cache, cache_ttl_seconds)` returns the compiled loop with persistence plus recall attached.
- Interface: A lifespan dependency provides one `AsyncPostgresSaver` per process.
- Preconditions: Postgres is reachable and app tables are migrated.
- Postconditions: The same thread resumes with prior messages after a restart.
- Invariants: The loop never imports storage directly and the checkpointer arrives only by factory.
- Errors: Startup raises when the store is unreachable or migrations are pending.
- Data owned: App tables `User` plus `Session` versioned by Alembic.
- Behavior: Every turn persists full state per thread identifier.
- Behavior: Migrations version app tables only and exclude loop persistence tables plus vector tables.
- Failure cases: A down store fails the turn fast with a clear error and never silently drops state.
- Dependencies: Postgres plus pgvector image plus Alembic plus the exclusion list in env config.
- Test hook: Two turns on one thread across a restart prove resume with prior messages intact.
- Test hook: A migration run proves loop persistence tables plus vector tables stay untouched.

#### Card: memory

- Interface: `search(user_id, query)` returns relevant recall as a plain string, called by the loop only.
- Interface: `store(user_id, messages)` extracts and saves memories after the reply returns, owned by the loop as a background effect.
- Preconditions: The vector extension is enabled and the embedder key is present.
- Postconditions: Recall is scoped to the requesting user and repeated recall hits the cache.
- Invariants: Memories never leak across users and errors are never cached.
- Invariants: Writes never slow the chat path.
- Errors: A store failure is logged and ignored while the reply still succeeds.
- Data owned: Embeddings in vector tables owned by the memory layer and excluded from Alembic.
- Behavior: The cache key is `memory:{user_id}:{query_hash}` with a 60 second TTL.
- Behavior: Extraction plus store run in the background after the reply.
- Edge cases: Empty recall injects no context and a cache miss falls through to vector search.
- Dependencies: pgvector plus the shared cache with local fallback plus the embedder model.
- Test hook: Repeated recall for one user proves a cache hit and recall for another user proves isolation.

#### Card: model-fallback

- Interface: `call(messages, response_format?)` returns one assistant message.
- Preconditions: At least one provider key is present and the registry order is defined.
- Postconditions: The reply keeps tool bindings and structured output across every retry and switch.
- Invariants: One call entry serves the whole loop with bounded per-model retries.
- Invariants: The registry walks circularly once and then raises a clear error.
- Errors: `RuntimeError` when the registry is exhausted and fast failure on non-retryable errors.
- Data owned: None persisted.
- Behavior: Retryable errors are rate limit plus timeout plus API errors with backoff from 2 to 10 seconds and 3 attempts per model.
- Behavior: Tool bindings reattach on every model switch inside a 60 second total budget.
- Dependencies: Provider keys plus the registry list plus the starting model from settings.
- Test hook: A fake failing provider proves fallback order and a slow provider proves the budget cap.

#### Card: tools

- Interface: One shared `tools` list with one module per capability behind it.
- Preconditions: Each tool declares small output plus a clear docstring and stays idempotent where possible.
- Postconditions: A time request loops through chat to tool to chat until no tool calls remain and ends in a confirmation.
- Invariants: Tools never hold conversation state and large payloads stay out of persisted state.
- Errors: A tool failure surfaces as a tool result and the loop decides the next step.
- Data owned: None persisted.
- Behavior: Concurrent tool calls execute in parallel and feed results back into the chat node.
- Dependencies: The loop nodes for orchestration plus the fallback for automatic rebind.
- Test hook: A fixed slot request with a fake model proves convergence to a confirmation.

#### Card: identity

- Interface: Register with email plus password plus optional display name returns a user token.
- Interface: Login with credentials returns a user token plus expiry.
- Interface: Session create with a user token returns a session-scoped token.
- Interface: List plus rename plus delete enforce the matching session scope.
- Preconditions: The email is unique and the password meets the strength rule.
- Postconditions: Tokens carry expiry plus least scope plus a uniqueness claim and chat requires a session token.
- Invariants: Only hashes are stored and ORM types never cross the HTTP seam.
- Invariants: Auth endpoints are rate limited against brute force.
- Errors: `409` on duplicate email plus `401` on bad credentials plus `403` on scope mismatch plus `429` on brute force.
- Data owned: User plus Session rows with the username copied at session creation.
- Dependencies: Postgres plus the hash algorithm plus the JWT secret plus the rate limiter.
- Test hook: A seeded register plus login plus session plus chat plus history journey proves the lifecycle with teardown.

#### Card: retrieval

- Interface: Retrieve returns top chunks for the last user message only.
- Interface: Generate cites retrieved passages and answers unknown when nothing supports an answer.
- Postconditions: Off-policy questions return unknown instead of hallucinated facts.
- Invariants: Long-term recall never overrides retrieved grounding.
- Errors: Empty retrieval yields unknown rather than a guess.
- Data owned: A small `docs` list in GraphState plus the passage index.
- Behavior: The generator cites only facts present in the retrieved passages.
- Dependencies: The vector store plus the memory string as extra context.
- Test hook: A policy question proves citations and an off-policy question proves unknown.

#### Card: router

- Interface: A pure function maps state to the next node name with no side effects.
- Postconditions: Refund or status text reaches retrieval and date or time text reaches booking and the rest reaches free chat.
- Invariants: Routing stays deterministic and the booking entry reuses the tool loop as a subgraph sharing state and persistence.
- Errors: Unclassifiable input falls through to free chat.
- Data owned: None.
- Behavior: Rule checks run first and the model assists only on ambiguity.
- Dependencies: One compiled loop with retrieval, booking, and chat branches plus two standalone demo graphs (ticket summarizer, draft grader) sharing GraphState.
- Test hook: One trigger per family proves end-to-end routing to the right sub-loop.

#### Card: workers

- Interface: Fan-out reads one ticket and runs sentiment plus urgency plus category in parallel.
- Interface: An aggregator merges all three plus the ticket id into one triage card.
- Postconditions: One card carries every field with no partial merges.
- Invariants: All workers read the same text and shared-key writes never clobber each other.
- Errors: A worker failure degrades that field instead of dropping the card.
- Data owned: None persisted.
- Behavior: The aggregator merges parallel results into a single triage card.
- Dependencies: The parallel fan-out primitive plus the aggregator node.
- Test hook: One ticket proves a single card with sentiment plus urgency plus category.

#### Card: grader

- Interface: A generator drafts the reply and a grader checks it against validated structured output.
- Postconditions: Rejection routes back with feedback and the guard below 3 iterations accepts the last draft.
- Invariants: The loop always terminates and never retries forever.
- Errors: Grader disagreement past the guard accepts the last draft instead of failing.
- Data owned: None persisted.
- Behavior: A rude first draft converges to an approved reply inside the guard in the demo.
- Dependencies: The structured-output chaining of the model fallback.
- Test hook: A forced reject proves re-draft convergence within the guard.

#### Card: observability

- Interface: Every model call emits a trace with inputs plus outputs plus usage plus latency plus model identity.
- Interface: `GET /metrics` exposes request plus model plus store signals for dashboards.
- Interface: Slow requests write debug-only profiles that join to logs and traces by request identifier.
- Postconditions: Every log line carries request plus session context and every response echoes the request identifier.
- Invariants: An offline flag disables remote traces with no code change.
- Invariants: Profiles never run outside debug mode.
- Data owned: None in the app, traces live in the trace backend and metrics in Prometheus.
- Behavior: Traces feed the eval input for later scoring.
- Dependencies: LangSmith for local runs plus the long-term trace backend plus Prometheus plus Grafana.
- Test hook: One model call proves a complete trace and a scrape proves the metric signals exist.

#### Card: eval-runner

- Interface: The runner scores stored trajectories on demand and writes timestamped JSON reports.
- Preconditions: Stored traces exist as scoring input.
- Postconditions: Reports show totals plus rates plus per-metric and per-trace detail.
- Invariants: Scoring never runs inside the default unit gate.
- Invariants: Trajectories score intent plus tool calls plus approvals, not just final text.
- Errors: Missing traces fail fast with a clear message instead of an empty report.
- Data owned: JSON reports on disk plus auto-discovered custom prompt files.
- Behavior: One new eval case is added per production failure.
- Dependencies: Stored traces plus the default metric set plus custom prompts.
- Test hook: Sample traces prove a report with totals plus per-trace detail.

#### Card: stack

- Interface: One command brings up app plus store plus cache plus metrics plus dashboards.
- Preconditions: Per-stage env files select behavior and secrets stay out of images.
- Postconditions: Compose hostnames differ from localhost dev and CI gates lint plus unit plus journeys before merge.
- Invariants: Images never contain secrets and parity holds across stages.
- Errors: A missing service fails the bring-up fast with the failing service named.
- Data owned: None, compose owns topology and CI owns gates.
- Behavior: A seeded journey suite proves the full topology before merge.
- Dependencies: The compose definition plus the toolchain gates.
- Test hook: Stack bring-up plus the seeded journey suite prove green before merge.

---

## 6. Runtime View

### 6.1 Key Scenarios

#### Scenario: Chat turn with tools

```mermaid
sequenceDiagram
    participant U as Agent user
    participant H as HTTP layer
    participant L as Loop
    participant F as Model fallback
    participant T as Tools
    participant M as Memory
    participant P as Persistence

    U->>H: 1. POST chat with session token
    H->>H: 2. Validate session scope
    H->>L: 3. Invoke with user plus query plus thread identifier
    L->>M: 4. Search recall by user identifier
    M-->>L: 5. Plain context string
    L->>F: 6. Call with messages
    F-->>L: 7. Reply with possible tool calls
    L->>T: 8. Run tools concurrently
    T-->>L: 9. Tool results
    L->>F: 10. Call again with tool results
    L->>P: 11. Persist state per thread
    L-)M: 12. Store memories in background
    L-->>H: 13. Final reply
    H-->>U: 14. Reply plus request identifier
```

#### Scenario: Session creation

```mermaid
sequenceDiagram
    participant U as Agent user
    participant H as HTTP layer
    participant I as Identity

    U->>H: 1. POST session with user token
    H->>I: 2. Validate user token plus load user
    I-->>H: 3. User row
    H->>I: 4. Create session row plus issue session token
    I-->>H: 5. Session identifier plus token
    H-->>U: 6. Session identifier plus token
```

#### Scenario: Model fallback across providers

```mermaid
sequenceDiagram
    participant L as Loop
    participant F as Model fallback
    participant A as Provider A
    participant B as Provider B

    L->>F: 1. Call with messages
    F->>A: 2. Try current model
    A-->>F: 3. Retryable error
    F->>F: 4. Bounded backoff plus retry
    F->>B: 5. Rebind tools plus switch model
    B-->>F: 6. Reply
    F-->>L: 7. Response with tool ability intact
```

### 6.2 Error Handling

- **Retryable model error**: Retry the same model with bounded backoff.
- **Exhausted retries**: Move circularly once through the registry then raise a clear error.
- **Non-retryable error**: Fail fast with no retry.
- **Memory failure**: Reply still succeeds and the failure is logged and ignored.
- **Unknown policy question**: Answer unknown instead of hallucinating.
- **Invalid input**: Reject before the loop runs.

---

## 7. Code Rules

- **Codebase**: Uv-only toolchain with `src` layout and loop-first growth from flat `src/agent/` into `src/api/` plus `src/core/` plus `src/services/` only when shipping.
- **API first**: HTTP translates requests into loop invoke or stream calls with identity plus text plus thread only and never defines nodes or edges or prompts and never assembles recall.
- **Dependencies**: Pinned through `uv.lock` with `langgraph>=0.6` plus `langchain-core>=0.3`, and the loop never imports storage or HTTP directly.
- **Config**: Typed settings load from environment with documented defaults and local runs use an env file that is never committed.
- **Logs**: Readable console output in development and structured JSON in production with request plus session context on every line.
- **Auth**: Passwords stored as hashes only with JWT expiry plus least scope plus uniqueness claim and rate-limited auth endpoints.
- Scale-side factors live in wiki `03-Design`: backing services, build plus release plus run, disposability, parity, admin, port binding, stateless, concurrency, telemetry.

---

## 8. Crosscutting Concepts

### 8.1 Security

- **Password storage**: Hashes only with enforced strength.
- **Token design**: JWT with expiry plus least scope plus uniqueness claim.
- **Scope split**: User token manages sessions and session token is required for chat.
- **Rate limiting**: Auth endpoints carry limits against brute force.
- **Input handling**: HTTP inputs are sanitized and validation schemas own the wire shape.
- **Data exposure**: ORM types never cross the HTTP seam.

### 8.2 Observability

- **Tracing**: Every model call records inputs plus outputs plus usage plus latency plus model identity.
- **Eval input**: Traces feed the eval runner with an offline disable flag.
- **Logging**: Structured events with request plus session context on every line.
- **Correlation**: Unique request identifiers return on responses and join logs plus traces.
- **Metrics**: Request plus model plus store signals render on latency and error dashboards.
- **Profiles**: Slow-request profiles stay debug only and join by request identifier.

### 8.3 Error Handling

| Code | Meaning |
|------|---------|
| `INVALID_INPUT` | Missing or empty messages rejected before the loop runs |
| `AUTH_REQUIRED` | Missing or invalid token on a scoped route |
| `SESSION_SCOPE_MISMATCH` | Token scope does not match the requested session |
| `MODEL_UNAVAILABLE` | Registry exhausted after one circular pass |
| `RATE_LIMITED` | Too many auth attempts from one source |
| `MEMORY_DEGRADED` | Background write failed while chat reply stayed correct |

- **Retry policy**: Bounded per-model retries with backoff inside a total timeout budget.
- **Fallback**: Circular walk of the registry with tool rebind on every switch.
- **Structured output**: Chained on the resolved model so retries need no extra agent code.

---

## 9. Architecture Decisions

### ADR-001: Loop-first with small deploy contract

- **Status**: accepted
- **Context**: Studio needs a working loop before HTTP exists.
- **Decision**: Map the graph name to the exported variable and grow HTTP around it.
- **Consequences**:
  - ➕ Studio works from S0 with no HTTP scaffolding.
  - ➕ One seam serves Studio now and HTTP later.
  - ➖ Dev server fails until the graph module lands.

### ADR-002: Factory-injected checkpointer (amended in S2b, S3)

- **Status**: accepted
- **Context**: Threads need resume without hardcoding storage in the loop.
- **Decision**: Receive the checkpointer through `make_the_agent` via lifespan.
- **Amendment (S2b)**: The factory also receives the bound `store` plus the
  cache front plus the cache TTL. S2a froze the checkpointer slot; S2b adds
  the recall slots without changing how the checkpointer arrives.
- **Amendment (S3)**: The factory also receives the optional `llm` fallback
  service, defaulting to `None` for the echo path. S3 adds the llm slot
  without changing how the checkpointer, store, or cache arrive; the loop
  still never imports providers directly and fresh clones load with no keys.
- **Consequences**:
  - ➕ Loop stays testable with swappable adapters.
  - ➕ Ownership is explicit on the persistence side.
  - ➖ Factory shape changed in S2b and S3 and stays frozen after.

### ADR-003: Migration exclusion for framework tables

- **Status**: accepted
- **Context**: App schema and framework tables evolve independently.
- **Decision**: Alembic owns app tables only and excludes loop plus vector tables.
- **Consequences**:
  - ➕ Safe migrations with no framework data loss.
  - ➖ Exclusion list must be maintained in env config.

### ADR-004: One model entry with circular fallback

- **Status**: accepted
- **Context**: Providers fail with rate limits and outages.
- **Decision**: Retry per model with bounded backoff then walk the registry circularly once.
- **Consequences**:
  - ➕ Degrades gracefully with tool ability preserved.
  - ➕ Structured output survives retries with no extra agent code.
  - ➖ Tuned in S3 (#6 merged): 3 attempts per model, backoff 2 to 10s with jitter, 60s budget, raw models at max_retries 0.

### ADR-005: Background memory writes with cache front

- **Status**: accepted
- **Context**: Memory must help without slowing chat.
- **Decision**: Recall as plain context with short TTL cache plus writes after the reply.
- **Consequences**:
  - ➕ Fast chat path with isolated per-user recall.
  - ➖ Recall can be stale inside the TTL window.

### ADR-006: Dual JWT scopes

- **Status**: accepted
- **Context**: Conversations need per-person and per-chat credentials.
- **Decision**: User token manages sessions and session token is required for chat.
- **Consequences**:
  - ➕ Least scope per route with a clear lifecycle.
  - ➖ Token lifetimes and hash choice are hard to reverse and need a record in S4.

Rejected: Loop importing storage directly lost because it couples graph logic to Postgres and breaks factory tests.
Rejected: Single token for identity plus chat lost because it grants chat access wherever session listing is needed.
Rejected: Synchronous memory writes lost because vector queries add latency to every chat turn.
Rejected: Long term trace backend for local runs lost because offline work needs a disable flag.

---

## 10. Quality Requirements

### 10.1 Quality Tree

```mermaid
graph TB
    root[System Quality]

    root --> trust[Trust]
    trust --> t1[Fresh clone green]
    trust --> t2[Studio greeting works]

    root --> demo[Demo]
    demo --> d1[HTTP invoke works]
    demo --> d2[HTTP stream works]

    root --> safe[Safe growth]
    safe --> s1[Threads resume]
    safe --> s2[Memory isolated]
    safe --> s3[Calls traced]

    root --> ops[Operability]
    ops --> o1[One stack command]
    ops --> o2[CI gates before merge]
```

### 10.2 Quality Scenarios

| Quality | Scenario | Metric | Status |
|---------|----------|--------|--------|
| Trust | Fresh clone install plus default gate | Pass with no network stores | Planned in S0 |
| Trust | Studio greeting on a fresh thread | Reply without fixing wiring | Planned in S0 |
| Demo | Health reports service plus dependency readiness | Green for containers and humans | Planned in S1 |
| Demo | Chat over HTTP for invoke and stream | Both delegate to the loop | Planned in S1 |
| Safe growth | Same thread resumes after restart | Prior messages return | Planned in S2a |
| Safe growth | Repeated recall hits cache with no cross-user leak | Short TTL hit plus isolation | Planned in S2b |
| Safe growth | Rate limit on first provider | Retry plus fallback keeps tool ability | Landed in S3 |
| Safe growth | Seeded register plus login plus session plus chat plus history | Pass with teardown | Planned in S7a |
| Operability | One command brings documented topology | App plus store plus cache plus metrics plus dashboards | Planned in S8 |
| Operability | CI gates lint plus unit plus journeys | Green before merge | Planned in S8 |

---

## 11. Risks and Technical Debt

### 11.1 Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Factory seam drifts between loop and persistence | Medium | High | Freeze factory signature in S2a design and cover with wiring tests |
| Migration touches loop or vector tables | Medium | High | Enforce exclusion list and add a boundary test |
| Memory leaks across users through cache keys | Medium | High | Scope keys by user identifier and test isolation explicitly |
| Provider outage exceeds timeout budget | Medium | Medium | Enforce total budget plus circular-once fallback with a clear error |
| pgvector image drifts from plain Postgres | Low | Medium | Pin vector image and gate stack bring-up in CI |
| Secrets leak into images or committed env | Low | High | Keep env file local only and verify no secret in layers during S8 review |
| Eval cost grows with stored traces | Medium | Low | Keep runner on demand only and out of the default unit gate |

### 11.2 Technical Debt

#### Debt 1: Graph module missing so dev server fails

- **Description**: Contract points at `./src/agent/graph.py:graph` but only `src/agent/__init__.py:1` exists.
- **Impact**: Studio greeting and HTTP demo stay blocked until S0 lands.
- **Resolution**: Done in S0 plus S2a: echo loop plus `make_the_agent` factory exist.

#### Debt 2: Docs describe planned modules as if present

- **Description**: Structure plus service guides name HTTP plus persistence plus memory paths that do not exist yet.
- **Impact**: New readers may try imports that fail on a fresh clone.
- **Resolution**: Flip each status from planned to exists slice by slice starting in S0.

#### Debt 3: Placeholder suites prove only runner layout

- **Description**: Unit plus integration suites assert true with no model or store coverage.
- **Impact**: Default gate cannot catch wiring regressions yet.
- **Resolution**: Replace slice by slice with fakes plus ephemeral stores plus journeys.

---

## 12. Glossary

| Term | Definition |
|------|------------|
| Template user | Developer cloning the repo who needs install plus gates plus slices |
| Agent user | End chatter who sends messages and uses tools and memory |
| Session | App-level conversation scope under JWT with user and session token kinds |
| Thread | Loop persistence scope keyed by thread identifier in the checkpointer |
| Production-ready | Fresh-clone green plus persisted plus authenticated plus observed plus tested |
| GraphState | Single source of truth for loop state with messages plus small context |
| Checkpointer | Adapter that persists thread state across turns and restarts |
| Registry | Ordered model list that defines where calls start and where fallback goes |
| Trajectory | Stored trace of intent plus tool calls plus approvals used for eval scoring |
| S0 to S8 | Thin build slices from green base through full stack plus CI |
