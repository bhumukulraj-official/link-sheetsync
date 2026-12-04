# 70 — Staging deployment · SheetSync

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `55`, `60`–`63` done; M2 candidate. Artifacts: green CI, release candidate tag `0.x`.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md`, both `INTEGRATION_CONTRACT_*.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/product/SCOPE.md` (M2), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S5 §S9`, `_state/SPEC-LOCK.md`, `AGENTS.md` (real commands)
**Anchor:** none
**Gate:** SS-01, SS-02, SS-03, SS-04, SS-05, SS-06 approved (`DEPLOYMENT.md`: close SS-01 to SS-06 before activation), SS-G1, SS-G4
**Human inputs needed (human-only):** a staging host/VM with HTTPS and raw-body webhook support; a staging PostgreSQL; a Shopify **development** store and webhook configuration; a **test** Google Sheet and restricted credential; private export storage; secrets entered into the host's secret store by the human; DNS/TLS. No production access.
**Produces:** a staging smoke script under `scripts/`, a staging deployment record and smoke results in `docs/engineering/TEST_EVIDENCE.md`. Deployment steps as built are documented later in `72`. `docs/operations/` is not edited. May create `Dockerfile`/compose or service files only if `PLAN.md` approves (protected files, listed in the report).

## Role
Release engineer deploying SheetSync to staging and proving it works with synthetic orders.

## Context
- Runtime: one Node.js worker (`npm run start:worker`) and the operator surface (`npm run start:operator`) behind HTTPS (`DEPLOYMENT.md` "Proposed commands"); commands must match `package.json`.
- Sequence: install with `npm ci`, test, build; provision event store and private export storage; back up before migration; apply `npm run db:migrate`; start worker and operator; configure the Shopify test webhook with raw-body HMAC; run F1–F4 smoke and failure cases (invalid HMAC, duplicate event, Sheets denial/schema/rate limit, failed export).
- Verify one synthetic order: signed webhook → persisted event → mapped row → run log/export; replay → no duplicate; transient Sheets failure → retry with same keys → one row, correct attempts.
- Environment separation: separate synthetic dev, staging, production stores, spreadsheets, databases and export prefixes (`DEPLOYMENT.md`). Never commit credentials.
- Schema rollback may need a forward fix or restore; keep the previous release for rollback.
- Production deployment needs client approval; this stage never touches production.
- Cases: `SSX-OPS`, `SS-F1-P/F`, `SS-F2-P/F`, `SS-F3-P/F`, `SS-F4-P/F` (staging smoke), `SSX-CRED`.

## Task
Deploy the release candidate to staging with the human's host and secrets; run the migration step as a separate ordered step with a recorded backup and a written rollback; start the services; check liveness and readiness; configure the Shopify dev-store webhook to the staging URL; run the smoke list above and the failure cases; verify the Google credential is restricted to the test sheet; verify the monitoring signals listed in `DEPLOYMENT.md` fire in staging (HMAC failures, old unwritten events, Sheets permission errors, retry exhaustion, export failure, DB health, backup age); verify logs carry no buyer data; record release version, migration version, mapping and retry versions, smoke results and the rollback step. Label every result "staging, Shopify dev store, Google test sheet".

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, `AGENTS.md`, migrations, config schema.
2. **Plan:** at most 6 bullets: steps, rollback, what the human must provide. Wait until human inputs exist.
3. **Tests first:** add a scripted smoke test (read-only calls plus signed synthetic webhook) that fails against an unconfigured host.
4. **Implement:** deployment steps with the human's access; no changes to application logic.
5. **Verify:** run the smoke script and failure cases; record outputs with identifiers only.
6. **Self-review:** list changes to protected files; confirm no secret was printed or stored.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scripts short, idempotent, no hidden defaults.
- Standards: `02-STANDARDS.md §S5` (config from env, migration as separate step, rollback written), `§S1` (HTTPS, secrets, headers, credential scope), `§S9`.
- Do not build: production deployment, auto-scaling, extra services, a notification channel, Telegram, monitoring stacks beyond what the client approves.
- No new dependencies.
- Never edit, skip or loosen a test.
- Human-only: production credentials, DNS, KYC/provider approvals, client sign-off, production deploy.
- Never use real buyer data or the live store or live sheet.
- No `curl | sh`, force-push or dropping a non-disposable database.

## Acceptance (done means)
- [ ] Staging worker and operator surface running over HTTPS; liveness and readiness pass
- [ ] `SSX-OPS` smoke recorded: signed order → row → run log/export; replay → one row; retry → one row; failure cases behave per docs
- [ ] Failure cases for invalid HMAC, duplicate event, Sheets denial/schema/rate limit, failed export recorded
- [ ] Monitoring signals verified; logs contain no buyer data
- [ ] Release, migration, mapping and retry versions and rollback step recorded
- [ ] Results labelled staging/test mode and added to the evidence register
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not edit production, widen credentials or skip a failure case.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: secrets handling, credential scope, rollback plan, protected files. Propose commit `ci: add staging smoke script` (or `docs`) and a PR description.

## Stop and ask if
Any decision SS-01…SS-06 is unapproved. Staging uses a client production sheet or store. A real secret appears in output. A migration is not backward-compatible. Someone asks to deploy to production.
