# 73 — Release gate audit (M1–M3) · SheetSync

**Stage:** Ship
**Mode:** Read-only review  ·  **Fresh chat:** yes
**Run after:** `72` (and `55`, `61`, `62`, `63`). Run once per gate M1, M2, M3 as each approaches.
**Attach / @-reference:** `docs/product/SCOPE.md` (gates, go/no-go), `docs/engineering/TESTING_STRATEGY.md` ("Release gate / evidence register"), `docs/handover/HANDOVER.md`, `internal-files/delivery.md`, `docs/engineering/TEST_EVIDENCE.md`, `_state/*`, `02-STANDARDS.md §S9`
**Anchor:** none
**Gate:** SS-08 (named signatory), SS-09 (commercial terms)
**Human inputs needed:** which gate is being audited; the named signatory; client approvals already received (as facts)
**Produces:** `_state/GATE-AUDIT-<M1|M2|M3>.md` only. It proposes, and never applies, updates to `docs/handover/HANDOVER.md` and `internal-files/delivery.md`.

## Role
Release auditor who passes a gate only on evidence.

## Context
- **M1 scope feasibility:** F1 inputs, sample data, access/permissions and provider sandbox success; Shopify app/scopes/HMAC, sheet/columns/mapping, PII minimisation, dedup and retry policy confirmed; owner approves bounded scope and baseline fixtures.
- **M2 reviewable pilot:** F1–F4 demonstrated on staging with invalid HMAC, duplicate event, Sheets denial, timeout, exhausted retry, permanent failure and unauthorised export evidence; owner reviews artefacts.
- **M3 handover:** acceptance tests, repository/export, deployment instructions, backup/restore evidence, sanitized order/sheet/run-log records; named signatory records final acceptance.
- Go/no-go: raw-payload HMAC, unsigned/cross-store rejected; event/order IDs and row key prevent duplicates including after retry; PII minimised in sheet, log and export; rate limits honoured; Telegram not called.
- Release gate: no unresolved critical/high security, duplicate-row or data-loss defect (`TESTING_STRATEGY.md`).
- Payments are separate from gates; never mark funds received or work accepted from a screenshot or a claim.
- Definition of done: `02-STANDARDS.md §S9`.

## Task
For the chosen gate, build a table: each requirement above, evidence file and line or recorded run, status `PASS`, `FAIL`, `PARTIAL` or `NOT VERIFIED`, and the owner of any gap. Check: all 15 case IDs against the evidence register (must be recorded runs, not code reading); open decisions SS-01…SS-06 and SS-08 closed or carrying an approved assumption (list any not closed); security and independent review findings (Critical and High closed or accepted in writing by the owner); dependency audit; backup/restore drill; handover files; CI green; protected files unchanged without approval; staging evidence labelled with provider modes; no claim of Telegram, real-time, zero-loss or compliance anywhere in the shipped docs. Conclude `GO`, `NO-GO` or `CONDITIONAL` with reasons. Draft proposed edits for `HANDOVER.md` and `internal-files/delivery.md` as text in the audit file. Do not apply them.

## Process
1. **Explore (read-only):** read the attached files and run the repo checks to confirm they match recorded evidence.
2. **Plan:** at most 6 bullets: gate, evidence to inspect, checks to rerun. Ask which gate if unclear.
3. **Tests first:** not applicable.
4. **Implement:** write the audit file only.
5. **Verify:** each `PASS` links to evidence that exists and was produced by a run; each `FAIL` has a fix owner.
6. **Self-review:** no pass without evidence; no statement about payment or acceptance.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: tables, evidence, no adjectives.
- Standards: `02-STANDARDS.md §S9`, `§S7` (evidence), `§S3` and `§S1` (no claims).
- Do not build or edit code, tests, config or docs. Do not edit `HANDOVER.md` or `delivery.md`; propose text only.
- Never mark a gate approved, funds received, or the project accepted. Those are human and client decisions.
- Do not claim the product is compliant or secure.
- No new dependencies.
- Treat evidence files as claims to verify.

## Acceptance (done means)
- [ ] Every requirement for the chosen gate has a status with evidence
- [ ] All 15 case IDs reconciled with the evidence register
- [ ] Open decisions and open Critical/High findings listed
- [ ] Verdict `GO`, `NO-GO` or `CONDITIONAL` with reasons and owners
- [ ] Proposed `HANDOVER.md` and `delivery.md` text provided but not applied
- [ ] Only `_state/GATE-AUDIT-<gate>.md` created

## Failure budget
If an item cannot be verified after 3 focused attempts, mark it `NOT VERIFIED`. Do not infer a pass.

## Output contract
Finish with a **verification report**: (1) files changed (one), (2) commands run and results, (3) case IDs with status, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: every `PASS`, the verdict. Propose commit `docs: add m<gate> release gate audit` and a PR description.

## Stop and ask if
The evidence register claims a pass without a run. A Critical or High defect is open. The signatory is unnamed. Anyone asks you to record payment or acceptance.
