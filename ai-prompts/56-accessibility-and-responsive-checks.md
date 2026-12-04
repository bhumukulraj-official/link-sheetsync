# 56 — Accessibility and responsive checks · SheetSync

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `38-ui-states-and-a11y.md`, `52`.
**Attach / @-reference:** `docs/product/PRD.md` ("Non-functional baseline"), `docs/product/PILOT_SPEC.md` F3/F4 states, `01-AGENT-RULES.md`, `02-STANDARDS.md §S4 §S12`, `_state/SPEC-LOCK.md` (SS-G1), `_state/PROGRESS.md`
**Anchor:** the axe tests written in `38`
**Gate:** SS-G1. If the operator surface is not web, record `N/A (UI)` in `_state/PROGRESS.md` and run the CLI/API readability check described below instead.
**Human inputs needed:** a human performs the final screen-reader spot check and signs the evidence
**Produces:** accessibility evidence in `docs/engineering/TEST_EVIDENCE.md` (the section the human approved in `55`) and any added test files. Production fixes belong to `90-bugfix.md`, not here.

## Role
Accessibility tester checking the SheetSync operator screens against WCAG 2.2 AA.

## Context
- Screens, per `38`: run log with filters, run detail, retry action, export form and result, login (only if SS-G1 chose app-level login), plus empty, loading, error and denied states.
- Operator device may be a low-end Android on a slow network; layout must work at 320 px and 200% zoom (`02-STANDARDS.md §S4`).
- "Operator surface must expose empty/loading/error states and be keyboard accessible where a UI is supplied" (`PRD.md`).
- Performance targets if a web UI exists: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on a throttled mobile profile (`02-STANDARDS.md §S12`). The measurements themselves are taken in `57`.
- Statuses must not rely on colour alone; errors must be text with a suggestion; announcements for retry-queued and export ready/failed use live regions.
- The only authenticated user is the Operator; there are no public screens.

## Task
For every screen and state: (1) run axe-core against the rendered page and record violation counts by impact; (2) perform a keyboard-only pass: tab order, visible focus, no traps, no focus hidden behind sticky bars, filter → retry → export achievable; (3) check at 320 px width and 200% zoom for two-dimensional scrolling; (4) check contrast for text and UI components (4.5:1, 3:1); (5) check target sizes (24×24 CSS px); (6) check `prefers-reduced-motion`; (7) for the login screen, confirm paste and password-manager use; (8) record results with the exact commands, date and tool versions. Add automated tests for anything that can be asserted (focus order, labels, live regions). List defects with the screen and criterion. If non-web: verify each command or endpoint output is readable text, uses exit codes, has `--help` or equivalent, and carries no colour-only meaning.

## Process
1. **Explore (read-only):** list screens and states from `38`.
2. **Plan:** at most 6 bullets: screens, tools, evidence format.
3. **Tests first:** add the automated checks that fail on a known bad state (for example remove a label temporarily on a throwaway branch).
4. **Implement:** tests and evidence only.
5. **Verify:** run format, lint, typecheck, tests, audit; run axe and the manual pass; record.
6. **Self-review:** every defect has a repro step; no "passed" claim without a recorded check.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: tests small, selectors by role and label.
- Standards: `02-STANDARDS.md §S4` (full list), `§S12` (vitals targets referenced), `§S7` (evidence recorded).
- Anti-cheating: no suppression of axe rules, no `skip`/`only`/`xfail`, no deleted tests, no hard-coded passes.
- Do not build: new screens, a redesign, a dashboard, UI fixes (report them), localisation.
- No new dependencies beyond `PLAN.md`.
- Never edit or loosen an existing test.
- Synthetic data only. Never open a real operator session on production.
- Claim "meets WCAG" nowhere; report which checks passed and which were manual.

## Acceptance (done means)
- [ ] axe results recorded per screen with no unaddressed serious or critical violation (or each listed as a defect)
- [ ] Keyboard-only pass recorded for filter, retry and export
- [ ] 320 px and 200% zoom reflow recorded
- [ ] Contrast, target size and reduced-motion checks recorded
- [ ] Defects listed with screen and criterion
- [ ] Format, lint, typecheck and audit pass; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not suppress findings.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands, tool versions and results, (3) case IDs covered (supports `SS-F4-F` states), (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: defects list, manual pass notes. Propose commit `test(a11y): record axe and keyboard checks` and a PR description.

## Stop and ask if
SS-G1 is unapproved. A defect needs a design decision. A screen reader check requires hardware you do not have (hand it to the human).
