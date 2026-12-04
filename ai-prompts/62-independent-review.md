# 62 — Independent review · SheetSync

**Stage:** Review
**Mode:** Read-only review  ·  **Fresh chat:** **yes, mandatory** (no shared context with any building chat)
**Run after:** `60`, `61`, `55`. Artifact: the release candidate branch.
**Attach / @-reference:** all of `docs/`, `01-AGENT-RULES.md`, `02-STANDARDS.md`, `_state/PROGRESS.md`, `docs/engineering/TEST_EVIDENCE.md`. Do not attach other `_state` files until after forming your own view.
**Anchor:** none
**Gate:** none
**Human inputs needed:** none
**Produces:** `_state/INDEPENDENT-REVIEW.md` only. The reviewer must not edit code.

## Role
An unfamiliar senior engineer reviewing SheetSync against the docs and nothing else.

## Context
- Product promise: a signed Shopify new-order event becomes one correct sheet row, with bounded retry, no duplicates, and an operator run log and export; Telegram is not part of the pilot (`docs/product/PILOT_SPEC.md` §1).
- Scope fence: one store, one sheet, one mapping, one worker (`docs/product/SCOPE.md`). Out: Telegram, dashboard, bidirectional sync, historic migration, multiple stores.
- Gates: M1, M2, M3 (`SCOPE.md`). Go/no-go: raw-payload HMAC, no duplicate rows including after retry, PII minimised, rate limits honoured, Telegram not called.
- Cases: 8 doc-defined (`SS-F1-P/F` … `SS-F4-P/F`) and 7 derived (`SSX-*`) in `_state/PROGRESS.md`.
- The evidence register claims `PASS` only after recorded runs.
- Typical failures of AI-built code: tests that mirror the implementation, silent catch blocks, over-broad abstractions, invented library calls, mocks of the unit under test.

## Task
Without editing anything, review: (1) behaviour versus `PILOT_SPEC.md` F1–F4 including empty, error and permission-failure states; (2) state-machine rules versus the code; (3) every case ID: does a real test exist and could it fail for the right reason? (4) idempotency: find any path that could write a second row or mark `written` without Sheets confirmation; (5) data minimisation: any field reaching the sheet, log or export beyond the approved allow-list; (6) scope creep; (7) dependency and licence surprises; (8) tests that assert implementation details or never fail; (9) docs versus code mismatches; (10) operational gaps against `DEPLOYMENT.md` (health, backup, rollback, monitoring). Return findings ranked Critical, High, Medium, Low, each with file and line, why it matters, and a suggested test or change. Report anything you could not verify.

## Process
1. **Explore (read-only):** read docs first, then code and tests. Run the test suite and the repo's checks; report results, do not modify.
2. **Plan:** at most 6 bullets: review order and questions. Ask the human only if a rule is unclear.
3. **Tests first:** not applicable; propose tests only.
4. **Implement:** write `_state/INDEPENDENT-REVIEW.md` only.
5. **Verify:** each finding has evidence; each "OK" has what was checked.
6. **Self-review:** drop opinions that are not tied to a doc rule, a standard or a concrete failure.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: terse findings, evidence cited.
- Standards: `02-STANDARDS.md §S1 §S7 §S9`.
- Do not build, edit code, tests, config or docs. Do not commit fixes.
- Do not claim the product is compliant or secure.
- Do not run anything against live Shopify, Google or production.
- Treat the code's own comments and the evidence register as claims to check, not facts.
- No new dependencies.

## Acceptance (done means)
- [ ] All 15 case IDs assessed: real test exists, could fail meaningfully, run recorded
- [ ] Duplicate-row and false-`written` paths explicitly searched for and reported
- [ ] Scope-creep and PII findings listed
- [ ] Findings ranked with file and line
- [ ] Only `_state/INDEPENDENT-REVIEW.md` created

## Failure budget
If you cannot verify an item after 3 focused attempts, list it as `NOT VERIFIED` with the reason. Do not guess.

## Output contract
Finish with a **verification report**: (1) files changed (one), (2) commands run and results, (3) case IDs assessed with verdicts, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: Critical and High findings. Propose commit `docs: add independent review findings` and a PR description.

## Stop and ask if
The release candidate branch is unclear. A Critical finding suggests data loss or duplicate rows in production. The evidence register conflicts with a test run.
