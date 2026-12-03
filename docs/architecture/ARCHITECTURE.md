# Architecture — SheetSync

Status: approved minimal design. No source code, migrations or runtime behavior is claimed to exist.

## Deployment shape and modules
**Node.js integration worker with a small configuration file (no dashboard).** Prefer one deployable business backend to keep the ₹25,500 envelope realistic. The list originally suggests: `Node.js (Webhooks), Google Sheets API, Telegram Bot`. Select maintained supported versions during implementation; do not freeze Next.js 14 or particular AI model names merely because the idea list mentions them.

Modules: identity/configuration → order, sheetrow, alert → provider adapters → audit/error handling. UI requests pass through server-side validation and domain permissions before database writes or provider calls. For a worker-only tool, configuration uses an operator-only file/environment, not unnecessary registration screens.

Data flow: authorized input → validation/limits → persist minimal record → apply domain logic → human review where required → authorized external action/export → persisted outcome. Slow external operations use a bounded job table/worker where necessary. Start with cron or Postgres-backed job records; add Redis/BullMQ only if workflow concurrency/retry demands justify the extra service (the workflow-builder idea may warrant it after measurement).

## Conceptual data model
- `Event(providerId,payloadHash,status)`
- `SheetRow(eventId,rowNumber)`
- `Delivery(eventId,target,attempts,status)`
- Add stable IDs, created/updated timestamps and owner/business scope to persisted entities; keep personal fields only when required.
- Job/Event when asynchronous: id, sourceEventId (unique per provider), entityId, state, attempts, nextAttemptAt and sanitized lastError. Replaying the same event must not duplicate an external effect.
- AuditEntry: actor, action, resource, timestamp, outcome; redact tokens and sensitive bodies.

Storage proposal: **PostgreSQL for business records and job/event state**. Objects are private by default and referenced by key; downloads require authorized expiring links. DB foreign keys and indexes are to be implemented after entity/volume approval, not presumed present. Enforce relationship ownership and unique provider IDs. Store financial values as integer paise with currency; choose exact decimal arithmetic for rates/quantities, and define rounding before invoice/royalty/calorie-independent calculations.

## State flow and invariants
`received → signature_verified → persisted → written → notified_or_retry`

Reject actions that do not apply to the current state; use a version/transaction guard on competing mutations. A failed provider action preserves retryable state and visible failure evidence. Finished/approved financial or contractual outputs are versioned rather than silently overwritten. No public publication or irreversible write is triggered merely by displaying a preview.

## Security and privacy model
- Default single-business scope. Every resource query checks ownership/membership; role checking alone is insufficient. Explicitly public pages expose only publishable fields.
- Operator authentication: use one maintained auth mechanism with secure sessions/CSRF protection as applicable. If worker-only, restrict OS/service account and configuration access instead. No phone OTP requirement without a real user need.
- Store secrets on the server/environment; encrypt long-lived provider tokens and rotate on handover. HTTPS; never ship a service key to browser JavaScript.
- Validate file type/size and identifiers; sanitize rendered rich text; parameterize DB access; rate-limit public entry points; avoid private-network URL fetching and revalidate redirects/DNS for any URL ingestion.
- Validate provider webhook signature over the required raw payload; reject stale/replayed events when supported; persist before acknowledging when reliable processing requires it.
- Use test data before production. Agree retention/deletion, access logs, backup retention and third-party processing consent with the client. Do not put original client screenshots/data in public portfolios.

## Product-specific safety / design decisions
- Minimize buyer PII sent to Telegram.
- Honor provider rate limits.
- Order event IDs prevent duplicate rows.

These are proposed guardrails, not signed ADRs. Full OpenAPI, database DDL, exhaustive state diagrams and vendor-specific code contracts are intentionally deferred until approved scope/provider access.
