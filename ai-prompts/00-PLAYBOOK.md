# 00 — Playbook · SheetSync (for the human running the agents)

## 1. What this is
- **Product:** every new Shopify order for one approved store is verified, saved, and appended as one row to one Google Sheet, with bounded retry and an operator run/error log with CSV/JSON export. Pilot price ₹25,500, one store, one sheet, one mapping, one worker. Telegram is replaced by the run log and export.
- **Stack:** Node.js worker + PostgreSQL (ADR-001/002); language, framework and ORM are open (SS-G2).
- **Gates (`docs/product/SCOPE.md`):** M1 scope feasibility (Shopify/Sheets access, mapping, PII, dedup, retry confirmed) · M2 reviewable pilot (F1–F4 on staging with failure evidence) · M3 handover (acceptance tests, deployment instructions, restore and sample evidence, named signatory).
- Nothing is built yet. Code goes in this repo's root. Prompts are in `ai-prompts/`; agents keep working files in `ai-prompts/_state/`.

## 2. Run order
Numeric order, with one exception: **`16` runs before any `20`+ prompt.** `20`–`23` are built against fakes; `30`–`31` then prove the real provider contracts.

| # | Prompt | Mode · Fresh chat | Attach | Expected artifact | Checkpoint for you |
|---|---|---|---|---|---|
| 1 | `10-discovery-spec-lock` | Plan, read-only · yes | all `docs/`, `01`, `02` | `_state/SPEC-LOCK.md` | Answer every question; approve or edit each ASSUMPTION |
| 2 | `11-plan` | Plan · yes | + SPEC-LOCK | `_state/PLAN.md` | Approve slices and the dependency list |
| 3 | `12-scaffold` | Agent · yes | + PLAN | tooling, `AGENTS.md`, `.cursorignore`, README, first commit | Do the commands run on a clean clone? |
| 4 | `13-ci-guardrails` | Agent · yes | + scaffold | CI, CODEOWNERS, PR template | Review workflows; set branch protection yourself |
| 5 | `14-data-model` | Agent · no | + PLAN | schema, migrations, seed | Review constraints against ADR-002 |
| 6 | `15-auth-permissions` | Agent · no | + SPEC-LOCK (SS-G1) | operator access, role checks | Review denial tests |
| 7 | `16-cross-cutting-foundations` | Agent · no | — | config, logger, errors, health, helpers | Review redaction and helpers |
| 8 | `20-feature-F1` | Agent · yes | — | webhook intake (golden example) | Read every file; this sets the style |
| 9 | `21-feature-F2` | Agent · yes | F1 anchor | mapper, sheet writer (fake Sheets) | Approve mapping vs SS-02/SS-03 |
| 10 | `22-feature-F3` | Agent · yes | F1 anchor | retry policy, tick function, manual retry | Approve values vs SS-05 |
| 11 | `23-feature-F4` | Agent · yes | F1 anchor | run log, export | Open a sample export |
| 12 | `30-integration-shopify` | Agent · yes | — | conformance tests, secret handling | Supply dev-store sample |
| 13 | `31-integration-google-sheets` | Agent · yes | test sheet | real-sheet conformance | Supply test sheet and credential |
| 14 | `35-background-work` | Agent · yes | — | runner, leasing, retention job | Check shutdown and lease behaviour |
| 15 | `38-ui-states-and-a11y` | Agent · yes | SS-G1 | operator UI states (or N/A record) | Look at each screen |
| 16 | `39-privacy-consent-retention` | Agent · yes | SS-03 | inventory, erasure, retention | Send inventory to counsel |
| 17 | `50-unit-test-gap-pass` | Agent · yes | coverage | added unit tests | Skim for cheating |
| 18 | `51-integration-tests` | Agent · yes | — | integration suite | — |
| 19 | `52-e2e-acceptance` | Agent · yes | — | 3 journeys | — |
| 20 | `53-negative-security-privacy-tests` | Agent · **fresh, docs only** | docs, `02` (not the code) | negative suite | Review every test |
| 21 | `54-concurrency-idempotency-resilience` | Agent · yes | — | race/replay tests | Review determinism |
| 22 | `55-test-evidence-register` | Agent · yes | — | `docs/engineering/TEST_EVIDENCE.md` | Check no false PASS |
| 23 | `56-accessibility-and-responsive-checks` | Agent · yes | — | axe + keyboard evidence | — |
| 24 | `57-performance-smoke` | Agent · yes | — | query plans, load smoke | — |
| 25 | `60-self-review-and-human-pass` | Plan then Agent · yes | diff | cleanups | Read the diff |
| 26 | `61-security-review` | Read-only · yes | — | findings | Triage |
| 27 | `62-independent-review` | Read-only · **fresh** | repo | ranked findings | Triage |
| 28 | `63-supply-chain-and-license-audit` | Agent · yes | — | audit | Approve licences |
| 29 | `70-deployment-staging` | Agent · yes | — | staging deployment, smoke | You give staging access |
| 30 | `71-backup-restore-runbook` | Agent · yes | — | runbook, restore drill | You witness the drill |
| 31 | `72-handover-docs` | Agent · yes | — | handover pack | Review facts |
| 32 | `73-release-gate-audit` | Read-only · yes | — | gate report | You decide pass/fail |

Utilities, on demand: `90-bugfix`, `91-change-request` (Plan), `92-resume-context`, `93-dependency-update`. Use Plan Mode for `10`, `11`, `91` and review prompts. Run `53` and `62` in fresh chats.

## 3. Traceability (case → prompt → level)
Same data as `_state/PROGRESS.md`. `SSX-*` IDs are derived from the "State, provider and idempotency checks" and "Security and operational checks" in `docs/engineering/TESTING_STRATEGY.md`.

| Case | Owner prompt | Level | Also |
|---|---|---|---|
| SS-F1-P | `20` | integration | unit `50`, e2e `52` J1 |
| SS-F1-F | `20` | integration | `30`, `53` |
| SS-F2-P | `21` | integration | e2e `52` J1 |
| SS-F2-F | `21` | integration | `31`, `53` |
| SS-F3-P | `22` | integration | unit `50`, e2e `52` J2, `54` |
| SS-F3-F | `22` | integration | `53`, `54` |
| SS-F4-P | `23` | integration | e2e `52` J3 |
| SS-F4-F | `23` | integration | `53` |
| SSX-STATE | `50` | unit | `20`, `22`, `23` |
| SSX-REPLAY | `20` | integration | `54` |
| SSX-TIMEOUT | `54` | integration | `21`, `31` |
| SSX-BACKOFF | `22` | unit | `50`, `54` |
| SSX-HMAC | `20` | integration | `30`, `53` |
| SSX-CRED | `31` | integration | `53`, `61` |
| SSX-OPS | `70` | manual | `71`, `55` |

15 cases: 8 defined by the docs, 7 derived.

## 4. Open decisions (answer before the gated prompts)
`10` must run first. The owner must answer before any gated prompt. `SS-G*` rows are gaps found in the docs; they are not in the docs' register.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| SS-01 | Shopify app, store, scopes, HMAC secret, webhook version | Client owner + provider | `20`, `30`, `70`, M1 |
| SS-02 | Sheet ownership, ID/range, columns, mapping version | Client owner | `21`, `31` |
| SS-03 | Buyer-PII minimisation, retention, excluded fields | Client owner | `21`, `23`, `39` |
| SS-04 | Deduplication key, row key, replay behaviour | Studio lead + Client owner | `14`, `20`, `21`, `22` |
| SS-05 | Retry classification, backoff, max attempts, rate limits, manual retry owner | Studio lead + Client owner | `22`, `35`, `54` |
| SS-06 | Run-log fields, export format, access | Client owner | `23`, `38` |
| SS-08 | Acceptance signatory, representative order/sheet fixtures | Client owner | `52`, `73`, M2/M3 |
| SS-09 | Tax, revisions, warranty/support, IP (commercial) | Studio lead + Client owner | `72`, `73`, `91` |
| SS-07 | Telegram replaced by run log + export | — | Resolved. Telegram is excluded |
| SS-G1 | Operator surface (web UI vs CLI/API), auth mechanism, one process or two | Studio lead + Client owner | `15`, `23`, `38`, `56` |
| SS-G2 | Language (proposed TypeScript strict), HTTP framework, DB client/ORM, migration tool, test runner | Studio lead | `11`, `12` |
| SS-G3 | Stored statuses for retry/failed; whether `received` and `signature_verified` are stored; where allow-listed order fields are held between intake and write | Studio lead | `14`, `20`–`23` |
| SS-G4 | Webhook endpoint as the only internet-facing route, Shopify app type and mandatory privacy webhooks, acknowledgement time | Studio lead + Client owner | `20`, `30`, `70` |
| SS-G5 | Row key stored as a sheet column for the duplicate check; Google credential type and scope | Studio lead + Client owner | `21`, `31` |

## 5. Human-only tasks
Create or approve the Shopify app, dev store and secrets (SS-01) · own and share the Google Sheet and create the credential (SS-02) · decide PII fields and retention (SS-03) · approve dedup and retry values (SS-04, SS-05) · name the acceptance signatory and give fixtures (SS-08) · tax/contract/IP terms (SS-09) · branch protection and reviewer assignment · hosting, DNS, TLS, production credentials, production deployment · restore-drill witness · legal and compliance review · client sign-off · marking any payment received. Agents never do these.

## 6. Operating the agent safely
Use a sandbox or dev container. Do not auto-accept destructive commands. No production credentials and no real buyer data in any session. Keep `.env*`, credential files and keys out of context (`.cursorignore`, created by `12`). Read every file in each diff before committing. Record the tool and model in each PR description. Never point an agent at the live store or live sheet.

## 7. Working rules
One stage per chat for long stages. Commit after each green stage. If the agent drifts, revert and refine the prompt rather than patching with follow-ups. Update `_state/PROGRESS.md` at each stage end. Lost context: run `92-resume-context`.

## 8. Skipped prompts
- `32-payments` — Skipped: the product takes no payments (`PAYMENTS = NO`).
- `33-files-and-storage` — Skipped: no uploads and no PDF/DOCX. CSV/JSON export storage, escaping and access are covered in `23` and `53`.
- `34-llm-features` — Skipped: no model call in any doc (`LLM = NO`).
- `36-realtime-or-live-updates` — Skipped: no push channel. `PRD.md` forbids real-time claims; the operator log is request/response.
- Not skipped, conditional on SS-G1: `15`, `38`, `56`. If SS-G1 selects a non-web surface, those prompts record `N/A` and do the CLI/API equivalent.

## 9. Known doc gaps and standards conflicts
1. `ARCHITECTURE.md` says "there are no public routes" yet Shopify must reach a public HTTPS webhook endpoint. Treated as the one exception (SS-G4).
2. Lifecycle names `received`, `signature_verified`, `persisted`, `written`, `logged_or_retry`, but F3 also needs `failed` and a retry-waiting state, and `written → logged_or_retry` is ambiguous (SS-G3).
3. "Operator configures via a config file/environment" versus F2/F4 describing an operator that configures and retries through a surface; `DEPLOYMENT.md` lists two start commands against "one worker" (SS-G1).
4. Google Sheets append has no native idempotency. The contract's "check-before-append" needs a readable row key in the sheet, but the contract also forbids reads beyond the duplicate check (SS-G5).
5. Contract says row key = provider event/order ID; SS-04 leaves the choice open. Shopify's webhook delivery ID and the order ID differ, so the choice changes replay behaviour.
6. Env names include `SHOPIFY_API_KEY`, `SHOPIFY_API_SECRET`, `SHOPIFY_WEBHOOK_SECRET`, `SHOPIFY_SCOPES`; which secret signs webhooks depends on the app type (SS-01). Keep only what is needed.
7. Forged requests could grow `AuditEntry` ("sanitized security evidence" for invalid HMAC) without bound. The baseline requires abuse limits, so prompts add a cap.
8. No scale, orders-per-day, latency or availability numbers (`PILOT_SPEC.md` §1 says to collect them before M1). Baseline defaults in `02-STANDARDS.md §S12` apply.
9. Baseline asks for one-year security-log retention where DPDP Rule 6 applies; the docs set a client-chosen `EVENT_RETENTION_DAYS`. Prompts keep personal data out of security logs to avoid the conflict and flag it for counsel.
10. Baseline requires Argon2id, CSRF and session rules only if the operator surface uses app-level login, which ADR-003 leaves open (SS-G1).
11. `Event` is shown with `businessId` although the pilot is single-store and multi-tenancy is excluded. Prompts keep the column (docs list it) and forbid multi-store features.
12. The `Event` entity has no column for the agreed order fields, yet the worker needs them between the acknowledged webhook and the later sheet write (the contract forbids storing the raw payload). Prompts hold the allow-listed fields in one column pending SS-G3 approval and minimise them after `written` per SS-03.
13. `docs/engineering/TESTING_STRATEGY.md` calls for an evidence register but defines it only as a table; `55` creates `docs/engineering/TEST_EVIDENCE.md` (new file, named in `55`'s Produces).

## 10. For the client's counsel (not legal advice)
DPDP status of buyers' data and the store's notice covering sheet-based processing · processor terms with Shopify, Google and the host · retention periods and erasure procedure including the client-owned sheet · breach-intimation steps · whether Shopify's mandatory privacy webhooks apply (app type) · Google API terms for the chosen credential type · licences of dependencies for handover · tax and IP terms (SS-09).
