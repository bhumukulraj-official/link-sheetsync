# 14 — Data model and migrations · SheetSync

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** no (same chat as `12` is fine if context is small)
**Run after:** `12-scaffold.md` (test DB works). `13` recommended first.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` ("Conceptual data model"), `ADR.md` ADR-002, both `INTEGRATION_CONTRACT_*.md`, `docs/product/PILOT_SPEC.md` "State and action rules", `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S3 §S6`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** SS-04 (dedup and row key), SS-G3 (stored statuses), SS-03 (retention fields), SS-06 (run-log fields). If an item is not approved, stop; do not create the column or constraint on a guess.
**Human inputs needed:** the approved values from `_state/SPEC-LOCK.md`
**Produces:** migration files, schema definition, seed script with synthetic data, DB test helpers. No protected file except new migrations.

## Role
Senior backend engineer on the SheetSync PostgreSQL schema.

## Context
- Tables: `Event(id, businessId, shop, providerEventId, payloadHash, topic, status, receivedAt)`, `SheetRow(id, eventId, mappingVersion, sheetId, rowKey, rowNumber, status, writtenAt)`, `DeliveryAttempt(id, eventId, attempt, errorClass, sanitizedError, nextAttemptAt, createdAt)`, `RunLog(id, eventId, status, attemptCount, sheetRowRef, startedAt, finishedAt, sanitizedError)`, `ExportBatch(id, businessId, filters, format, status, rowCount, checksum, createdBy)`, `AuditEntry(actor, action, resource, timestamp, outcome)` (`docs/architecture/ARCHITECTURE.md`).
- Unique `(shop, providerEventId)` on `Event`; unique `(sheetId, rowKey)` on `SheetRow` (ADR-002; Sheets contract "Idempotency").
- All entities carry stable IDs, store scope (`businessId`), created/updated timestamps; foreign keys prevent cross-store relationships (ARCHITECTURE).
- Raw payload is not stored: only agreed fields and a SHA-256 `payloadHash` (`INTEGRATION_CONTRACT_SHOPIFY.md` "Data limits").
- Retry needs a "due" lookup: `nextAttemptAt` plus status; attempts are bounded (F3).
- Redaction: `sanitizedError` and `AuditEntry` never hold tokens or buyer PII.
- Seed data is synthetic only (`02-STANDARDS.md §S6`).

## Task
Implement the schema and migrations: tables above with `timestamptz` UTC times, opaque IDs, check constraints on status values (from SS-G3), foreign keys with `businessId` consistency, the two unique constraints, indexes on every foreign key and on due retries (status, `nextAttemptAt`) and on run-log queries (store, status, `startedAt`), and `DeliveryAttempt` unique `(eventId, attempt)`. Add an up and a down for each migration. Add a seed script of synthetic events for one fake store, and test helpers (build event, build run) used by later stages. The docs give `Event` no place for the allow-listed order fields that wait for the sheet write: add one `agreedFields` column only if SS-G3 approves it, holding allow-listed fields only, cleared or minimised after `written` as SS-03 decides. Money-like fields from Shopify are carried as strings or integer minor units, never floats; decide per mapping in SS-02 and note it.

## Process
1. **Explore (read-only):** read the attached docs and `src/` skeleton. Find the migration tool from `PLAN.md`.
2. **Plan:** at most 6 bullets: tables, constraints, indexes, rollback approach, risks. Stop if a gate item is open.
3. **Tests first:** integration tests against a disposable PostgreSQL: duplicate `(shop, providerEventId)` insert fails, duplicate `(sheetId, rowKey)` fails, a `SheetRow` pointing to an event of another `businessId` fails, an invalid status fails, `down` then `up` is clean. Show them failing.
4. **Implement:** schema and migrations.
5. **Verify:** run migrate up, down, up; run format, lint, typecheck, tests, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names for tables and columns, no generic `data`/`meta` columns, no JSON blobs for fields that have a place.
- Standards: `02-STANDARDS.md §S6` (constraints, indexes, UTC, no float money, reversible migrations), `§S3` (no buyer name, email, phone or address columns unless SS-03 approves each), `§S1` (no secret columns; tokens never stored).
- Do not build: users or sessions tables unless SS-G1 requires them, a multi-store registry, tables for Telegram or notifications, a table for raw payloads, soft-delete schemes the docs do not ask for.
- No new dependencies beyond `PLAN.md`.
- Applied migrations are protected after merge; new changes are new migrations.
- No real order data in seeds or fixtures.

## Acceptance (done means)
- [ ] Both unique constraints and status checks enforced by the database (tests prove it: supports SS-F1-F, SS-F3-F, SSX-REPLAY)
- [ ] Cross-store foreign-key mismatch rejected (supports SS-F2-F)
- [ ] Migrations reversible; up/down/up passes
- [ ] Indexes exist for foreign keys, due retries and run-log filters (`EXPLAIN` evidence in report)
- [ ] Format, lint, typecheck, tests, `npm audit` pass
- [ ] No PII columns beyond what SS-03 approves
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not weaken a constraint or edit a test.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs partly covered, (4) new dependencies (none), (5) assumptions (statuses, key), (6) open questions, (7) human review focus: unique constraints, status checks, any column holding buyer data. Propose commit `feat(db): add event, sheet row, attempt, run log tables` and a PR description.

## Stop and ask if
SS-04, SS-G3, SS-03 or SS-06 is not approved. A doc field would need a PII column. A migration would drop data. A constraint cannot express a documented rule.
