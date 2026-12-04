# 21 — Feature F2: map agreed fields into one Google Sheet · SheetSync

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20-feature-F1.md` merged. Artifacts: persisted `Event` rows, F1 files as golden example, `escapeSpreadsheetCell`.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 F2, `docs/architecture/INTEGRATION_CONTRACT_GOOGLE_SHEETS.md`, `ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S3 §S5 §S6`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** `src/intake/*` from `20` (copy its structure, naming, error handling and test style)
**Gate:** SS-02 (sheet, range, columns, mapping version), SS-03 (field allow-list), SS-04 (row key), SS-G5 (row-key column, credential type and scope). Stop if unapproved.
**Human inputs needed:** approved column list and order; a test spreadsheet shared with the test credential (needed only in `31`)
**Produces:** `src/mapping/*` (pure mapper), `src/sheets/*` (writer behind an interface, Google HTTP client wrapper), fake Sheets HTTP server for tests, `SheetRow` persistence, tests. No protected files.

## Role
Senior Node.js engineer writing the order-to-row mapper and idempotent Sheets writer.

## Context
- Actor: the worker writes; the operator configures mapping and sheet. The Worker cannot change sheet or mapping (`PILOT_SPEC.md` F2).
- Output: one `SheetRow` with event ID, row number, mapping version and write status. Row key = provider event/order ID (SS-04) with unique `(sheetId, rowKey)`.
- "Check-before-append" prevents duplicates after a timeout that succeeded; no reads beyond that check (`INTEGRATION_CONTRACT_GOOGLE_SHEETS.md`). SS-G5 decides how the key is found in the sheet.
- Mapping covers only agreed fields; buyer PII minimised via the shared allow-list; formula-like values escaped.
- Failures: permission denial, wrong sheet/columns, schema mismatch, rate limit, timeout leave the event retryable with sanitized error and **no false `written`**. Sheets confirmation (row reference) is required before `written`.
- Evidence stored: row number, mapping version, sheet ID (run log and export read them).
- Cases: `SS-F2-P`, `SS-F2-F`, `SSX-TIMEOUT` (partly), `SSX-CRED` (partly).

## Task
Build `mapOrderToRow(event, mapping)` as a pure function that returns the ordered cell values for the approved columns and the mapping version, escaping every cell. Build the Sheets writer: given a `persisted` event, take the claim (`16` helper), check the sheet for the row key, append one row if absent, parse the response for the row reference, then in one transaction insert `SheetRow` and move the event to `written`. On any failure classify the error (class only; the retry decision belongs to `22`), record a sanitized `DeliveryAttempt`, and leave the event retryable. The writer is an interface with the Google client behind it, with a per-call timeout from config. Tests use a fake HTTP server shaped like Google's documented Sheets responses, not a mock of the writer.

## Process
1. **Explore (read-only):** read attached docs, the F1 anchor, `16` helpers. Look up the current Google Sheets API request and response shapes and error codes in the official docs; record them in SPEC-LOCK.
2. **Plan:** at most 6 bullets: mapper contract, writer flow, duplicate-check approach, tests, risks. Ask on open gates and stop.
3. **Tests first:** unit: mapper (agreed fields only, unknown fields dropped, hostile `=cmd|...` strings escaped, mapping version carried, PII-field absence). Integration with the fake Sheets server: `SS-F2-P: writes one correct row with event ID, row key and mapping version`; `SS-F2-F`: 403, 404 range/sheet, header mismatch, 429, 5xx, timeout each leave the event retryable with sanitized error and no `SheetRow`; `SS-F2-F: Worker cannot change mapping`; `SS-F2-F: cross-store event is not written`. Show failing first.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: mirror `src/intake`, pure mapper, thin client wrapper, domain names (`rowKey`, `mappingVersion`).
- Standards: `02-STANDARDS.md §S1` (formula escaping, least-privilege credential, no tokens in errors), `§S3` (allow-list shared with run log and export), `§S5` (timeout on every Google call), `§S6` (transaction around `SheetRow` insert plus status change; DB unique key is the authority).
- Do not build: reading orders back from the sheet, updates to existing rows, multiple sheets or mappings, a mapping editor UI, historic migration or backfill, Telegram.
- No new dependencies beyond `PLAN.md` (the Google client choice must come from SPEC-LOCK; if the official client is not listed, stop and ask).
- Never edit, skip or loosen an existing test.
- Never log row contents, credential file contents or tokens. Error text is class and code only.
- Use synthetic orders and the fake server only. Do not contact Google in this stage.

## Acceptance (done means)
- [ ] `SS-F2-P` one correct row, event moves to `written` only after Sheets confirms
- [ ] `SS-F2-F` every failure class leaves a retryable event, sanitized error, no `SheetRow`, no false `written`
- [ ] Hostile values are escaped; PII outside the allow-list never reaches a cell
- [ ] Tests at unit and integration levels, named after case IDs
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No secrets or buyer data in logs or fixtures
- [ ] Diff contains only F2; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not weaken a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions (duplicate-check approach), (6) open questions, (7) human review focus: mapper allow-list, transaction around write and status, escaping. Propose commit `feat(sheets): map orders and append one row per event` and a PR description.

## Stop and ask if
SS-02, SS-03, SS-04 or SS-G5 is unapproved. The sheet's columns do not match the approved mapping. A row key cannot be found without reading more of the sheet than the contract allows. A credential scope broader than one sheet is the only option.
