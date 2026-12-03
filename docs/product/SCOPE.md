# Scope and commercial plan — SheetSync

**Proposed bounded pilot, pending client acceptance.** Price: **₹25,500**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** Signed new-order Shopify webhook for one approved store/topic, persisted before acknowledgment.
2. **F2:** Mapping of agreed order fields into one Google Sheet with mapping version and unique event/row key.
3. **F3:** Event deduplication and bounded retry of transient failures, with permanent failures visible for operator review.
4. **F4:** Operator-visible run/error log and CSV/JSON export with event ID, status, attempts, sheet row reference, timestamps and sanitized errors.

One store, one sheet, one agreed mapping, one worker and one production environment. Telegram is replaced by the operator run/error log and export.

## Explicitly excluded / later phase

Telegram notification, dashboard, bidirectional sync, historic migration and multiple stores. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹5,100 |
| Implement the approved pilot workflow | ₹14,025 |
| Acceptance tests and defect corrections | ₹3,825 |
| Deployment instructions and handover | ₹2,550 |
| **Total** | **₹25,500** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, AI usage, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | Shopify app/scopes/HMAC, sheet/columns/mapping, PII minimization, deduplication and retry policy confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F4 demonstrated on staging with invalid HMAC, duplicate event, Sheets denial, timeout, exhausted retry, permanent failure and unauthorized export evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and sanitized order/sheet/run-log records | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹12,750 on accepted quote/agreement; 50% ₹12,750 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms Shopify/Google access and mapping. Estimate duration after M1. Telegram, extra stores/sheets, bidirectional sync or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- Shopify HMAC is verified over the raw payload; unsigned/cross-store events are rejected.
- Provider event/order IDs and the sheet row key prevent duplicate rows, including after retry.
- Buyer PII is minimized in the sheet, run log and export. Provider rate limits are honored.
- Telegram is not called. It requires a later written change request and PII review.
