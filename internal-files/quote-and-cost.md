# Cost — SheetSync

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹25,500
- Total in paise for payment APIs: 2550000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,100 | 510000 |
| Implement the approved pilot workflow | ₹14,025 | 1402500 |
| Acceptance tests and defect corrections | ₹3,825 | 382500 |
| Deployment instructions and handover | ₹2,550 | 255000 |
| **Total** | **₹25,500** | **2550000** |

## Payment schedule
- Advance, on accepted quote: ₹12,750 (1275000 paise)
- Final, on the agreed review gate: ₹12,750 (1275000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Telegram notification, dashboard, bidirectional sync, historic migration and multiple stores. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| SS-01 Shopify app/store/scopes/HMAC/webhook version | Client owner + provider | Open — blocker | M1; blocks intake |
| SS-02 Google Sheet ownership/ID/range/columns/mapping version | Client owner | Open — blocker | M1; blocks sheet write |
| SS-03 buyer-PII minimization/retention/excluded fields | Client owner | Open — blocker | M1/M2; blocks privacy acceptance |
| SS-04 dedup key/row key/replay behavior | Studio lead + Client owner | Open — blocker | M1; blocks dedup/retry |
| SS-05 retry classification/backoff/max attempts/rate limits/manual owner | Studio lead + Client owner | Open — blocker | M1; blocks retry |
| SS-06 run-log fields/export format/access | Client owner | Open — blocker | M2; blocks export |
| SS-08 acceptance signatory and order/sheet fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| SS-07 Telegram replaced by run/error log + export at ₹25,500; Telegram is later | Studio lead + Client owner | Resolved for this pilot | Written in PRD/SCOPE/architecture |
| SS-09 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
