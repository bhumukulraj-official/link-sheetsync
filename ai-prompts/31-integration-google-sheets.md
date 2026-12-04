# 31 — Google Sheets integration conformance · SheetSync

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `21`, `22` merged, `30` recommended. Artifacts: Sheets writer verified against a fake.
**Attach / @-reference:** `docs/architecture/INTEGRATION_CONTRACT_GOOGLE_SHEETS.md`, `docs/product/PILOT_SPEC.md` F2/F3, `docs/operations/DEPLOYMENT.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S5 §S7`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** `src/sheets/*` (F2) and its fake server tests
**Gate:** SS-02 (sheet, range, columns, mapping version), SS-G5 (credential type, scope, row-key column), SS-05 (rate limits). Stop if unapproved.
**Human inputs needed:** a client-approved **test** spreadsheet, shared only with the restricted test credential; the credential file path in `GOOGLE_CREDENTIALS_FILE` (local only, ignored by git and by `.cursorignore`); written approval to write synthetic rows there
**Produces:** contract tests, a gated live-sheet test script (off by default, requires an explicit env flag and the test sheet ID), findings in `_state/SPEC-LOCK.md`, minimal fixes in `src/sheets`. No protected files.

## Role
Senior integration engineer proving the Google Sheets writer against the real API on a test sheet.

## Context
- Contract: outbound append of one mapped row to the single approved range; reads limited to the duplicate check; credential least-privileged and restricted to the approved spreadsheet; no webhook; append response supplies row reference (`INTEGRATION_CONTRACT_GOOGLE_SHEETS.md`).
- Idempotency: row key = provider event/order ID; check-before-append plus unique persisted row key.
- Failures: permission denial, schema/range mismatch, quota/rate limit, timeout leave the event retryable with sanitized error and no false `written`.
- Live only after ownership, columns and client approval; test sheet and synthetic orders first.
- Credentials and raw payloads are never written to the sheet or logs.
- Cases: `SS-F2-F`, `SSX-CRED`, `SSX-TIMEOUT` (partly), `SS-F3-P` (rate limit behaviour).

## Task
(1) Contract tests: extend the fake Sheets server fixtures to match the current official response and error shapes (success, 400 range, 403, 404, 429 with and without retry hints, 5xx, truncated body, slow response). (2) A **live** conformance script guarded by an explicit flag, targeting only the test sheet ID in env, that appends two synthetic rows, repeats the first (must not duplicate), reads back only the row-key column, and prints counts and a pass/fail. Never run it unless the human has supplied the test sheet and said to run. (3) Verify the credential scope: document exactly which scope was used, whether it grants more than the one sheet, and how sharing restricts it; record under SPEC-LOCK as a finding if broader than the contract wants. (4) Verify header and column mismatch detection against a sheet whose headers differ. (5) Observe quota behaviour: confirm `SHEETS_RATE_LIMIT` throttling holds with a burst against the fake.

## Process
1. **Explore (read-only):** read the contract, F2 writer and fakes; read the current official Sheets API docs for append, values-get and errors.
2. **Plan:** at most 6 bullets: fixtures, live script safeguards, scope checks, risks. Ask for the test sheet and approval; stop until supplied.
3. **Tests first:** write the contract tests; show failures before fixes.
4. **Implement:** minimal fixes in `src/sheets`.
5. **Verify:** format, lint, typecheck, tests, audit. Run the live script only after approval and report exact output with row contents redacted.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scripts are short, flagged and read-only except append to the test sheet.
- Standards: `02-STANDARDS.md §S1` (least privilege, no tokens in logs, formula escaping), `§S5` (timeouts, bounded retry, never false success), `§S7` (fakes at the boundary, synthetic data only).
- Do not build: updates or deletes of sheet rows, reading rows other than the row-key column, creating spreadsheets or tabs, a second sheet, bidirectional sync.
- No new dependencies. If the official client does not support a needed call, stop and ask.
- Never edit, skip or loosen an existing test.
- Never open or print the credential file. Never target the live or production sheet.
- If any real buyer data is found on the test sheet, stop and tell the human.

## Acceptance (done means)
- [ ] `SS-F2-F` each documented failure class is handled as retryable or permanent per `22`, no false `written`
- [ ] `SSX-CRED` credential scope and sharing documented; credential absent from logs, errors and repo
- [ ] Live run (if approved): two rows, one repeat, no duplicate; evidence recorded with sensitive cells redacted
- [ ] Header/column mismatch rejected
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Diff contains only conformance work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not weaken a test, widen the credential scope or retry against a live sheet.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: credential scope finding, live-script guards, any `src/sheets` change. Propose commit `test(sheets): add google sheets contract and guarded live checks` and a PR description.

## Stop and ask if
SS-02, SS-G5 or SS-05 is unapproved. The test sheet or credential is missing or points at a client production sheet. The only available scope grants wider access than one sheet. Quota or billing action is needed.
