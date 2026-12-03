# Architecture — SheetSync

Status: proposed minimal design for the ₹25,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Node.js integration worker with operator-only configuration and a small run/error log/export surface.** Modules: operator configuration → Shopify HMAC webhook intake → event persistence/deduplication → field mapping → Google Sheets writer → bounded retry/attempt history → run log/CSV/JSON export → audit/error handling. No dashboard or Telegram adapter is built.

Data flow: raw Shopify webhook → HMAC/shop/topic validation → persisted event → deduplicated mapping → Sheets append/update with unique row key → attempt/run record → operator export. The event is persisted before acknowledgment. Retries use the same event/row key and bounded backoff; a provider failure leaves visible state and never a false written status.

## Conceptual data model and access

- `Event(id,businessId,shop,providerEventId,payloadHash,topic,status,receivedAt)` — Operator read; Worker create/update. Unique shop + provider event ID.
- `SheetRow(id,eventId,mappingVersion,sheetId,rowKey,rowNumber,status,writtenAt)` — Operator read; Worker create/update. Unique sheet + row key prevents duplicates.
- `DeliveryAttempt(id,eventId,attempt,errorClass,sanitizedError,nextAttemptAt,createdAt)` — Operator read; Worker create. Bounded attempts.
- `RunLog(id,eventId,status,attemptCount,sheetRowRef,startedAt,finishedAt,sanitizedError)` — Operator read/export; Worker create/update.
- `ExportBatch(id,businessId,filters,format,status,rowCount,checksum,createdBy)` — Operator read/create; Worker render/update.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact tokens and buyer PII.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-store/event/row relationships. Provider event/order IDs and sheet row keys are unique. Exact indexes, mapping version and retention are implemented after SS-01 to SS-06 close.

## State flow and invariants

`received → signature_verified → persisted → written → logged_or_retry`

- Valid HMAC/shop/topic: `received → signature_verified`; invalid signature is rejected with no sheet write.
- Persist before acknowledging: `signature_verified → persisted`; duplicate provider event IDs return the existing event without a second row.
- Successful Sheets write: `persisted → written`; transient failure moves to retry with the same event/row key; permanent failure is visible for operator review.
- Run/export record: `written → logged_or_retry`; failed export leaves the run `written` and the export retryable.
- Manual retry of a failed write uses the same event ID and cannot duplicate the sheet row. Telegram is not called.

Reject actions that do not apply to the current state and use version/transaction guards on competing mutations. Replaying a provider event or retry must not duplicate a sheet row. A failed provider action preserves retryable state and visible evidence.

## Security and privacy model

- Single-store scope. Every event, row, run and export query checks store ownership; there are no public routes.
- Run the worker under a restricted service account with operator-only configuration. Verify Shopify HMAC over the required raw payload and reject stale/replayed events when supported.
- Restrict the Google credential to the one approved sheet with minimum scopes. Store secrets server-side and rotate at handover; worker cannot change configuration.
- Minimize buyer PII in the sheet, run log and export; validate payload size, shop/topic, mapping fields and export filters. Escape spreadsheet formula prefixes.
- Record audit entries for configuration, write, retry, export and denied attempts; redact tokens and buyer PII from logs/errors.
- Use Shopify development stores and synthetic orders until production approval. Agree retention/backup and provider terms before live orders.

## Product-specific safety / design decisions

- Shopify HMAC is verified over the raw payload; unsigned/cross-store events are rejected.
- Provider event/order IDs and sheet row keys prevent duplicate rows, including after retry.
- Buyer PII is minimized; provider rate limits are honored.
- Telegram is not called; it is a later-phase decision.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
