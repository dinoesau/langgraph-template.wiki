# 04 Plan - Roadmap Lite

- Goal: Land S0 echo loop with green toolchain gates plus Studio greeting and no network stores.
- Scope: Wiki 01-Requirements REQ-01 plus REQ-02 and AC-01 plus AC-02 and wiki 02-Architecture section 5.5 s0-echo-loop card and wiki 03-Design S0 notes and issue #2.

## 1. Task split

- T1: Toolchain green - Touches: `Makefile` plus `pyproject.toml` plus `uv.lock` verify only - Done when: `make test` plus `make lint` plus `make spell_check` pass with no network - Estimate: S.
- T2: Echo loop - Touches: `src/agent/state.py` new plus `src/agent/graph.py` new plus `src/agent/__init__.py` plus `tests/unit_tests/test_graph.py` new - Done when: invoke echoes fixed greeting and empty plus missing inputs raise `ValueError` - Estimate: S.
- T3: Contract proof plus docs - Touches: `langgraph.json` verify only plus `docs/structure.md` plus `README.md` plus `.codespellignore` if new words appear - Done when: dev server loads declared loop and Studio answers a greeting and help text covers all shortcuts - Estimate: S.

## 2. Order

- First T1 because the base gate must pass before any loop code lands.
- Then T2 because the echo wiring is the S0 deliverable that T3 proves.
- Then T3 because Studio proof plus doc updates need the running loop.

## 3. Factor work included

- Config in env with no keys needed is verified in T1 and T3.
- Uv-only build plus run parity is documented in T3 via help text.
- Logs to stdout from the dev server are observed in T3 smoke.
- Disposability with no persisted state is enforced in T2 review.
- Telemetry stays minimal in S0 with traces deferred to S6 and noted in T3 docs.
- Scale-side factors need no work in S0 with no stores and no HTTP and no cache.

## 4. Risks

- Risk: Exported graph name drifts from `langgraph.json` - Mitigation: Import the graph variable directly in unit hooks and smoke the dev server in T3.
- Risk: Strict type checks fail on new files - Mitigation: Type all signatures and run package lint inside T1 and T2.
- Risk: Placeholder test removal breaks the suite layout - Mitigation: Keep package inits and add `test_graph.py` while keeping the whole suite green.
- Risk: Scope creep pulls factory or persistence or HTTP into S0 - Mitigation: Defer factory to S2a plus settings and HTTP to S1 and reject diffs beyond echo plus validation.
- Risk: New words trip the spell gate - Mitigation: Add valid words to `.codespellignore` inside the same diff per repo rules.
