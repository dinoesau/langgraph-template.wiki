# 03 Design - LLD Lite

- Module: s0-echo-loop
- Owner: dinoesau
- Status: Draft
- Architecture link: 02-Architecture section 4 loop Module plus seams S1 and S5 and section 5 minimal runtime path.
- Source: Issue #2 as part of #1 plus REQ-01 and REQ-02 and AC-01 and AC-02.
- Last updated: 2026-10-17

## 1. Responsibility

- This Module proves the deploy contract and loop wiring by returning a deterministic echo reply with no model and no storage and no HTTP.
- This Module must never call a model provider.
- This Module must never import storage code.
- This Module must never import HTTP code.
- This Module must never persist state beyond the in-memory turn.
- Depth comes from a tiny Interface with leverage for two callers across time.
- The external seam lives at the exported `graph` variable.
- The echo function is the first Adapter at that seam and the future chat node replaces it without moving the seam.
- Studio is the first caller now and the HTTP Module becomes the second caller in S1.
- Two callers make this a real seam and not a hypothetical one.
- The deletion test passes because deleting the echo reintroduces dev server failure across Studio and future HTTP.
- Locality holds because greeting logic plus validation plus echo formatting concentrate in one place.

## 2. Interface

- Method: `graph.invoke(state)` returns updated state with one appended assistant message.
- Method: `graph.stream(state)` yields the same update as a stream for Studio compatibility.
- Precondition: State carries a `messages` list with at least one human message containing non-empty text.
- Postcondition: Output appends exactly one assistant message that echoes the last human text.
- Postcondition: Input messages are left unchanged in order and content.
- Invariant: Calls are deterministic for identical input.
- Invariant: Calls need no configuration and no env keys.
- Invariant: Calls perform no network and no side effects.
- Errors: `ValueError` when `messages` is missing.
- Errors: `ValueError` when `messages` is empty.
- Errors: `ValueError` when the last human text is empty or whitespace only.
- The factory shape `make_the_agent` is deferred to S2a and is not part of this Interface.

## 3. Data

- Entity: GraphState - Fields: `messages: list` - Owner: loop Module - Retention: ephemeral per turn with no checkpointer in S0.
- No thread identifier is stored in S0 because persistence lands in S2a.
- No recall text is accepted in S0 because memory lands in S2b.
- No tool payload is accepted in S0 because tools land in S3.

## 4. Behavior

- Happy path: Studio sends a greeting to the dev server.
- Happy path: The dev server loads the `agent` graph from the deploy contract.
- Happy path: The echo node reads the last human message.
- Happy path: The echo node appends one assistant message with the echoed text.
- Happy path: The graph returns the updated state to Studio.
- Edge case empty: Empty text is rejected with `ValueError` and covered by a unit hook.
- Edge case null: Missing `messages` is rejected with `ValueError` and covered by a unit hook.
- Edge case oversized: Long text passes through unchanged with no truncation rule in S0.
- Edge case concurrent: Concurrent turns stay isolated because no shared mutable state exists.
- Failure case missing graph: A missing graph module fails the dev server fast and blocks S0 done.
- Failure case invalid input: Invalid state is rejected before the echo runs.
- Failure case downstream down: No degradation path exists in S0 because no downstream Module is called.

## 5. Dependencies

- Needs `langgraph>=0.6` from the uv lock via Python import for graph wiring.
- Needs `langchain-core>=0.3` from the uv lock via Python import for message types.
- Needs `langgraph-cli` from the dev group via `make dev` for the Studio path.
- Needs no model keys in S0 because no provider is called.
- Needs no Postgres in S0 because no checkpointer exists yet.
- Needs no cache in S0 because no memory exists yet.
- Fallback is fail fast with the install error when deps are missing.
- Versions are pinned through `uv.lock` and the toolchain installs them with `uv sync`.

## 6. Test hooks

- Unit test: Invoke with a fixed greeting proves the echo text matches exactly.
- Unit test: Invoke with empty text proves `ValueError` is raised.
- Unit test: Invoke with missing `messages` proves `ValueError` is raised.
- Unit test: All unit hooks run with no network and no containers.
- Studio smoke: Dev server loads the declared loop and answers a greeting on a fresh thread.
- Toolchain gate: `make test` plus `make lint` plus `make spell_check` stay green.
- Integration test: None in S0 because the default gate must pass without network stores.
- Every error case in section 4 has one hook above.

## 7. Traceability and deferrals

- This design covers REQ-01 plus REQ-02 and AC-01 plus AC-02.
- This design closes issue #2 when the three acceptance boxes go green.
- Factory injection is deferred to S2a design with the persistence Module.
- Thread resume is deferred to S2a design with the checkpointer Adapter.
- Typed settings are deferred to S1 design with the settings Module.
- HTTP translate is deferred to S1 design with the HTTP Module.
- Model fallback is deferred to S3 design with the fallback Module.
