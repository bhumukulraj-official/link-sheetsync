# Architecture Decision Records — SheetSync

These records cover the ₹25,500 bounded pilot for one Shopify store, one Google Sheet and an operator run log/export.

## ADR-001 — Node.js integration worker with operator-only configuration

- **Status:** Accepted
- **Context:** The original concept added Telegram to Shopify and Google Sheets. Three outside services plus retry/deduplication exceed the lower-band price. The core job is reliable order-to-sheet sync.
- **Decision:** Build one Node.js integration worker with an operator-only configuration file/environment and a small operator-visible run/error log/export surface. Do not build a dashboard or a Telegram adapter. Keep Shopify and Google Sheets as the two required integrations.
- **Consequences:** The pilot has one deployable worker and two provider contracts. The client must supply Shopify/Google access and the operator log access method. Telegram, multiple stores or a dashboard require a new ADR and scope/price review.

## ADR-002 — PostgreSQL event/run store with idempotent sheet writes

- **Status:** Accepted
- **Context:** Shopify can replay webhooks and Sheets writes can time out after success. Duplicate rows are the primary data-quality failure.
- **Decision:** Use PostgreSQL for `Event`, `SheetRow`, `DeliveryAttempt`, `RunLog`, `ExportBatch` and `AuditEntry`. Enforce a unique provider event/order ID and a unique sheet row key derived from the approved deduplication key. Persist the verified event before acknowledging Shopify and record every attempt with sanitized error/next retry.
- **Consequences:** Replays and retries can be proven idempotent. The client must approve the deduplication key, retention and PII fields. Exact indexes/retention are set after SS-01 to SS-06 close.

## ADR-003 — Worker-only, least-privileged provider access

- **Status:** Accepted
- **Context:** There is no public user journey. The main security boundaries are Shopify HMAC, Google Sheets scope and operator access to configuration/run history.
- **Decision:** Run the worker under a restricted service account with an operator-only configuration path. Verify Shopify HMAC over the raw payload and restrict the Google credential to the one approved sheet with the minimum scopes. Operator access to run log/export uses the host/OS or one maintained operator-only auth mechanism if a UI is supplied. Worker cannot change configuration.
- **Consequences:** No public signup or application user table is required. OS/service-account access, secret rotation and operator offboarding become handover items. A multi-user dashboard or multi-store service needs a new ADR.

## ADR-004 — Bounded retry and operator-visible run/export instead of Telegram

- **Status:** Accepted
- **Context:** Telegram was the third outside API and would also receive buyer PII. Reliability is already part of the core job; the operator needs failure visibility without another provider.
- **Decision:** Use a PostgreSQL-backed retry loop with bounded exponential backoff and error classification. Retry only transient failures, stop permanent failures for operator review, and keep the same event/row key. Expose run/error history and CSV/JSON export to the operator with sanitized errors and minimized buyer PII. Do not call Telegram.
- **Consequences:** Provider outages leave visible queued/failed runs rather than false success. The operator must review permanent failures. Telegram or other notifications require a later provider contract, PII review and scope/price decision.
