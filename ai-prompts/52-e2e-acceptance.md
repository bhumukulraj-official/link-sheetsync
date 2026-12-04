# 52 — End-to-end acceptance journeys · SheetSync

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`, `38` (if a web surface), `35`. Artifacts: worker and operator surface runnable against a disposable DB and the fake Sheets server.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md`, `docs/product/PRD.md` ("Main user journey"), `01-AGENT-RULES.md`, `02-STANDARDS.md §S7`, `_state/PROGRESS.md`
**Anchor:** the F1 integration tests (for fixtures) and any existing e2e file
**Gate:** SS-08 (representative order/sheet fixtures; use synthetic until supplied)
**Human inputs needed:** representative synthetic order fixtures approved by the client owner
**Produces:** e2e test files and a runner script. No production code, no protected file.

## Role
Senior QA engineer writing the minimum end-to-end tests that prove the SheetSync pilot journeys.

## Context
- Only critical journeys belong here; cases a lower level already proves are not repeated (`02-STANDARDS.md §S7`).
- **J1:** a signed new-order webhook is received, persisted, written as one correct sheet row, and a run record shows the status and row reference (`SS-F1-P`, `SS-F2-P`).
- **J2:** a transient Sheets failure is retried with bounded backoff and the sheet ends with exactly one row; the run log shows the attempt history (`SS-F3-P`). Replay of the same event afterwards leaves one row.
- **J3:** the operator filters runs by date and status and exports CSV/JSON; the export matches the run log and the sheet evidence (`SS-F4-P`).
- "Success means F1–F4 pass, invalid signatures are rejected, duplicates create no duplicate rows, transient failures recover and the run log/export matches the sheet evidence" (`PILOT_SPEC.md` §1).
- Time uses an injected clock; no sleeps. The Sheets side is the fake server shaped like Google's responses.
- If the operator surface is non-web (SS-G1), J3 drives the CLI or API instead of a browser.

## Task
Write three journey tests named `J1`, `J2`, `J3` with case IDs in titles. Each starts the real worker and operator surface against a disposable PostgreSQL and the fake Sheets server, drives them only through their external interfaces (signed HTTP request, operator endpoints or browser), and asserts final observable state: sheet rows in the fake, run-log content, export file content and checksum. Add one short negative journey: a forged signature is rejected and the sheet and run log stay empty (`SS-F1-F`). Keep total e2e run time small and stable.

## Process
1. **Explore (read-only):** read existing tests, the harness, and the operator surface.
2. **Plan:** at most 6 bullets: runner, fixtures, assertions. Ask if SS-G1 changes the driver.
3. **Tests first:** write the journey tests; run them; confirm each fails when the underlying step is broken (break one step temporarily, report, revert).
4. **Implement:** a small runner and fixtures only.
5. **Verify:** format, lint, typecheck, e2e suite three times in a row, audit. Report timings.
6. **Self-review:** no flaky waits; failure messages readable.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: readable step names, no page-object frameworks unless planned.
- Standards: `02-STANDARDS.md §S7` (small E2E set, deterministic), `§S4` (use accessible selectors: role and label rather than CSS paths), `§S1` (no real secrets).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions, no deleted tests or reduced assertions.
- Do not build: more than the three journeys plus one negative; exhaustive UI tests; cross-browser matrices; production smoke tests.
- No new dependencies beyond `PLAN.md` (a browser test tool must be named there if a web surface exists).
- Never edit or loosen an existing test.
- Synthetic data only. No live Shopify, Google or production URLs.

## Acceptance (done means)
- [ ] J1 proves `SS-F1-P` and `SS-F2-P` end to end
- [ ] J2 proves `SS-F3-P` including replay leaving one row
- [ ] J3 proves `SS-F4-P` and run log, export and sheet evidence agree
- [ ] Negative journey proves `SS-F1-F` forged signature has no effect
- [ ] Three consecutive green runs; no sleeps
- [ ] Format, lint, typecheck and audit pass; diff only tests
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not add waits or weaken assertions.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands, timings and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: assertions on sheet content and export checksum. Propose commit `test(e2e): add pilot journeys j1-j3` and a PR description.

## Stop and ask if
A browser tool is not in `PLAN.md`. A journey needs a live provider. SS-08 fixtures differ from the synthetic ones in a way that changes mapping.
