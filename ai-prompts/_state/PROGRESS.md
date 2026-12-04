# PROGRESS — SheetSync

Build agents update this file at the end of each stage. Allowed statuses: `NOT STARTED`, `IN PROGRESS`, `DONE (human reviewed)`, `BLOCKED`. Case statuses: `NOT RUN`, `PASS`, `FAIL`. Never mark `PASS` without a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Stage | Status |
|---|---|---|
| `10-discovery-spec-lock.md` | Start | NOT STARTED |
| `11-plan.md` | Start | NOT STARTED |
| `12-scaffold.md` | Start | NOT STARTED |
| `13-ci-guardrails.md` | Start | NOT STARTED |
| `14-data-model.md` | Start | NOT STARTED |
| `15-auth-permissions.md` | Start | NOT STARTED |
| `16-cross-cutting-foundations.md` | Start | NOT STARTED |
| `20-feature-F1.md` | Build | NOT STARTED |
| `21-feature-F2.md` | Build | NOT STARTED |
| `22-feature-F3.md` | Build | NOT STARTED |
| `23-feature-F4.md` | Build | NOT STARTED |
| `30-integration-shopify.md` | Build | NOT STARTED |
| `31-integration-google-sheets.md` | Build | NOT STARTED |
| `35-background-work.md` | Build | NOT STARTED |
| `38-ui-states-and-a11y.md` | Build | NOT STARTED |
| `39-privacy-consent-retention.md` | Build | NOT STARTED |
| `50-unit-test-gap-pass.md` | Test | NOT STARTED |
| `51-integration-tests.md` | Test | NOT STARTED |
| `52-e2e-acceptance.md` | Test | NOT STARTED |
| `53-negative-security-privacy-tests.md` | Test | NOT STARTED |
| `54-concurrency-idempotency-resilience.md` | Test | NOT STARTED |
| `55-test-evidence-register.md` | Test | NOT STARTED |
| `56-accessibility-and-responsive-checks.md` | Test | NOT STARTED |
| `57-performance-smoke.md` | Test | NOT STARTED |
| `60-self-review-and-human-pass.md` | Review | NOT STARTED |
| `61-security-review.md` | Review | NOT STARTED |
| `62-independent-review.md` | Review | NOT STARTED |
| `63-supply-chain-and-license-audit.md` | Review | NOT STARTED |
| `70-deployment-staging.md` | Ship | NOT STARTED |
| `71-backup-restore-runbook.md` | Ship | NOT STARTED |
| `72-handover-docs.md` | Ship | NOT STARTED |
| `73-release-gate-audit.md` | Ship | NOT STARTED |
| `90-bugfix.md`, `91-change-request.md`, `92-resume-context.md`, `93-dependency-update.md` | Utility | n/a (run on demand) |

Skipped by design: `32-payments`, `33-files-and-storage`, `34-llm-features`, `36-realtime-or-live-updates` (reasons in `00-PLAYBOOK.md`).

## Acceptance cases

Doc-defined IDs come from `docs/engineering/TESTING_STRATEGY.md`. `SSX-*` IDs are derived from its "State, provider and idempotency checks" and "Security and operational checks" sections and exist only to make those checks traceable.

| Case ID | Meaning | Owning prompt | Level | Also proven in | Status |
|---|---|---|---|---|---|
| SS-F1-P | Valid HMAC new-order event persisted once with event ID and payload hash | `20` | integration | `50` unit, `52` e2e J1 | NOT RUN |
| SS-F1-F | Invalid HMAC, unknown shop/topic, malformed/oversize, duplicate: rejected or deduplicated, no sheet write | `20` | integration | `30`, `53` | NOT RUN |
| SS-F2-P | Agreed fields and mapping version produce one correct row with event ID/row key | `21` | integration | `52` e2e J1 | NOT RUN |
| SS-F2-F | Sheets denial, wrong sheet/columns, schema mismatch, rate limit, timeout: retryable, no false `written`; Worker cannot change mapping; cross-store write denied | `21` | integration | `31`, `53` | NOT RUN |
| SS-F3-P | Transient failure retries with bounded backoff, one row; replay returns existing event | `22` | integration | `50` unit, `52` e2e J2, `54` | NOT RUN |
| SS-F3-F | Permanent failure stops for operator review; exhausted retries visible; manual retry reuses key, no duplicate; anonymous retry denied | `22` | integration | `53`, `54` | NOT RUN |
| SS-F4-P | Operator filters runs and exports CSV/JSON with required fields plus audit record | `23` | integration | `52` e2e J3 | NOT RUN |
| SS-F4-F | Empty range is true empty state; export failure retryable, events/rows unchanged; anonymous/cross-store denied; no PII/secrets; formulas escaped | `23` | integration | `53` | NOT RUN |
| SSX-STATE | Every legal and illegal transition in `PILOT_SPEC.md` "State and action rules" | `50` | unit | `20`, `22`, `23` | NOT RUN |
| SSX-REPLAY | Same event replayed, and duplicate after a successful write: one event, one row | `20` | integration | `54` | NOT RUN |
| SSX-TIMEOUT | Sheets timeout after successful append, retry with same row key: no duplicate, consistent attempt history | `54` | integration | `21`, `31` | NOT RUN |
| SSX-BACKOFF | Backoff, max attempts and rate-limit behaviour; permanent errors not retried | `22` | unit | `50`, `54` | NOT RUN |
| SSX-HMAC | HMAC over raw payload; unsigned/cross-store denied; Worker cannot change configuration | `20` | integration | `30`, `53` | NOT RUN |
| SSX-CRED | Google credential restricted to approved sheet/scopes; logs and exports exclude tokens and unapproved PII | `31` | integration | `53`, `61` | NOT RUN |
| SSX-OPS | Staging smoke, restore drill, one representative order → sheet → run log verification, labelled test vs live | `70` | manual | `71`, `55` | NOT RUN |

## Decisions and deviations

(empty — agents append: date, prompt, decision or deviation, approver, ADR link if any)
