# Pilot specification — SheetSync

Status: **Proposed for client confirmation**. Price: **₹25,500**. Buyer: Shopify Store Owner. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Ops teams copy-paste orders into sheets. The buyer is one Shopify store owner/operator. The buyer pays the studio **₹25,500**; tax treatment is unconfirmed. The client pays Shopify, Google, hosting and other provider fees directly.

### Current workflow and cost baseline

Today operations staff copy each Shopify order into a Google Sheet and check for missed or duplicate rows manually. Cost sits in repetitive entry, delayed fulfilment data and correction of mapping/typing errors. Before M1, confirm orders per day, minutes per order, current error/rework rate and the existing sheet/process owner; no labour saving or zero-error claim is made.

### Jobs to be done

1. Receive a signed new-order Shopify webhook for one store.
2. Map the agreed order fields into one Google Sheet.
3. Deduplicate order events and retry transient failures with bounded backoff.
4. Give the operator a visible run/error log and an export instead of a Telegram notification.

### Client-showable outcome

The client can trace one Shopify order from a verified webhook to one correct sheet row, with a run record showing attempts, status and any sanitized error. Replayed events do not create duplicate rows, transient failures retry safely, and the operator can export the run log. Telegram is not part of the pilot.

### Constraints and assumptions

- One store, one Google Sheet, one agreed field mapping, one worker and one production environment. No dashboard, bidirectional sync, historic migration or multiple stores.
- Telegram notification moves to a later priced phase and is replaced by the operator-visible run/error log and export.
- The client supplies Shopify app/scopes/HMAC, sheet ownership/columns, buyer-PII minimization, deduplication key and retry/rate-limit expectations.
- Success means F1–F4 pass, invalid signatures are rejected, duplicate events create no duplicate rows, transient failures recover and the run log/export matches the sheet evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Operator:** configures store/sheet/mapping, views run/error history, retries eligible failures and exports the run log.
- **Worker/service:** verifies Shopify HMAC, persists events, writes sheet rows and retries; cannot change configuration or mark a row written without Sheets confirmation.
- **Shopify/provider:** sends signed webhooks; no interactive app access.
- **Anonymous/public:** no access to configuration, events, run log or export.

### F1 — Receive signed new-order Shopify webhook

- **Actor:** Shopify sends; worker receives.
- **Input:** raw webhook payload, HMAC header, shop/topic/event headers and new-order fields.
- **Output:** `Event` in `received` then `signature_verified`/`persisted` state with provider event ID and payload hash.
- **Validation:** HMAC over the required raw payload, approved shop/topic, payload size/schema and unique provider event/order ID.
- **Empty state:** no events shows an empty run log and the approved connection instructions.
- **Error state:** invalid HMAC, unknown shop, malformed payload or duplicate event is rejected/deduplicated with sanitized evidence and no sheet write.
- **Permission failure:** unsigned/cross-store events are denied; only operator can configure the store.

### F2 — Map agreed order fields into one Google Sheet

- **Actor:** worker writes; operator configures mapping and sheet.
- **Input:** persisted order event, mapping version, sheet ID/range and Google credentials.
- **Output:** one `SheetRow` with event ID, row number, mapping version and write status.
- **Validation:** only agreed fields are mapped; buyer PII is minimized; sheet ownership/columns match; row key/event ID prevents duplicates.
- **Empty state:** no verified events means no sheet write.
- **Error state:** Sheets permission denial, schema mismatch, rate limit or timeout leaves the event retryable with sanitized error and no false written status.
- **Permission failure:** worker cannot change sheet/mapping; cross-store or unapproved sheet writes are denied.

### F3 — Retry transient failures with event deduplication

- **Actor:** worker.
- **Input:** persisted event, attempt count, error classification and next-attempt schedule.
- **Output:** bounded retry attempts and a final `written` or `failed` state with sanitized evidence.
- **Validation:** unique provider event ID and sheet row key; retry only transient errors; bounded exponential backoff/max attempts; permanent errors stop for operator review.
- **Empty state:** no failures shows no retry queue.
- **Error state:** exhausted retries leaves a visible failed run and does not create duplicate rows; operator retry uses the same event/row key.
- **Permission failure:** only operator can trigger manual retry; anonymous/cross-store retry is denied.

### F4 — Operator run/error log and export

- **Actor:** operator reads/exports; worker writes run records.
- **Input:** date/status filters and CSV/JSON export action.
- **Output:** run history with event ID, shop, status, attempts, sheet row reference, timestamps and sanitized error; export with the same approved fields and an audit record.
- **Validation:** filters/fields are bounded; only the operator's store is included; buyer PII is excluded/minimized; formula-like cells are escaped.
- **Empty state:** no runs in range produces a true empty export state.
- **Error state:** export failure is visible and retryable and does not alter events or sheet rows.
- **Permission failure:** anonymous/cross-store export is denied; worker cannot export configuration secrets.

### State and action rules

`received → signature_verified → persisted → written → logged_or_retry`

- Valid HMAC/shop/topic: `received → signature_verified`; invalid signature is rejected with no persistence beyond sanitized security evidence.
- Persist before acknowledging: `signature_verified → persisted`; duplicate provider event IDs return the existing event without a second row.
- Successful Sheets write: `persisted → written`; transient failure moves to retry with the same event/row key; permanent failure is visible for operator review.
- Run/export record: `written → logged_or_retry`; a failed export leaves the run `written` and the export retryable.
- Manual retry of a failed write uses the same event ID and cannot duplicate the sheet row. Telegram is not called.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| SS-01 | Shopify app, store, scopes, HMAC secret and new-order webhook version | Client owner + provider | **Open — blocker** | Blocks F1 and M1 |
| SS-02 | Google Sheet ownership, sheet ID/range, columns and mapping version | Client owner | **Open — blocker** | Blocks F2 |
| SS-03 | Buyer-PII minimization, retention and fields excluded from sheet/log/export | Client owner | **Open — blocker** | Blocks F2/F4 privacy acceptance |
| SS-04 | Deduplication key (provider event/order ID), row key and replay behavior | Studio lead + Client owner | **Open — blocker** | Blocks F2/F3 |
| SS-05 | Retry classification, backoff, max attempts, rate limits and manual retry owner | Studio lead + Client owner | **Open — blocker** | Blocks F3 |
| SS-06 | Run-log fields, export format and access | Client owner | **Open — blocker** | Blocks F4 |
| SS-07 | Telegram is replaced by run/error log + export at ₹25,500; Telegram is later | Studio lead + Client owner | **Resolved for this pilot** | Written in PRD/SCOPE/architecture |
| SS-08 | Named acceptance signatory and representative order/sheet fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| SS-09 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved Shopify, sheet, PII, deduplication, retry and acceptance-owner items must be closed before a development prompt is treated as build-ready.
