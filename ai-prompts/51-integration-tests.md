# 51 — Integration tests · SheetSync

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23`, `30`, `31`, `35`. Artifacts: working F1–F4 and a disposable PostgreSQL for tests.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md`, both `INTEGRATION_CONTRACT_*.md`, `docs/architecture/ARCHITECTURE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S6 §S7`, `_state/PROGRESS.md`
**Anchor:** integration tests added in `20`–`22`
**Gate:** none beyond previously closed decisions
**Human inputs needed:** none
**Produces:** integration test files, fixture builders, a fake Google Sheets HTTP server (reuse from `21`), a Shopify signing helper (reuse from `20`). No production code, no protected file.

## Role
Senior Node.js engineer proving SheetSync's services and routes work together against a real database.

## Context
- Real PostgreSQL (disposable container or schema); services and route handlers exercised together; fakes only at the boundary: Google Sheets HTTP, Shopify sender, clock, randomness (`02-STANDARDS.md §S7`).
- Chains to prove: signed webhook → persisted `Event` → mapped sheet row → `RunLog` → export; transient failure → retry → one row; replay → one event and one row; permanent failure → visible failed run → manual retry → one row.
- Case IDs: `SS-F1-P/F`, `SS-F2-P/F`, `SS-F3-P/F`, `SS-F4-P/F`, `SSX-REPLAY`, `SSX-HMAC`, `SSX-TIMEOUT`.
- Constraints under test: unique `(shop, providerEventId)`, unique `(sheetId, rowKey)`, store-scoped foreign keys.
- Contract tests use synthetic payloads modelled on provider documentation, never real orders.
- The Sheets fake can simulate: success, 403, 404, header mismatch, 429, 5xx, timeout, and "timeout after append succeeded".

## Task
Read what `20`–`23` already cover. Add only what is missing so every doc-defined case ID has an integration-level test and every cross-module chain above runs once end to end inside the process (without the browser). Add tests for: DB-level rejection of a duplicate event or row even if application code is bypassed; a transaction rollback leaving no `Event` without a committed acknowledgement path; a worker restart between persist and write (event picked up later); export created from rows that were retried; run-log counts equal DB counts; denied calls leave data unchanged. Remove no tests; deduplicate by not rewriting existing ones.

## Process
1. **Explore (read-only):** map existing tests to case IDs in a table.
2. **Plan:** at most 6 bullets: missing coverage, harness changes, risks.
3. **Tests first:** write the missing tests; run them; each new test should fail only when the behaviour is wrong (prove by temporarily breaking behaviour on a throwaway branch, report, revert).
4. **Implement:** harness helpers only.
5. **Verify:** format, lint, typecheck, full integration suite twice in different order, audit.
6. **Self-review:** confirm no test depends on order, time or network.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: AAA, small builders, case IDs in names, one idea per test.
- Standards: `02-STANDARDS.md §S7` (real DB, fakes at boundary only, determinism), `§S6` (constraints enforced in DB).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions, no deleted tests or reduced assertions.
- Do not build: product features, e2e browser tests (`52`), load tests (`57`), a mock of the database layer.
- No new dependencies.
- Never edit or loosen an existing test; add only.
- Synthetic data only; no live Shopify or Google calls.
- If a test exposes a defect, stop and report it; do not patch production code in this stage.

## Acceptance (done means)
- [ ] Each of `SS-F1-P/F`…`SS-F4-P/F` has at least one integration test named after it
- [ ] `SSX-REPLAY`, `SSX-HMAC`, `SSX-TIMEOUT` have integration tests
- [ ] DB constraints proven independent of application checks
- [ ] Suite is order-independent and passes twice in a row
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only tests and harness
- [ ] `_state/PROGRESS.md` updated with case-to-test mapping

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not weaken a test.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: Sheets fake realism, DB-bypass tests, any exposed defect. Propose commit `test: add integration coverage for f1-f4` and a PR description.

## Stop and ask if
A defect is found that needs a decision. The fake cannot reproduce a documented Google response. A test would need a real provider.
