# 22 — Feature F3: event deduplication and bounded retry · SheetSync

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20` and `21` merged. Artifacts: `persisted` events, Sheets writer that classifies failures, `claimEventForProcessing`.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 F3 and "State and action rules", `docs/architecture/ADR.md` ADR-004, both `INTEGRATION_CONTRACT_*.md`, `docs/engineering/TESTING_STRATEGY.md` ("State, provider and idempotency checks"), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S5 §S6 §S7`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** `src/intake/*` (F1) for structure and test style
**Gate:** SS-05 (classification, backoff, max attempts, rate limits, manual retry owner), SS-04 (replay behaviour), SS-G3 (statuses for retry and failed). Stop if unapproved.
**Human inputs needed:** approved numbers for `RETRY_MAX_ATTEMPTS`, `RETRY_BACKOFF_SECONDS`, `SHEETS_RATE_LIMIT`
**Produces:** `src/retry/*` (classification, backoff, scheduling), `processDueEvents(now)` tick function, manual-retry service, tests. No protected files.

## Role
Senior Node.js engineer implementing deterministic, idempotent retry on a PostgreSQL-backed schedule.

## Context
- Retry only transient errors; permanent errors stop for operator review; bounded exponential backoff with a max attempt count (ADR-004, `PILOT_SPEC.md` F3).
- Every retry uses the same event ID and row key. Exhausted retries leave a visible failed run and no duplicate row. Operator manual retry also reuses them; only the Operator may trigger it; anonymous and cross-store are denied.
- A Sheets timeout can follow a successful append. The next attempt checks the row key before appending (`F2`, Sheets contract "Idempotency").
- Transient classes (proposed, needs SS-05 approval): network error, timeout, 429, 5xx. Permanent: 401/403 permission, 404 sheet/range, header or schema mismatch, validation.
- Repeated permanent failure or permission loss should pause writes (`DEPLOYMENT.md` "Monitoring and cost control").
- Time and jitter are injected; no real sleeps in tests (`02-STANDARDS.md §S7`).
- Cases: `SS-F3-P`, `SS-F3-F`, `SSX-BACKOFF`, `SSX-STATE`, `SSX-TIMEOUT` (with `54`).

## Task
Implement: `classifyError(error) → {class: transient|permanent, code}` over the Google error shapes used by the F2 writer; `nextAttemptAt(attempt, now, jitter, policy)` with exponential backoff, jitter and a cap; a state-transition function for `persisted → written | retry_scheduled | failed` and `failed → retry_scheduled` on manual retry (names per SS-G3), rejecting any other transition; `processDueEvents(now)` which claims due events (`persisted` or `retry_scheduled` with `nextAttemptAt ≤ now`) one at a time using the claim helper, calls the F2 writer, records one `DeliveryAttempt` and updates the `RunLog` row (attempt count, status, sheet row reference, finished time, sanitized error); a rate-limit gate honouring `SHEETS_RATE_LIMIT`; and `retryEvent(actor, eventId, expectedVersion)` that authorises through `15`, rejects states other than `failed`, uses a version guard (409 on stale), writes an `AuditEntry`, and re-queues the same event. The tick function is called directly in tests; the long-running loop belongs to `35`.

## Process
1. **Explore (read-only):** read attached docs, the F1 anchor, F2 writer and `16` helpers.
2. **Plan:** at most 6 bullets: classification table, backoff formula, transitions, manual retry guard, tests. Ask on open gates; stop.
3. **Tests first:** unit: `SSX-BACKOFF` (growth, cap, jitter bounds with fixed jitter, max attempts), classification table, every legal and illegal transition (`SSX-STATE`). Integration with the fake Sheets server and fixed clock: `SS-F3-P: a transient 503 retries with backoff and writes one row`; `SS-F3-P: a replay returns the existing event`; `SS-F3-F: a 403 stops for operator review and is not retried`; `SS-F3-F: exhausted retries leave a failed run and no duplicate row`; `SS-F3-F: manual retry reuses the event and row key`; `SS-F3-F: anonymous and cross-store retry are denied`; `SS-F3-F: stale version on manual retry returns 409`. Show failing first.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure functions for classification, backoff and transitions; injected clock, jitter and IDs; thin DB code.
- Standards: `02-STANDARDS.md §S5` (timeouts, bounded retry with jitter, never false success), `§S6` (version guard, claim, DB uniqueness is the dedup authority), `§S1` (retry action authorised server-side; audited; sanitized errors), `§S7` (deterministic tests).
- Do not build: a message broker or external queue (ADR-004 chooses a PostgreSQL-backed loop), unbounded retries, automatic retry of permanent errors, a notification on failure (no Telegram; visibility is the run log), a bulk retry-all action unless SS-05 asks for it.
- No new dependencies.
- Never edit, skip or loosen an existing test.
- Sanitized errors hold class and code only. No tokens, no payloads.
- Never reach a real Google endpoint here.

## Acceptance (done means)
- [ ] `SS-F3-P` transient failure retried with bounded backoff yields one row; replay returns the existing event
- [ ] `SS-F3-F` permanent failure stops; exhausted retries visible as failed; manual retry reuses keys and creates no duplicate; anonymous and cross-store denied
- [ ] `SSX-BACKOFF` and `SSX-STATE` unit tests cover every case
- [ ] Attempt history is complete and ordered
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No secrets or buyer data in logs or fixtures
- [ ] Diff contains only F3; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not weaken a test, loop, or add a sleep.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions (numbers if SS-05 gave none: record as `ASSUMPTION`), (6) open questions, (7) human review focus: classification table, transition function, version guard, tests. Propose commit `feat(retry): retry transient sheet failures with bounded backoff` and a PR description.

## Stop and ask if
SS-05, SS-04 or SS-G3 is unapproved. A failure cannot be classified from documented Google responses. Manual retry would need to reset attempts or alter the row key. The docs ask for a notification channel.
