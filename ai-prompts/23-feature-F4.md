# 23 — Feature F4: operator run/error log and export · SheetSync

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20`, `21`, `22` merged. Artifacts: `RunLog`, `DeliveryAttempt`, permission layer from `15`.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 F4, `ARCHITECTURE.md` (`RunLog`, `ExportBatch`, `AuditEntry`), `docs/engineering/TESTING_STRATEGY.md`, `docs/operations/DEPLOYMENT.md` (export storage), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S3 §S4 §S6`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** `src/intake/*` (F1) and the F3 service style
**Gate:** SS-06 (run-log fields, export format, access), SS-03 (excluded PII), SS-G1 (operator surface). Stop if unapproved.
**Human inputs needed:** approved run-log field list and CSV/JSON choice; where export files live (`EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`)
**Produces:** `src/runlog/*` (query service), `src/export/*` (batch creation, CSV and JSON renderers, storage writer), operator endpoints or commands per SS-G1 (UI states are built in `38`), tests. No protected files.

## Role
Senior Node.js engineer building the run history and export that replace the Telegram alert.

## Context
- Actor: operator reads and exports; worker writes run records (`PILOT_SPEC.md` F4).
- Output fields: event ID, shop, status, attempts, sheet row reference, timestamps, sanitized error. Export carries the same approved fields and an audit record (`PILOT_SPEC.md` F4, `ExportBatch(id, businessId, filters, format, status, rowCount, checksum, createdBy)`).
- Validation: filters and fields bounded (date range and status), only the operator's store, buyer PII excluded or minimised, formula-like cells escaped.
- Empty range yields a true empty state. A failed export is visible and retryable, does not change events or sheet rows, and a failed export leaves the run `written` (`PILOT_SPEC.md` "State and action rules").
- Anonymous and cross-store export denied. Worker cannot export configuration secrets.
- Audit entries: export created, export failed, denied attempts. Logs may need to answer breach questions: what, when, how many, which data (`02-STANDARDS.md §S3`).
- Cases: `SS-F4-P`, `SS-F4-F`.

## Task
Build: `listRuns(actor, filters, page)` (store-scoped, date range and status filters validated, page size capped, max range capped); `createExport(actor, filters, format)` that creates an `ExportBatch`, renders CSV or JSON from the same allow-listed fields as the run log, escapes every cell (CSV and JSON), computes SHA-256 checksum and row count, writes to private storage with an opaque name, records an `AuditEntry`, and marks `completed` or `failed` with a sanitized error; `retryExport(actor, exportId)` that reuses the filters; `readExport(actor, exportId)` that streams only to the operator. Add the HTTP routes or commands chosen in SS-G1 and return the standard error envelope (`16`). Export generation never touches `Event`, `SheetRow` or `DeliveryAttempt`.

## Process
1. **Explore (read-only):** read attached docs, F1 anchor, `15` permission table and `16` escaper.
2. **Plan:** at most 6 bullets: filters, renderers, storage, audit, tests. Ask on open gates; stop.
3. **Tests first:** `SS-F4-P: filters runs by date and status and exports CSV and JSON with the approved fields plus an audit record`; `SS-F4-F: an empty range returns a true empty state and an empty export`; `SS-F4-F: a storage failure marks the batch failed, is retryable, and leaves events and rows unchanged`; `SS-F4-F: anonymous and cross-store export are denied`; `SS-F4-F: PII, tokens and credentials are absent from rows`; `SS-F4-F: formula-like cells are escaped in CSV and JSON`; page size and range caps; checksum matches content. Show failing first.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names (`run`, `exportBatch`), pure renderers, one allow-list.
- Standards: `02-STANDARDS.md §S1` (store scoping, CSV/formula injection, private storage, opaque names, no path traversal, one in-flight export, pagination caps), `§S3` (same PII allow-list as sheet and log), `§S6` (error envelope, 409 on duplicate in-flight export), `§S4` for any UI element added here (deeper UI work is `38`).
- Do not build: charts or dashboards, scheduled or emailed exports, exports to third-party destinations, signed public URLs, Telegram or other alerts, buyer-facing views, filtering by buyer name or email.
- No new dependencies beyond `PLAN.md` (a CSV library only if the plan names it; escaping must still come from the shared helper).
- Never edit, skip or loosen an existing test.
- Export files never contain credentials, raw payloads, or config secrets.
- Synthetic runs and orders only.

## Acceptance (done means)
- [ ] `SS-F4-P` filtered run history and CSV/JSON export with required fields and an audit record
- [ ] `SS-F4-F` empty state, retryable failure with no side effects, denials, PII/secret absence, formula escaping
- [ ] Caps on page size, date range and concurrent exports tested
- [ ] Checksum and row count recorded and verified
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No secrets or buyer data in logs or fixtures
- [ ] Diff contains only F4; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not weaken a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies, (5) assumptions (field list, format), (6) open questions, (7) human review focus: allow-list, escaping, storage path handling, denial tests. Propose commit `feat(export): add run log queries and csv/json export` and a PR description.

## Stop and ask if
SS-06, SS-03 or SS-G1 is unapproved. Export storage location is not decided. A field in the approved list is buyer PII not approved by SS-03. A requirement implies a dashboard or notification.
