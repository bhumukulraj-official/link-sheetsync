# Integration contract — Google Sheets row append (SheetSync)

Status: **proposed; sheet ownership, sheet ID/range, columns and Google credential not yet confirmed**. Owner: Client owner + Studio lead. Close SS-02/SS-03/SS-04/SS-05 before build.

| Item | Contract |
|---|---|
| Provider / direction | Google Sheets API; outbound append of one mapped order row to the single approved spreadsheet/range. No bidirectional sync or reads beyond the approved duplicate check. |
| Sandbox vs live | Client-approved test spreadsheet and synthetic orders first; live only after ownership/columns and client approval. |
| Credentials / scopes | Least-privileged OAuth/service-account credential stored server-side, restricted to the approved spreadsheet; rotate at handover. |
| Callback | No webhook is required. The append response supplies the row reference and write evidence. |
| Idempotency | Sheet row key = provider event/order ID. Check-before-append and a persisted unique row key prevent duplicate rows on retry. |
| Failure / timeout | Permission denial, schema/range mismatch, quota/rate limit or timeout leaves the event retryable with sanitized error and no false `written` status. |
| Retry | Bounded exponential backoff for transient failures; permanent failures stop for operator review. Manual retry reuses the same event/row key. |
| Data limits | Only the agreed mapped fields are written; buyer PII is minimized and formula-like values are escaped. Credentials and raw payloads are never written to the sheet or logs. |
| Evidence | The row number/reference and mapping version are stored in the run log and export; Sheets confirmation is required before `written`. |
