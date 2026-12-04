# 57 — Performance smoke · SheetSync

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `35`, `51`; `38` for web vitals.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §1 (orders per day to be confirmed), `docs/product/PRD.md` ("Non-functional baseline"), `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md` ("Monitoring and cost control"), `01-AGENT-RULES.md`, `02-STANDARDS.md §S5 §S6 §S12`
**Anchor:** the integration test harness
**Gate:** SS-08 / SS-05 (representative volume and Google rate limits). If orders per day is unknown, use the stated default and mark it `ASSUMPTION`.
**Human inputs needed:** client owner's orders per day and peak-hour burst (collected before M1 per `PILOT_SPEC.md`)
**Produces:** a load smoke script under `scripts/perf/`, query plan notes and results appended to the evidence register section for performance. No product code change; index additions go through `14`-style migrations only after human approval.

## Role
Performance-minded engineer checking that SheetSync is fast enough for one store and honest about its limits.

## Context
- One store, one sheet, one worker; no scale beyond that is promised and "availability, response-time and recovery SLAs are not sold at this price" (`PRD.md`).
- `PRD.md` forbids claims of real-time sync, zero data loss or unlimited orders.
- Main paths: webhook intake (must persist then acknowledge quickly; Shopify's current acknowledgement limit is recorded in SPEC-LOCK from `30`), due-retry claim query, `RunLog` filters, export rendering.
- Google Sheets has rate limits (`SHEETS_RATE_LIMIT`, `INTEGRATION_CONTRACT_GOOGLE_SHEETS.md`); backlog drains at the allowed rate, not instantly.
- Baseline defaults when the docs are silent: operator API p95 under 500 ms on pilot data; LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 for a web UI on a throttled mobile profile (`02-STANDARDS.md §S12`).
- Indexes exist for foreign keys, due retries and run-log filters (`14`); verify with `EXPLAIN`.

## Task
(1) Seed synthetic data sized to about one year at the approved daily volume (or a stated default) and run `EXPLAIN (ANALYZE, BUFFERS)` on: due-retry claim, run-log list by store/status/date, export row selection, duplicate lookup by `(shop, providerEventId)` and `(sheetId, rowKey)`. Record plans and confirm indexes are used; list any sequential scan on a large table. (2) N+1 check on the run-log list and export (query count per request logged). (3) Load smoke: a burst of signed synthetic webhooks (size from SS-08 volume, for example a peak-hour burst) against the real worker and fake Sheets server; record persist-and-acknowledge latency p50/p95/p99, backlog drain time at the configured rate limit, and that every event ends `written` with one row. (4) Memory and connection use during the burst. (5) If a web UI exists: Lighthouse or equivalent on a throttled mobile profile for the run-log screen; record LCP, INP, CLS and bundle size. (6) State plainly what was not measured and the limits found.

## Process
1. **Explore (read-only):** read schema, indexes and query code.
2. **Plan:** at most 6 bullets: data size, burst size, tools, thresholds. Ask for volume if unknown.
3. **Tests first:** write assertions for thresholds from `02-STANDARDS.md §S12`; show them failing if the smoke target is set absurdly low on a throwaway run, then restore.
4. **Implement:** scripts only; if an index is missing, propose a migration and stop for approval.
5. **Verify:** run each measurement three times; report spread. Format, lint, typecheck, audit.
6. **Self-review:** results contain no buyer data; scripts never target production.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: short scripts, parameters via env, no hidden defaults.
- Standards: `02-STANDARDS.md §S12` (targets and honesty about limits), `§S6` (indexes, pagination, N+1), `§S5` (timeouts).
- Do not build: caching, sharding, read replicas, a queue broker, autoscaling, real-time claims.
- No new dependencies unless `PLAN.md` names a load or vitals tool.
- Never edit or loosen an existing test.
- Synthetic data only; the fake Sheets server only. Never load-test Shopify, Google or any live URL.
- Record results as measurements, not guarantees.

## Acceptance (done means)
- [ ] `EXPLAIN` evidence for the five hot queries; indexes used or defect listed
- [ ] No N+1 on run log and export
- [ ] Burst test: all events end `written`, one row each, latency and drain time recorded
- [ ] Web vitals recorded if a UI exists, else `N/A (UI)`
- [ ] Unmeasured items and limits stated
- [ ] Format, lint, typecheck and audit pass; diff only scripts and notes
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not tune the test to pass.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands, numbers and spread, (3) case IDs partly covered (`SS-F3-P`, `SSX-REPLAY` under load), (4) new dependencies, (5) assumptions (volume), (6) open questions, (7) human review focus: query plans, any missing index proposal. Propose commit `test(perf): add query plans and burst smoke` and a PR description.

## Stop and ask if
Volume is unknown and the default seems far off. A missing index needs a migration. A result suggests the one-store design cannot meet the burst (a scope or price conversation, not a code change).
