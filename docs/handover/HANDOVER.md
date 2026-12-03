# Handover — SheetSync

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹25,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for signed webhook, sheet mapping, retry/dedup and run-log export |
| Live/staging worker and operator surface | Not deployed | Host/HTTPS URL, operator access and smoke result |
| Event/metadata store and migrations | Proposed only | Migration files, export and tested isolated restore |
| Shopify and Google Sheets access | Not configured | Client-owned app/store/sheet, approved scopes/range and rotated credentials |
| Private run-log export | Not configured | CSV/JSON sample, access policy and retention |
| Operational transfer | Not performed | Commands, worker/scheduler, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named owner signatory and approval date |

## Product-specific artifacts to verify

- Signed new-order Shopify webhook with HMAC/raw-payload verification and event persistence before acknowledgement.
- Agreed order-to-sheet field mapping with buyer-PII minimization and one row per event/order.
- Duplicate event/replay and transient Sheets failure evidence: same event/row key, bounded attempts and no duplicate row.
- Operator run/error history and CSV/JSON export with event ID, status, attempts, row reference and sanitized error.
- Permission evidence: unsigned/cross-store events and anonymous/cross-store export are denied; no Telegram call occurs.

## Open integration/compliance gates

- SS-01: Shopify app, store, scopes, HMAC secret and new-order webhook version — Client owner + provider — **Open — blocker**.
- SS-02: Google Sheet ownership, sheet ID/range, columns and mapping version — Client owner — **Open — blocker**.
- SS-03: buyer-PII minimization, retention and fields excluded from sheet/log/export — Client owner — **Open — blocker**.
- SS-04: deduplication key, row key and replay behavior — Studio lead + Client owner — **Open — blocker**.
- SS-05: retry classification, backoff, max attempts, rate limits and manual retry owner — Studio lead + Client owner — **Open — blocker**.
- SS-06: run-log fields, export format and access — Client owner — **Open — blocker**.
- SS-07: Telegram replaced by run/error log + export — Studio lead + Client owner — **Resolved for this pilot**.
- SS-08: named acceptance signatory and representative order/sheet fixtures — Client owner — **Open — blocker**.
- SS-09: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, Shopify/Sheets/mapping/retry versions, synthetic fixtures, sheet-row/run-log samples and known limitations. Invite the client to its own host, Shopify store and Google Sheet rather than emailing passwords. Rotate temporary Shopify/Google/operator secrets and remove developer access only after the client verifies webhook, sheet write, retry/dedup, export and restore. Confirm event/order/sheet/run-log/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, Shopify/Google test mode, event/row/run IDs, mapping version, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed SheetSync one-store/one-sheet integration pilot**. Do not call it built, Telegram-enabled or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed order/buyer data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm Shopify/Sheets access, PII/mapping/dedup/retry/run-log/export rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
