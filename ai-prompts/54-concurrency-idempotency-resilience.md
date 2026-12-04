# 54 — Concurrency, idempotency and resilience tests · SheetSync

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23`, `35`, `51`.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` ("State, provider and idempotency checks"), `docs/product/PILOT_SPEC.md` "State and action rules", `docs/architecture/ARCHITECTURE.md` ("State flow and invariants"), `ADR.md` ADR-002, ADR-004, `01-AGENT-RULES.md`, `02-STANDARDS.md §S5 §S6 §S7`, `_state/PROGRESS.md`
**Anchor:** `src/retry/*` tests and `16` claim-helper tests
**Gate:** SS-04, SS-05 (approved key and numbers)
**Human inputs needed:** none
**Produces:** test files and deterministic harness helpers (fixed clock, ID source, controllable Sheets fake). No production code, no protected file.

## Role
Senior engineer proving SheetSync cannot create a duplicate row or lose an event under races, replays and provider faults.

## Context
- "Reject actions that do not apply to the current state and use version/transaction guards on competing mutations. Replaying a provider event or retry must not duplicate a sheet row." (`ARCHITECTURE.md`).
- Duplicate rows are the primary data-quality failure (ADR-002).
- Required scenarios from `TESTING_STRATEGY.md`: replay the same Shopify event; send a duplicate after a successful sheet write; Sheets timeout after a successful append then retry with the same row key; backoff, max attempts and rate-limit behaviour; permanent errors not retried blindly.
- `ExportBatch` and manual retry are competing mutations: manual retry versus scheduled retry; two exports at once.
- One worker is the design, but a restart or second process can still overlap; the lease and unique constraints must hold.
- Cases: `SSX-REPLAY`, `SSX-TIMEOUT`, `SSX-BACKOFF`, `SS-F3-P`, `SS-F3-F`.

## Task
Write deterministic tests with a fixed clock, ID source and jitter, and a Sheets fake whose behaviour is scripted per call: (1) 10 concurrent identical webhooks → one `Event`, one eventual row; (2) same event delivered again after `written` → one row; (3) webhook for the same order with a different delivery ID (if SS-04 keys on order ID) → one row; (4) Sheets append succeeds but the response times out → next attempt finds the row key and does not append; attempt history shows both attempts; final state `written` with the existing row reference; (5) two runners claim simultaneously → one winner; (6) runner crash after append and before DB commit → next run recovers without duplicate; (7) manual retry arriving while a scheduled retry is in flight → one succeeds, other gets 409 or no-op; (8) retry until max attempts with 5xx → final `failed`, exact attempt count; (9) 429 with and without a retry hint → backoff honoured; (10) permanent error → exactly one attempt; (11) DB connection drop mid-claim → no event stuck without a lease expiry; (12) clock moves backwards or jumps → no negative delay; (13) two exports requested concurrently → one in flight, the other rejected.

## Process
1. **Explore (read-only):** read the F3, claim helper and worker code paths and existing tests.
2. **Plan:** at most 6 bullets: scenarios, scripting approach for the fake, how races are made deterministic. Ask if SS-04 leaves replay behaviour ambiguous.
3. **Tests first:** write the scenarios; confirm they fail when the protection is removed on a throwaway branch (report, revert).
4. **Implement:** harness helpers only.
5. **Verify:** run each test 20 times in a loop and show zero flakes; format, lint, typecheck, audit.
6. **Self-review:** no real sleeps; races use explicit barriers or controlled promises.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scripted fakes, barriers not sleeps, case IDs in names.
- Standards: `02-STANDARDS.md §S6` (DB constraints and guards), `§S5` (timeouts, bounded retry, never false success), `§S7` (determinism, no flaky tests).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions, no deleted tests or reduced assertions.
- Do not build: production fixes, distributed locks, an external queue, chaos tooling.
- No new dependencies.
- Never edit or loosen an existing test.
- Synthetic data only; never contact Google or Shopify.
- Quarantine a flaky test only with an issue ID and owner, never silently.

## Acceptance (done means)
- [ ] `SSX-REPLAY` scenarios 1–3 yield exactly one event and one row
- [ ] `SSX-TIMEOUT` scenario 4 proves no duplicate and consistent attempt history
- [ ] `SSX-BACKOFF` scenarios 8–10 prove bounds and no blind retry of permanent errors
- [ ] `SS-F3-F` manual retry race (7) and restart (6) proven
- [ ] 20 consecutive green runs; no sleeps
- [ ] Format, lint, typecheck and audit pass; diff only tests and helpers
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. A real duplicate-row finding is reported, not hidden.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands, loop results and timings, (3) case IDs covered, (4) new dependencies (none), (5) assumptions (SS-04 key), (6) open questions, (7) human review focus: how races are controlled, failing scenarios if any. Propose commit `test: add concurrency and idempotency scenarios` and a PR description.

## Stop and ask if
A scenario reveals a duplicate row or lost event (critical defect). SS-04 leaves a replay rule ambiguous. A test needs real parallel processes beyond the harness.
