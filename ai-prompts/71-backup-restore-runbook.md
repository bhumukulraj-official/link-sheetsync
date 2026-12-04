# 71 — Backup, restore drill and incident runbook · SheetSync

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `70-deployment-staging.md`. Artifacts: staging DB with synthetic data, export storage.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md` ("Backups, retention and recovery ownership", "Minimal incident runbook", "Monitoring"), `docs/handover/HANDOVER.md`, `docs/product/SCOPE.md` (M3), `01-AGENT-RULES.md`, `02-STANDARDS.md §S3 §S5 §S9`, `_state/SPEC-LOCK.md`
**Anchor:** none
**Gate:** SS-03 (retention and backup retention). Proposed baseline applies until approved and is labelled `ASSUMPTION`.
**Human inputs needed (human-only):** the client's backup owner and technical contact; staging backup storage separate from production credentials; a human witness for the restore drill
**Produces:** `scripts/ops/backup` and `scripts/ops/restore` (or equivalent), a restore-drill record in `docs/engineering/TEST_EVIDENCE.md`, and a runbook draft at `_state/RUNBOOK-DRAFT.md` (final runbook text is written in `72`).

## Role
Operations engineer making SheetSync recoverable and its incidents explainable.

## Context
- Proposed baseline: daily encrypted event-store and private-export backups, seven daily copies, stored separately from production credentials; restore one isolated sample before M3 and after material schema changes; recovery point/time is not sold as an SLA (`DEPLOYMENT.md`).
- The client owner or technical contact owns event-store and run-log backups, Shopify/Google credential recovery and buyer-PII retention.
- Incident cases from `DEPLOYMENT.md`: Shopify/Sheets outage or expired credential (pause writes, preserve events, rotate or re-authorise, replay idempotently, verify no duplicate rows); incorrect mapping or row (pause writes, preserve mapping version and evidence, obtain owner correction, reconcile rows before resuming); buyer-PII exposure (revoke sessions/exports/credentials, stop sharing, preserve sanitized evidence, notify owner); bad deploy or migration (stop worker, compare versions, roll back only if schema-compatible, else forward-fix or restore).
- Breach readiness: audit logs can answer what, when, how many, which data; notify affected persons and the Data Protection Board without delay, with the detailed report within 72 hours (`02-STANDARDS.md §S3`). Counsel confirms applicability.
- After restore, no event may be written twice: replay relies on the unique event and row keys.
- Items "not supplied" at handover: support contact, production host, health path, observability destination, recovery test results (`DEPLOYMENT.md`).

## Task
(1) Backup script: logical or physical PostgreSQL backup with encryption and a retention prune that keeps seven daily copies, plus export storage backup, with a checksum and a restore manifest. Configuration through `BACKUP_RETENTION_DAYS`. (2) Restore script into an **isolated** database, never over the live one. (3) Drill on staging: restore a sample, run integrity queries (counts of events, rows, attempts; every `written` event has exactly one `SheetRow`; no duplicate keys), verify one export checksum, and record elapsed time and result. (4) Reconciliation procedure for events present in the database but missing from the sheet and the reverse, using row keys. (5) Incident runbook draft with the four cases above, a breach-intimation checklist with the 72-hour clock, the question list for counsel, a secrets-rotation checklist for Shopify, Google and operator credentials, and operator offboarding. (6) Retention check: deletion job and backup retention numbers match what the client approved.

## Process
1. **Explore (read-only):** read `DEPLOYMENT.md`, schema, worker, retention job, `AGENTS.md`.
2. **Plan:** at most 6 bullets: tooling, storage, drill steps, risks. Ask about the backup owner.
3. **Tests first:** a drill script that fails if integrity queries do not hold; test it against a deliberately corrupted copy.
4. **Implement:** scripts and drafts; no application logic change.
5. **Verify:** run the drill on staging with the human watching; record timings.
6. **Self-review:** no secret in scripts or logs; restore cannot target production by accident (guard on env name).

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: short, idempotent scripts, explicit environment guard.
- Standards: `02-STANDARDS.md §S5` (backups, restore drilled and recorded, rollback), `§S3` (retention, breach readiness, safeguards, no compliance claim), `§S2` (agent runtime limits).
- Do not build: a managed backup service, cross-region replication, PITR guarantees, an SLA statement, automatic failover, Telegram or other alerting.
- No new dependencies beyond `PLAN.md`.
- Never edit, skip or loosen a test.
- Never restore over a live database. Never run against production. Never use real buyer data; use the staging synthetic data.
- Human-only: setting backup credentials, choosing the storage account, approving retention, witnessing the drill.

## Acceptance (done means)
- [ ] `SSX-OPS` restore drill recorded: date, copy used, elapsed time, integrity results, reviewer
- [ ] Backup retention keeps seven daily copies and prunes the rest; restore is isolated
- [ ] Integrity queries confirm one `SheetRow` per `written` event and no duplicate keys
- [ ] Runbook draft covers four incidents, breach steps, rotation and offboarding
- [ ] Scripts guarded against production
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. A failed restore is a finding, not a pass.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands, timings and results, (3) case IDs covered, (4) new dependencies, (5) assumptions (retention numbers), (6) open questions for the client's counsel, (7) human review focus: environment guards, encryption handling, drill evidence. Propose commit `feat(ops): add backup, restore and incident runbook draft` and a PR description.

## Stop and ask if
The backup owner is unnamed. The restore would touch a non-disposable database. SS-03 retention numbers conflict with the baseline. Production credentials are requested.
