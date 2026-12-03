# Testing and acceptance — SheetSync

Status: **cases defined; execution not yet recorded**. Use an approved Shopify development store, synthetic orders and a test Google Sheet. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| SS-F1-P / SS-F1-F | Receive signed Shopify webhook | **Pass:** a valid HMAC new-order event for the approved shop/topic is persisted once with provider event ID and payload hash. | **Fail:** invalid HMAC, unknown shop/topic, malformed/oversize payload or duplicate event is rejected/deduplicated with no sheet write; unsigned/cross-store events are denied. |
| SS-F2-P / SS-F2-F | Map fields to one Sheet | **Pass:** the agreed fields and mapping version produce one correct row in the approved sheet with event ID/row key. | **Fail:** Sheets permission denial, wrong sheet/columns, schema mismatch, rate limit or timeout leaves a retryable event and no false written status; worker cannot change mapping; cross-store write is denied. |
| SS-F3-P / SS-F3-F | Deduplicate and retry | **Pass:** a transient failure retries with bounded backoff and writes one row; a replay returns the existing event. | **Fail:** permanent failure stops for operator review; exhausted retries leaves a visible failed run; manual retry uses the same event/row key and creates no duplicate row; anonymous retry is denied. |
| SS-F4-P / SS-F4-F | Run/error log and export | **Pass:** the operator filters runs and exports CSV/JSON with event ID, status, attempts, row reference, timestamps and sanitized error plus an audit record. | **Fail:** empty range is a true empty state; export failure is retryable and leaves events/rows unchanged; anonymous/cross-store export is denied; buyer PII/secrets are absent and formula cells are escaped. |

## State, provider and idempotency checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including invalid signature, duplicate event, transient/permanent failure, exhausted retry and failed export.
- Replay the same Shopify event and send a duplicate after a successful sheet write; confirm one event and one sheet row.
- Simulate Sheets timeout after a successful append, then retry with the same row key; confirm no duplicate row and a consistent attempt history.
- Verify backoff/max attempts/rate-limit behavior and that permanent errors are not retried blindly.

## Security and operational checks

- HMAC is verified over the raw payload; unsigned/cross-store requests and operator configuration changes by worker are denied.
- Google credential is restricted to the approved sheet/scopes; logs/exports exclude tokens and unapproved buyer PII.
- Staging smoke, backup restore and one representative order/sheet/run-log verification are recorded before M3. Shopify/Google test versus live evidence is labelled.

## Release gate / evidence register

No unresolved critical/high security, duplicate-row or data-loss defect is accepted. The business owner approves F1–F4, mapping/PII/retry policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Sync evidence | Provider event ID, mapping version, sheet row key/reference and sanitized write result |
| Retry/export evidence | Attempt history, backoff/final state, export batch/checksum and audit record |
| Handover | Accepted limitations, credential/retention owner and client signatory |
