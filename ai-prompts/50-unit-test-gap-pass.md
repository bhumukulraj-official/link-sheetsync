# 50 — Unit test gap pass · SheetSync

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23`, `35` merged. Artifacts: a coverage report from the repo's own test command.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` "State and action rules", `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S7`, `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** existing unit tests from `20`–`22`
**Gate:** SS-G3 (statuses) and SS-05 (numbers) so expected values come from approved rules, not from the code
**Human inputs needed:** none
**Produces:** new unit test files only. No production code change, no protected file.

## Role
Senior Node.js engineer finding untested domain logic in SheetSync and covering it honestly.

## Context
- Pure domain units: HMAC verifier, event status transition function, backoff and `nextAttemptAt`, error classification, order-to-row mapper, `escapeSpreadsheetCell`, PII allow-list filter, log redaction, export renderers and checksum, retention cut-off calculation.
- `SSX-STATE`: every legal and illegal transition in `PILOT_SPEC.md` "State and action rules": `received → signature_verified → persisted → written → logged_or_retry`, retry on transient failure, permanent failure for operator review, failed export leaves the run `written`.
- `SSX-BACKOFF`: backoff, max attempts, rate-limit behaviour, permanent errors not retried.
- Unit tests are fast, no I/O, no network, no DB, deterministic clock and jitter.
- Domain logic should have every branch exercised; coverage is a tool to find gaps, not a goal (`02-STANDARDS.md §S7`).
- Expected values must come from the docs and approved decisions, not from reading what the code returns.

## Task
Run the repo's coverage command. List domain files with unexercised branches. For each gap write behavioural tests: the full transition matrix (every state × every event, with illegal ones rejected and unchanged), backoff table across attempts including cap and max attempts, classification table for each documented Google failure class, mapper edge cases (missing optional fields, unknown fields, unicode, very long strings), escaper (each hostile prefix, leading whitespace, benign text unchanged), allow-list filter, redactor, export renderer quoting, checksum stability. Add property-based tests for the state machine and escaper if the stack supports them with an approved library; otherwise generate tables by loop.

## Process
1. **Explore (read-only):** read the coverage report and the domain modules. Find the test style.
2. **Plan:** at most 6 bullets: gaps found, tests to add, expected-value sources. Ask if a rule is ambiguous.
3. **Tests first:** the tests are the work. If a new test fails, decide whether the test or the code is wrong against the docs; report code bugs, do not fix them here. A failing test that reveals a bug stays failing until a human or `90-bugfix` handles it, and is listed in the report.
4. **Implement:** none (no production code).
5. **Verify:** run format, lint, typecheck, unit tests, and coverage again. Show before and after.
6. **Self-review:** remove duplicate tests; confirm none assert implementation details.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour-named tests with case IDs, small builders, one idea per test.
- Standards: `02-STANDARDS.md §S7` (pyramid, determinism, no doubles of the unit under test, state machine completeness).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests or reduced assertion counts. Tests assert behaviour and have readable failure messages.
- Do not build: new features, refactors of production code, integration or e2e tests (those are `51`, `52`).
- No new dependencies unless `PLAN.md` names a property-test library.
- Never edit or loosen an existing test; add only.
- Synthetic fixtures only.

## Acceptance (done means)
- [ ] `SSX-STATE` full transition matrix tested, illegal transitions rejected without side effects
- [ ] `SSX-BACKOFF` table, cap, max attempts and permanent-error rule tested
- [ ] Every branch of domain modules covered or listed with a reason
- [ ] Format, lint, typecheck, unit tests and audit pass; coverage before/after reported
- [ ] Diff contains only new test files
- [ ] `_state/PROGRESS.md` updated (cases and prompt status)

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not weaken or delete a test.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: expected-value sources for transition and backoff tables, any failing test that exposes a bug. Propose commit `test: cover domain logic gaps` and a PR description.

## Stop and ask if
A rule needed for an expected value is undecided (SS-05, SS-G3). A test would require changing production code. A suspected defect needs a decision.
