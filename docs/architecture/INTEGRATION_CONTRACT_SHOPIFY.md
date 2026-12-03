# Integration contract — Shopify new-order webhook (SheetSync)

Status: **proposed; Shopify app, store, scopes, HMAC secret and webhook version not yet confirmed**. Owner: Client owner + Studio lead. Close SS-01/SS-04/SS-05 before build.

| Item | Contract |
|---|---|
| Provider / direction | Shopify Admin/webhook platform; inbound `orders/create` (new-order) event for one approved store to SheetSync. No outbound order writes. |
| Sandbox vs live | Shopify development store/test webhook and synthetic orders first; live only after client approval. |
| Credentials / scopes | Server-side app secret/token reference with minimum order-read/webhook scope; rotate at handover. |
| Webhook/callback | Verify HMAC over the required raw payload, validate shop/topic/event headers and schema, persist before acknowledging. Invalid HMAC/unknown shop is rejected with sanitized security evidence. |
| Idempotency | Unique shop + provider event/order ID; replay returns the existing event and cannot create a second sheet row. |
| Failure / timeout | Malformed payload, timeout or provider outage leaves a visible retry/security state and no fabricated order. |
| Retry | Shopify-managed delivery retry is handled by idempotent persistence; transient app failures use bounded backoff and permanent failures stop for operator review. |
| Data limits | Store only agreed order fields and a payload hash; buyer PII is minimized and excluded from logs/exports where not approved. |
| Boundary | This contract covers intake only. The Google Sheets write is a separate contract and must succeed before the event is marked `written`. |
