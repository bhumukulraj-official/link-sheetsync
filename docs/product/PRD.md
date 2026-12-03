# Product requirements — SheetSync

Status: proposed for client confirmation. Budget envelope: ₹25,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

Ops teams copy-paste orders into sheets. The pilot must prove a reliable signed Shopify order-to-sheet sync with deduplication, bounded retry and operator-visible evidence. Telegram is not part of this price.

## Users and intended result

- **Operator:** configures store/sheet/mapping, reviews run/error history, retries eligible failures and exports the run log.
- **Worker/service:** verifies HMAC, persists events, writes sheet rows and retries; cannot change configuration or claim a write without Sheets confirmation.
- **Shopify/provider:** sends signed webhooks; no interactive access.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Receive a signed new-order Shopify webhook for one approved store/topic and persist it before acknowledgment.
2. **F2:** Map the agreed order fields into one Google Sheet with a mapping version and a unique event/row key.
3. **F3:** Deduplicate provider events and retry transient failures with bounded backoff; permanent failures remain visible for operator review.
4. **F4:** Provide an operator-visible run/error log and CSV/JSON export with event ID, status, attempts, sheet row reference, timestamps and sanitized errors.

## Main user journey

Shopify sends a signed new-order webhook; the worker verifies HMAC, persists the event and acknowledges it. The worker maps the agreed fields and writes one sheet row, recording the mapping version and row key. Transient failures retry safely; permanent failures remain visible. The operator reviews the run/error log and exports it. Replayed events do not create duplicate rows, and Telegram is not called.

Domain lifecycle proposal: `received → signature_verified → persisted → written → logged_or_retry`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove invalid HMAC, duplicate event, Sheets permission denial, rate limit/timeout, exhausted retry, permanent failure and unauthorized export before go-live.
- Prove one provider event produces one sheet row and that the run log/export matches the sheet evidence and attempt history.
- No unsupported claims of real-time sync, zero data loss, unlimited orders or Telegram delivery. Agree numeric targets using client-approved representative orders before acceptance.

## Dependencies and launch constraints

- The client supplies Shopify app/scopes/HMAC, sheet ownership/columns, buyer-PII minimization, deduplication key and retry/rate-limit expectations (`PILOT_SPEC.md` §3).
- Telegram notification is replaced by the operator run/error log and export; Telegram is a later priced phase.
- Dashboard, bidirectional sync, historic migration and multiple stores are excluded.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged Shopify/Google credentials, raw-payload HMAC verification, input limits and audit trails for important writes. The operator surface must expose empty/loading/error states and be keyboard accessible where a UI is supplied. Baseline workload is one store and one sheet, not a multi-store integration platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. SS-01 through SS-06 and SS-08 are unresolved build/acceptance blockers; SS-09 is a commercial gate. SS-07 records the resolved decision to replace Telegram with the run/error log and export at ₹25,500.
