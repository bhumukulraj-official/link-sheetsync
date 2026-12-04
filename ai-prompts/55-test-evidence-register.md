# 55 — Test evidence register · SheetSync

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50`–`54` done (and `56`, `57` for their rows).
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` ("Release gate / evidence register"), `docs/handover/HANDOVER.md` ("Acceptance evidence"), `01-AGENT-RULES.md`, `02-STANDARDS.md §S7 §S9`, `_state/PROGRESS.md`
**Anchor:** none (new file)
**Gate:** SS-08 (named reviewer/signatory for the Reviewer column)
**Human inputs needed:** reviewer name for each result; labelling of provider mode (test or live) is the human's call
**Produces:** `docs/engineering/TEST_EVIDENCE.md` (new file; the human approves adding it to `docs/`) and updated `_state/PROGRESS.md`. No code, no other doc.

## Role
Careful QA engineer recording SheetSync test evidence without overstating it.

## Context
- Required record per case: test ID, fixture ID, environment, result, timestamp, reviewer (`TESTING_STRATEGY.md` intro). Evidence types: test execution, sync evidence (provider event ID, mapping version, sheet row key/reference, sanitized write result), retry/export evidence (attempt history, backoff, final state, export batch/checksum, audit record), handover (accepted limitations, credential/retention owner, client signatory).
- All current results are **NOT RUN** until a recorded run exists (`TESTING_STRATEGY.md`).
- Cases: doc-defined `SS-F1-P/F` … `SS-F4-P/F`; derived `SSX-STATE`, `SSX-REPLAY`, `SSX-TIMEOUT`, `SSX-BACKOFF`, `SSX-HMAC`, `SSX-CRED`, `SSX-OPS`.
- Provider mode must be labelled: Shopify dev store or synthetic sender; Google test sheet or fake server; never live unless the client approved.
- Release gate: no unresolved critical/high security, duplicate-row or data-loss defect (`TESTING_STRATEGY.md`).
- Evidence contains no buyer data, tokens or raw payloads.

## Task
Run the repo's full test commands (unit, integration, e2e, and the guarded live Sheets script only if the human approves). For every case ID, record: the test names that prove it, fixture ID, environment (local, CI, staging), provider mode, result (`PASS`, `FAIL`, `NOT RUN`), timestamp (UTC) and reviewer (blank until a human fills it). Add sections for sync evidence (one synthetic event end to end: provider event ID, mapping version, row key and reference, sanitized write result), retry/export evidence (attempt history, backoff, final state, export batch ID, checksum, audit entry ID) and open defects. Add the commit hash and the commands used. Mark `SSX-OPS` and any case without a recorded run as `NOT RUN`.

## Process
1. **Explore (read-only):** read `TESTING_STRATEGY.md`, test files, CI results, `_state/PROGRESS.md`.
2. **Plan:** at most 6 bullets: runs needed, table layout, evidence to capture. Ask if a case has no test.
3. **Tests first:** not applicable. A case with no test is a finding, not a pass.
4. **Implement:** run the suites; write the register from real output only.
5. **Verify:** each `PASS` row cites a run output; confirm test names in the table exist in the repo (search).
6. **Self-review:** no row claims more than was run; no sensitive value included.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: tables, short cells, facts only.
- Standards: `02-STANDARDS.md §S7` (naming, evidence format, `NOT RUN` rule), `§S9` (no done claim without evidence), `§S3` (no PII in evidence).
- Do not build: code, new tests, summaries that call the product "accepted", "compliant" or "secure".
- Do not edit existing `docs/` files; only create `TEST_EVIDENCE.md`.
- Never mark a case `PASS` from reading code; only from a recorded run.
- Do not include secrets, buyer data, raw payloads or credential paths.
- Reviewer and signatory fields stay blank until a human fills them.

## Acceptance (done means)
- [ ] Every one of the 15 case IDs has a row with fixture, environment, provider mode, result, timestamp, reviewer
- [ ] `PASS` only where a run is cited; otherwise `NOT RUN` or `FAIL`
- [ ] Sync and retry/export evidence sections filled from a real synthetic run
- [ ] Open defects and accepted limitations listed
- [ ] Only `docs/engineering/TEST_EVIDENCE.md` and `_state/PROGRESS.md` changed
- [ ] `_state/PROGRESS.md` case statuses match the register

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not record a pass you did not observe.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case statuses summary, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: every `PASS` row and the provider-mode labels. Propose commit `docs: add test evidence register` and a PR description.

## Stop and ask if
A run fails and the cause is unclear. A case has no automated test. A reviewer name is needed. Adding a new file to `docs/` is not approved.
