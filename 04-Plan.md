# 04 Plan - Roadmap Lite

- Goal: Land S0 echo loop plus S1 HTTP skeleton with green gates plus Studio greeting plus HTTP chat and no network stores.
- Scope: Wiki 01-Requirements REQ-01 to REQ-05 and AC-01 to AC-05 and wiki 02-Architecture section 5.5 cards and wiki 03-Design S0 plus S1 notes and issues #2 and #3.
- Status: Active

## 1. Task split

- T1: Toolchain green - Touches: `Makefile` plus `pyproject.toml` plus `uv.lock` plus `.codespellignore` verify only - Done when: `make test` plus `make lint` plus `make spell_check` pass with no network - Estimate: S.
- T2: Echo loop - Touches: `src/agent/state.py` new plus `src/agent/graph.py` new plus `src/agent/__init__.py` plus `tests/unit_tests/test_graph.py` new - Done when: invoke echoes fixed greeting and empty plus missing inputs raise `ValueError` - Estimate: S.
- T3: Contract proof via Studio - Touches: `langgraph.json` verify only plus `docs/structure.md` plus `README.md` plus `.codespellignore` if new words appear - Done when: dev server loads declared loop and Studio answers a greeting - Estimate: S.
- T4: Typed settings - Touches: `src/core/config.py` new plus `src/core/__init__.py` new plus `tests/unit_tests/test_config.py` new plus `.env.example` if new names appear - Done when: typed values load from env with documented defaults and bad values fail at startup - Estimate: S.
- T5: HTTP skeleton - Touches: `src/api/__init__.py` new plus `src/api/v1/__init__.py` new plus `src/api/v1/health.py` new plus `src/api/v1/chat.py` new plus `src/core/middleware.py` new plus `tests/unit_tests/test_http.py` new - Done when: health reports readiness and chat delegates to the loop for invoke and stream with request ids echoed - Estimate: M.
- T6: Contract proof via HTTP plus docs - Touches: `docs/structure.md` plus `README.md` plus `.codespellignore` if new words appear - Done when: curl proves health plus invoke plus stream and help text covers all shortcuts - Estimate: S.

## 2. Order

- First T1 because the base gate must pass before any loop code lands.
- Then T2 because the echo wiring is the S0 deliverable that T3 proves.
- Then T3 because Studio proof closes S0 before HTTP work starts.
- Then T4 because settings must load before the HTTP layer reads them.
- Then T5 because the HTTP skeleton is the S1 deliverable that T6 proves.
- Then T6 because HTTP proof plus doc updates close S1.

## 3. Factor work included

- Config in env with no keys needed is verified in T1 and T3.
- Uv-only build plus run parity is documented in T3 and T6 via help text.
- Logs to stdout from the dev server are observed in T3 smoke.
- Disposability with no persisted state is enforced in T2 review.
- Telemetry stays minimal in S0 with traces deferred to S6 and noted in T3 docs.
- Structured logs with request plus session context and echoed request ids land in T5 and are proven in T6.
- Typed settings with documented defaults land in T4 and are read by T5.
- Scale-side factors need no stores and no cache in S0 plus S1.

## 4. Risks

- Risk: Exported graph name drifts from `langgraph.json` - Mitigation: Import the graph variable directly in unit hooks and smoke the dev server in T3.
- Risk: Strict type checks fail on new files - Mitigation: Type all signatures and run package lint inside T1 and T2.
- Risk: Placeholder test removal breaks the suite layout - Mitigation: Keep package inits and add `test_graph.py` while keeping the whole suite green.
- Risk: Scope creep pulls factory or persistence or HTTP into S0 - Mitigation: Defer factory to S2a plus settings and HTTP to S1 and reject diffs beyond echo plus validation in T2.
- Risk: Scope creep pulls auth or persistence into S1 - Mitigation: Defer auth to S4 and persistence to S2a and reject diffs beyond skeleton plus delegation in T5.
- Risk: Port clash on local app startup - Mitigation: Run uvicorn on the documented port and fail fast with a clear error when busy.
- Risk: Stream responses break TestClient assertions - Mitigation: Assert chunks in order and close the stream in every test.
- Risk: New words trip the spell gate - Mitigation: Add valid words to `.codespellignore` inside the same diff per repo rules.
