# 39 — Privacy, data inventory, erasure and retention · SheetSync

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `21`, `23`, `35` merged. Artifacts: shared PII allow-list, run log and export, retention job.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (SS-03, F2, F4), `ARCHITECTURE.md` "Security and privacy model", `docs/operations/DEPLOYMENT.md` (retention, incident runbook), `docs/handover/HANDOVER.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S3`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** `src/retention/*` (`35`) and `src/export/*` (`23`)
**Gate:** SS-03 (PII fields, retention, exclusions), SS-01 (app type and Shopify mandatory privacy webhooks). Stop if unapproved.
**Human inputs needed:** approved allow-list, retention days, who handles a buyer's erasure request; counsel's confirmation of the store notice (human task)
**Produces:** `src/privacy/*` (allow-list verification, erasure-by-order function), tests that read the allow-list and DB schema, and a draft inventory table inside `_state/SPEC-LOCK.md` (the final inventory is written by `72`). No protected files.

## Role
Senior engineer adding the technical privacy measures for buyer order data in SheetSync.

## Context
- Buyers never interact with SheetSync; they interact with the Shopify store. SheetSync has no consent screen. The store's own notice must cover sheet-based processing, which counsel confirms (`02-STANDARDS.md §S3`). Do not invent a consent flow.
- Data that exists: allow-listed order fields in `Event` until written, a SHA-256 payload hash, row key and row reference in `SheetRow`, sanitized attempts and run records, `ExportBatch` files, and the sheet itself (client-owned).
- Buyer PII is minimised in the sheet, run log and export; excluded fields come from SS-03. Raw payloads are never stored.
- Retention (`EVENT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`) and deletion need written client agreement (`DEPLOYMENT.md`).
- Rights hooks: find and erase one buyer's order across `Event`, `SheetRow`, `RunLog`, `ExportBatch` files, and report that the sheet row is deleted by a human on the client-owned sheet.
- Breach: audit entries and logs must answer what, when, how many, which data (`02-STANDARDS.md §S3`).
- Cases: none in the doc table; derived checks feed `SSX-CRED` (no unapproved PII in logs and exports) and `SS-F4-F` (PII absent).

## Task
(1) A test and a small module that verify the single allow-list is the only source for sheet, run-log, export and `Event` field storage: a new field cannot reach any of them unless added to the allow-list. (2) `eraseByOrder(actor, orderRef)`: operator-only, store-scoped, deletes or anonymises the order's `Event`, `SheetRow`, `DeliveryAttempt`, `RunLog` content and flags affected `ExportBatch` files for regeneration or deletion, records an `AuditEntry` with counts only, and returns the sheet row reference(s) the human must clear. Keep checksum evidence consistent. (3) A scan test that fails if any logger call, error message, fixture or export contains the fake buyer values the test fixtures use. (4) A data-inventory table (draft, in `_state/SPEC-LOCK.md`): data item, purpose, where stored, who sees it, retention, processor. (5) Check whether Shopify's mandatory privacy webhooks apply (SS-01 app type) and, if yes, plan them as a change request, not code here.

## Process
1. **Explore (read-only):** read attached docs, the allow-list, retention job, export.
2. **Plan:** at most 6 bullets: allow-list guard, erasure semantics, scan test, inventory, risks. Ask on gates.
3. **Tests first:** allow-list guard failing when a field is added elsewhere; `eraseByOrder` removes every trace listed and leaves other orders untouched; denied for anonymous and cross-store; scan test catches a seeded leak. Show failing first.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, domain names, no privacy framework.
- Standards: `02-STANDARDS.md §S3` (inventory, minimisation, retention, rights, safeguards, breach readiness, no compliance claim), `§S1` (access control, logs without PII).
- Do not build: consent banners or buyer notices (not SheetSync's surface), buyer self-service portals, analytics or tracking, new processors, deletion of audit trails the owner has not approved, automated deletion of the client's sheet rows.
- No new dependencies.
- Never edit, skip or loosen an existing test.
- Never claim "DPDP compliant". Use "technical measures" wording. List legal questions for counsel (`00-PLAYBOOK.md` §10).
- Use synthetic buyers only.

## Acceptance (done means)
- [ ] One allow-list governs sheet, log, export and stored order fields; a test proves a new field cannot leak elsewhere (supports `SS-F4-F`, `SSX-CRED`)
- [ ] `eraseByOrder` removes or anonymises all stored traces and audits counts only; denied for anonymous and cross-store
- [ ] Leak-scan test passes on logs, errors, exports and fixtures
- [ ] Draft data inventory lists every stored data item with purpose, location, retention and processor
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not delete audit evidence or weaken a test.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions (retention defaults), (6) open questions for counsel, (7) human review focus: allow-list guard, erasure function, inventory accuracy. Propose commit `feat(privacy): add allow-list guard and per-order erasure` and a PR description.

## Stop and ask if
SS-03 is unapproved. Erasure would remove audit or security evidence not approved for deletion. The client-owned sheet would need an automated delete. Anyone asks for a consent screen or buyer notice inside SheetSync.
