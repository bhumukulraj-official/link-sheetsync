# 35 — Background work: worker loop, leasing, retention job · SheetSync

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23` merged. Artifacts: `processDueEvents(now)` (F3), claim helper (`16`), config loader.
**Attach / @-reference:** `docs/architecture/ADR.md` ADR-001, ADR-004, `ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md` ("Monitoring and cost control"), `docs/product/PILOT_SPEC.md` F3, `01-AGENT-RULES.md`, `02-STANDARDS.md §S3 §S5 §S6`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** `src/retry/*` (F3) for structure and tests
**Gate:** SS-05 (loop interval, pause rule), SS-03 (`EVENT_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS` meaning), SS-G1 (one process or two). Stop if unapproved.
**Human inputs needed:** approved retention days and the pause-on-permanent-failure rule
**Produces:** `src/worker/*` (runner, graceful shutdown, pause switch), `src/retention/*` (scheduled deletion/anonymisation job), `npm run start:worker` entry, tests. Package script change is a protected file: allowed here.

## Role
Senior Node.js engineer making the worker run reliably as a single stateless process.

## Context
- One worker, one production environment, PostgreSQL-backed retry loop, no external queue (ADR-001, ADR-004, `PILOT_SPEC.md` §1).
- The loop repeatedly calls `processDueEvents(now)` (F3). Persisted events must not stay unwritten silently; "old/unwritten events" is a monitored signal (`DEPLOYMENT.md`).
- Pause writes on repeated permanent failure or permission loss (`DEPLOYMENT.md` "Monitoring and cost control"); resume is an operator action.
- Shutdown must be graceful: finish or release the in-flight event so it is not lost or double-written (`02-STANDARDS.md §S5`).
- Retention: `EVENT_RETENTION_DAYS` for events/rows/runs/exports and `BACKUP_RETENTION_DAYS` for backups; deletion needs written client agreement (`DEPLOYMENT.md`). Security logs keep no personal data (`02-STANDARDS.md §S3`).
- Alerting uses one client-approved channel with no payloads or secrets; the channel is not chosen in the docs, and Telegram is excluded.
- Cases: `SSX-STATE`, `SSX-TIMEOUT`, `SS-F3-P`.

## Task
Build: a runner with an injectable clock and a configurable interval that claims and processes due events one at a time, with a lease (a claim timestamp that expires) so a crashed process's event becomes due again and a second process cannot double-process; a sweeper that surfaces events stuck in `persisted` longer than a configured age (log and run-log visibility only); a pause switch set automatically after N consecutive permanent failures or a permission-loss error (N from SS-05) and cleared only by an operator action; SIGTERM/SIGINT handling that stops claiming, waits a bounded time, releases the lease and exits; liveness and readiness reflecting runner state; and a retention job that deletes or anonymises records older than `EVENT_RETENTION_DAYS` in bounded batches, writes an `AuditEntry` with counts only, and is idempotent. Keep the loop thin: logic lives in functions already tested.

## Process
1. **Explore (read-only):** read attached docs and F3 code. Find the entry-point pattern.
2. **Plan:** at most 6 bullets: runner design, lease, pause rule, shutdown, retention batches, tests. Ask on open gates.
3. **Tests first:** with a fixed clock and a real DB: `SS-F3-P: a due retry is picked up by the runner`; an expired lease is retaken; two runners never process one event twice; pause engages after N permanent failures and stops claiming; shutdown releases the in-flight event; the stuck-event sweeper reports; retention deletes only expired rows, in batches, is repeatable, and logs counts without PII. Show failing first.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit; start the worker locally against the disposable DB and stop it with SIGTERM; report the log lines.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, injected clock, no scheduler framework unless `PLAN.md` names it.
- Standards: `02-STANDARDS.md §S5` (stateless process, graceful shutdown, structured logs), `§S6` (claims and version guards, transactions), `§S3` (retention schedule, no PII in logs, deletion records counts only).
- Do not build: an external queue or broker, multiple worker processes by design, auto-resume after permanent failure, notification delivery (Telegram or others), a cron service outside the process, backfill.
- No new dependencies beyond `PLAN.md`.
- Never edit, skip or loosen an existing test.
- Retention job tests run only on synthetic data in the disposable DB. Never run it against staging or production here.
- Do not delete audit entries or security evidence unless SS-03 approves a period; default is keep.

## Acceptance (done means)
- [ ] Due events are processed without manual calls; no event processed twice by two runners
- [ ] Lease expiry recovers a crashed claim; shutdown releases cleanly
- [ ] Pause switch engages and requires an operator action to clear (`SS-F3-F`)
- [ ] Retention job deletes only expired data, in batches, repeatable, with a count-only audit
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No secrets or buyer data in logs
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not weaken a test, add sleeps, or widen scope.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results incl. the SIGTERM run, (3) case IDs covered, (4) new dependencies, (5) assumptions (intervals, lease length, retention default), (6) open questions, (7) human review focus: lease logic, pause rule, retention deletes. Propose commit `feat(worker): add runner, lease, pause switch and retention job` and a PR description.

## Stop and ask if
SS-03 retention numbers are unapproved. A deletion would remove audit or security evidence. The pause rule is undefined. Anyone asks for alerts through a channel not approved.
