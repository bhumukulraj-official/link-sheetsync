# Deployment, integrations and operations — SheetSync

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, Shopify app, Google Sheet, database or production URL exists yet. Runtime: one Node.js integration worker with operator-only configuration and a small run/error log/export surface, plus an event/metadata store. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One supported Node.js host/VM with HTTPS and raw-body webhook support, one event/metadata database and private run-log export storage if used.
- One client-owned Shopify app/store with approved scopes, HMAC secret and new-order webhook version (SS-01). One client-owned Google Sheet with approved ownership, sheet ID/range, columns and mapping version (SS-02).
- Client owner supplies buyer-PII minimization/retention/excluded fields (SS-03), deduplication key/row key/replay behavior (SS-04), retry classification/backoff/max attempts/rate limits/manual retry owner (SS-05), run-log fields/export format/access (SS-06), representative order/sheet fixtures and acceptance signatory.
- The client pays Shopify, Google, hosting and other provider fees directly. No Telegram account or dashboard is required.

## Provider-specific readiness

Close SS-01 to SS-06 before activation. Verify `../architecture/INTEGRATION_CONTRACT_SHOPIFY.md` and `../architecture/INTEGRATION_CONTRACT_GOOGLE_SHEETS.md` in test mode: HMAC/raw payload, event persistence before acknowledgement, duplicate event, Sheets permission/append, row reference and retry. A Sheets failure must leave a visible retryable run and no false `written` status.

## Environment separation

Use separate synthetic development, staging and production stores, spreadsheets, databases and export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `OPERATOR_AUTH_SECRET`, `DATABASE_URL` — operator surface origin, operator authentication and event/metadata store.
- `SHOPIFY_SHOP_DOMAIN`, `SHOPIFY_API_KEY`, `SHOPIFY_API_SECRET`, `SHOPIFY_SCOPES`, `SHOPIFY_WEBHOOK_SECRET`, `SHOPIFY_WEBHOOK_VERSION` — approved store/webhook.
- `GOOGLE_SHEET_ID`, `GOOGLE_SHEET_RANGE`, `GOOGLE_CREDENTIALS_FILE`, `SHEET_MAPPING_VERSION` — approved sheet/mapping.
- `EVENT_DEDUP_KEY`, `SHEET_ROW_KEY`, `RETRY_MAX_ATTEMPTS`, `RETRY_BACKOFF_SECONDS`, `SHEETS_RATE_LIMIT` — idempotency/retry controls.
- `RUN_LOG_FIELDS`, `RUN_LOG_EXPORT_FORMAT`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `BUYER_PII_FIELDS`, `EVENT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private run log, retention and sanitized logging.

Never commit Shopify/Google credentials, buyer order data, sheet contents or operator secrets. Use synthetic orders/sheets until production PII/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision the event/metadata store and private export storage. Back up before migration, then apply the controlled migration (proposed `npm run db:migrate`). Restrict network, database and storage access.
3. Deploy the staging worker with proposed `npm run start:worker` and the operator surface with `npm run start:operator` behind HTTPS. Configure the Shopify test webhook with raw-body HMAC verification. Run F1–F4 smoke and failure cases: invalid HMAC, duplicate event, Sheets denial/schema/rate limit and failed export.
4. Verify one synthetic order from signed webhook → persisted event → mapped sheet row → run log/export. Replay the event and confirm no duplicate row; retry a transient Sheets failure with the same event/row key and confirm one row and correct attempts/evidence.
5. Deploy production only after client approval. Record version, migration, mapping/retry versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client owner/technical contact owns event-store/run-log backups, Shopify/Google credential recovery and buyer-PII retention. Proposed baseline until SS-03/SS-08 close: daily encrypted event-store and private-export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Event/order/sheet/run-log/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe HMAC failures, old/unwritten events, Sheets permission/rate errors, retry exhaustion, export failures, event-store health and backup age. Alert through one client-approved channel without buyer order payloads or secrets. Track Shopify/Google/hosting usage against the approved cap and pause writes on repeated permanent failure or permission loss.

## Minimal incident runbook

- **Shopify/Sheets outage or expired credential:** pause writes, preserve persisted events, rotate/re-authorize and replay idempotently; verify no duplicate sheet rows.
- **Incorrect mapping/row:** pause writes, preserve mapping/version/event evidence, obtain owner correction and reconcile affected rows before resuming.
- **Buyer-PII exposure:** revoke affected sessions/exports/credentials, stop public sharing, preserve sanitized evidence and notify the owner under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production host, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
