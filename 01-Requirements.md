# 01 Requirements - SRS Lite

- Version: 1.1
- Owner: dinoesau
- Status: Active
- Source: Issue #1 plus slices #2 to #15
- Last updated: 2026-10-21

## 1. Purpose

- Fresh clones claim a production-ready FastAPI plus agent foundation but ship scaffold only with no loop and no HTTP surface.
- This spec freezes the destination as fresh-clone green plus persisted plus authenticated plus observed plus tested and locks the build order as S0 to S8.

## 2. Scope

- In scope: S0 green toolchain plus echo loop in #2.
- In scope: S1 API skeleton plus typed config plus request identifiers in #3.
- In scope: S2a persisted threads plus migration boundary in #4.
- In scope: S2b per-user semantic memory plus cache plus background writes in #5.
- In scope: S3 tool loop plus model registry with retries and circular fallback in #6.
- In scope: S4 auth lifecycle with user tokens and session tokens in #7.
- In scope: S5 example patterns in fixed order with router last in #8 to #11.
- In scope: S6 traces plus structured logs plus metrics in #12.
- In scope: S7 unit plus integration plus API journeys plus trajectory evals in #13 to #14.
- In scope: S8 local full-stack definition plus CI gates in #15.
- Out of scope: Any implementation or code edit or migration or image or dashboard or prompt file in this step.
- Out of scope: Frontend or browser automation beyond API-level journeys.
- Out of scope: Notebooks beyond experiments that are never imported by src.
- Out of scope: Hosted loop deployment or managed backups or production secrets provisioning.
- Out of scope: New model providers beyond the three already named in env placeholders.
- Out of scope: Performance tuning beyond budgets and guards already named.
- Out of scope: Load-test harness in this round.

## 3. Users

- Template user needs a fresh clone that installs with one toolchain and passes the default gate.
- Template user needs a local dev server that loads the declared loop and opens a studio session.
- Template user needs health plus chat over HTTP to demo without studio.
- Template user needs typed settings and persisted threads and auth and traces and metrics and tests.
- Agent user needs multi-turn conversation with memory and tools and grounded answers.

## 4. Functional requirements

- REQ-01: The system shall install with one toolchain and pass the default test gate without network stores.
- REQ-02: The system shall load the declared conversational loop and answer a first greeting in studio.
- REQ-03: The system shall expose health that reports service plus dependency readiness.
- REQ-04: The system shall load typed settings from environment with documented defaults.
- REQ-05: The system shall expose chat over HTTP that delegates to the loop for invoke and stream.
- REQ-06: The system shall resume the same thread across turns with per-thread persisted state.
- REQ-07: The system shall inject persistence by factory and keep app migrations away from loop tables and vector tables.
- REQ-08: The system shall recall per-user semantic memory with shared-cache front plus local fallback and background writes.
- REQ-09: The system shall complete tool requests through a chat to tool to chat loop until no further tool calls remain.
- REQ-10: The system shall serve model calls through one entry with registry order plus bounded retries plus circular fallback under a total budget.
- REQ-11: The system shall support registration plus login plus session create plus list plus rename plus delete under correct token scopes.
- REQ-12: The system shall answer refund-policy questions from retrieved passages with citations and answer off-policy questions as unknown.
- REQ-13: The system shall triage each request to retrieval or booking or free chat by rule plus model assist.
- REQ-14: The system shall summarize tickets by parallel workers merged by an aggregator into one triage card.
- REQ-15: The system shall draft plus grade replies under a small iteration guard that accepts the last draft.
- REQ-16: The system shall trace every model call with inputs plus outputs plus usage plus latency plus model identity.
- REQ-17: The system shall emit structured logs with request plus session context and return unique request identifiers.
- REQ-18: The system shall expose metrics for latency and errors with dashboards plus debug-only slow-request profiles.
- REQ-19: The system shall gate unit tests without network and integration tests on ephemeral stores and API journeys on the full stack.
- REQ-20: The system shall score stored trajectories on demand into timestamped JSON reports.
- REQ-21: The system shall provide one command for the documented local topology with per-stage env files and CI gates.

## 5. Non-functional requirements

- Performance: Memory writes run after the reply so memory never slows the chat path.
- Performance: Model calls enforce a total timeout budget with bounded per-model backoff.
- Performance: Grader loop uses a guard below 3 iterations and accepts the last draft.
- Performance: Unit gate stays fast with fake models and fixed state and no network.
- Security: Passwords are stored as hashes only with enforced strength.
- Security: Tokens are JWT with expiry plus least scope plus uniqueness claim.
- Security: Auth endpoints are rate limited against brute force.
- Security: HTTP inputs are sanitized and request shapes use validation schemas.
- Security: ORM types never cross the HTTP boundary.
- Security: Secrets stay out of images and production uses real environment values.
- Privacy: Memory recall is scoped per requesting end user and users never see each other memories.
- Privacy: Chat requires session token and list shows only caller sessions.
- Privacy: Integration uses a separate test store with per-case isolation.
- Privacy: Journey suites seed predictably and tear down without polluting dev data.
- Reliability: Retryable model errors retry per model and non-retryable errors fail fast.
- Reliability: Fallback walks the registry circularly once then raises a clear error.
- Reliability: Tool bindings reattach on fallback and structured output survives retries.
- Maintainability: Loop owns state plus nodes plus tools plus pure routing.
- Maintainability: HTTP only translates requests into loop invoke or stream calls.
- Maintainability: Storage is injected by factory and never imported directly by the loop.
- Maintainability: Large payloads stay in tools or the store and never in persisted loop state.
- Observability: Traces feed eval input and support an offline disable flag.
- Observability: Logs carry request plus session context as fields and never interpolate context into messages.
- Observability: Metrics cover request plus model plus store signals for latency and error dashboards.

## 6. Acceptance criteria

- AC-01 for REQ-01: Given a fresh clone when running install plus default test gate then all checks pass without network stores.
- AC-02 for REQ-02: Given a fresh checkout when opening studio and sending a greeting then the declared loop replies on a fresh thread.
- AC-03 for REQ-03: Given a running service when querying health then the response reports service plus dependency readiness for containers and humans.
- AC-04 for REQ-04: Given missing env file when starting local then documented defaults apply and given deployed env when starting then real environment values win without code changes.
- AC-05 for REQ-05: Given a running API when posting chat for invoke and stream then both delegate to the loop with session context.
- AC-06 for REQ-06: Given two turns on the same thread when restarting the service between turns then prior messages resume.
- AC-07 for REQ-07: Given loop code when inspecting imports then no storage import exists and given migrations when listing tables then loop persistence plus vector tables are excluded.
- AC-08 for REQ-08: Given repeated recall for the same user when querying twice then the second recall hits cache and given another user when recalling then no memories leak across users.
- AC-09 for REQ-09: Given a time-slot request when running the loop then it ends with a confirmation and no pending tool calls.
- AC-10 for REQ-10: Given a rate-limit error on the first provider when calling once then the call retries with backoff and falls across providers and keeps tool ability.
- AC-11 for REQ-11: Given valid credentials when registering plus logging in plus creating a session then chat with the session token succeeds and list plus rename plus delete enforce matching session scope.
- AC-12 for REQ-12: Given a refund-policy question when answering then the reply cites retrieved passages and given an off-policy question then the reply says unknown.
- AC-13 for REQ-13: Given refund or status text when triaging then retrieval handles it and given date or time text then booking handles it and given other text then free chat handles it.
- AC-14 for REQ-14: Given one ticket when summarizing then sentiment plus urgency plus category run in parallel and merge into one card.
- AC-15 for REQ-15: Given a rude first draft when grading then a re-draft converges to an approved reply within the guard.
- AC-16 for REQ-16: Given one model call when inspecting traces then inputs plus outputs plus usage plus latency plus model identity are present.
- AC-17 for REQ-17: Given one request when reading logs and the response then both carry the same unique request identifier.
- AC-18 for REQ-18: Given running service when scraping metrics then latency and error signals render on dashboards and slow profiles join by request identifier in debug only.
- AC-19 for REQ-19: Given the default gate when running unit tests then no network or containers are needed and given the full stack when running journeys then seeded register plus login plus session plus chat plus history passes with teardown.
- AC-20 for REQ-20: Given stored traces when running the eval runner on demand then a timestamped JSON report shows totals plus rates plus per-metric and per-trace detail.
- AC-21 for REQ-21: Given a fresh machine when running one stack command then app plus store plus cache plus metrics plus dashboards start and CI gates lint plus unit plus journeys before merge.

## 7. Assumptions and open questions

- Assumption: Toolchain is uv-only with Python 3.11 or newer.
- Assumption: Layout stays loop-first with a small deploy contract mapping the loop name to its exported variable.
- Assumption: Storage is relational plus vector extension plus shared cache service.
- Assumption: Three model providers from env placeholders are the registry boundary for this round.
- Assumption: Vocabulary follows issue #1 where template user means cloning developer and agent user means end chatter.
- Assumption: Session means app-level conversation scope under JWT and thread means loop persistence scope.
- Resolved (S3, #6 merged): 3 attempts per model, backoff 2 to 10s with jitter, 60s total budget, provider clients at max_retries 0 so the service loop owns every retry.
- Open: Password strength final rule plus token lifetimes plus hash algorithm plus rate-limit scope - Owner: S4 slice - Due: when #7 lands with a decision record.
- Open: Trace backend for local versus long term plus metric names plus dashboard contents plus log levels per env plus profile threshold - Owner: S6 slice - Due: when #12 lands.
- Open: Persistence boundary details for checkpointer lifespan plus factory shape - Owner: S2a slice - Due: when #4 lands with a decision record.
- Resolved (S3, #6 merged): registry order openai to anthropic to google from DEFAULT_LLM_MODEL, tools rebind per model switch, structured output terminal-only, ADR-002 amended with the llm slot.

## 8. Sign-off

- Requirements status is Active.
- Requirements approved by dinoesau on 2026-10-18.
- Approval requires owner review of scope plus REQ plus AC plus open questions above.

## 9. Traceability

- US-01 maps to REQ-01 and slice #2.
- US-02 maps to REQ-02 and slice #2.
- US-03 maps to REQ-03 and slice #3.
- US-04 maps to REQ-04 and slice #3.
- US-05 maps to REQ-05 and slice #3.
- US-06 maps to REQ-06 and slice #4.
- US-07 maps to REQ-07 and slice #4.
- US-08 maps to REQ-07 and slice #4.
- US-09 maps to REQ-08 and slice #5.
- US-10 maps to REQ-08 and slice #5.
- US-11 maps to REQ-09 and slice #6.
- US-12 maps to REQ-10 and slice #6.
- US-13 maps to REQ-10 and slice #6.
- US-14 maps to REQ-10 and slice #6.
- US-15 maps to REQ-11 and slice #7.
- US-16 maps to REQ-11 and slice #7.
- US-17 maps to REQ-11 and slice #7.
- US-18 maps to REQ-11 and slice #7.
- US-19 maps to REQ-11 and slice #7.
- US-20 maps to REQ-12 and slice #8.
- US-21 maps to REQ-13 and slice #9.
- US-22 maps to REQ-14 and slice #10.
- US-23 maps to REQ-15 and slice #11.
- US-24 maps to REQ-16 and slice #12.
- US-25 maps to REQ-17 and slice #12.
- US-26 maps to REQ-18 and slice #12.
- US-27 maps to REQ-19 and slice #13.
- US-28 maps to REQ-19 and slice #13.
- US-29 maps to REQ-19 and slice #13.
- US-30 maps to REQ-20 and slice #14.
- US-31 maps to REQ-21 and slice #15.
- Source for all mappings is issue #1 body plus acceptance lists in #2 to #15.
- Current code truth is empty loop in `src/agent/__init__.py:1` plus missing `src/agent/graph.py:1` plus placeholder tests.
