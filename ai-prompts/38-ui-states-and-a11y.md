# 38 — Operator UI states and accessibility · SheetSync

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `23-feature-F4.md` merged. Artifacts: run-log and export services and endpoints; SS-G1 approved.
**Attach / @-reference:** `docs/product/PRD.md` ("Non-functional baseline"), `docs/product/PILOT_SPEC.md` F3/F4 (empty, error, permission states), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S4 §S12`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** `src/intake/*` (F1) for code style; follow any existing view code once one screen exists
**Gate:** SS-G1 (operator surface), SS-06 (fields shown and export access). If SS-G1 chooses a non-web surface, record `N/A — non-web operator surface` in `_state/PROGRESS.md` and do the CLI/API usability task below instead.
**Human inputs needed:** approved SS-G1; the field list from SS-06
**Produces:** the operator screens (run log, run detail, export, login if any), shared view components, tests. No protected files.

## Role
Senior front-end engineer building a minimal, accessible operator surface for SheetSync.

## Context
- The only human user is the Operator. No buyer-facing, anonymous or public screens exist (`PILOT_SPEC.md` roles).
- Required screens from the docs: run/error history with date and status filters; manual retry for eligible failed runs; export of the run log (CSV/JSON); connection instructions in the empty state.
- Required states: empty run log (shows approved connection instructions), loading, error, permission denied, export failure with retry, true empty export (`PILOT_SPEC.md` F1, F3, F4).
- "Keyboard accessible where a UI is supplied" (`PRD.md`). The operator may be on a phone or low-end Android on a slow network (`02-STANDARDS.md §S4`).
- Never display buyer PII, tokens or credential values. Sanitized errors only.
- Status labels follow the stored status vocabulary from SS-G3.
- Display timezone: `Asia/Kolkata` unless SS-02 says otherwise.

## Task
Build the screens with semantic HTML and landmarks; labelled filter controls; a run table with status text (never colour alone), attempt count, row reference, timestamps and sanitized error; a retry button that is disabled with a text reason when not eligible, and confirms result in a live region; an export form (format, date range, status) with progress and failure messages announced; empty, loading, error and denied states for each screen; a login form only if SS-G1 chose app-level login (paste allowed, labelled fields, visible errors). Mobile-first layout that reflows at 320 px and 200% zoom, targets at least 24×24 CSS px, visible focus, `prefers-reduced-motion` respected. Strictly progressive: no client-side framework unless `PLAN.md` names it.

## Process
1. **Explore (read-only):** read attached docs and the F4 endpoints. Look for the closest existing view code.
2. **Plan:** at most 6 bullets: screens, states, components, tests. Ask on SS-G1; stop if open.
3. **Tests first:** component or route tests per state; axe-core test per screen with zero serious or critical violations; keyboard-only flow tests for filter → retry → export; denial test showing no data for anonymous. Show failing first.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit; run axe and a manual keyboard pass; run a 320 px check. Record results.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain HTML and minimal CSS, domain wording in labels, no UI library unless planned.
- Standards: `02-STANDARDS.md §S4` (full list for this surface), `§S1` (CSP and security headers on the operator origin, CSRF on retry/export forms, no inline scripts if CSP forbids them, output encoding), `§S12` (LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1 on a throttled mobile profile).
- Do not build: a dashboard with charts, buyer-facing pages, multi-user admin, mapping or sheet configuration forms (configuration is operator-owned file/env per ADR-001), real-time push or auto-refresh claims, notification settings.
- No new dependencies beyond `PLAN.md` (an axe test package is expected to be named there).
- Never edit, skip or loosen an existing test.
- Do not render raw payloads or unescaped sheet values; escape output for HTML.
- Non-web alternative if SS-G1 says so: clear command or API output, exit codes, text-only statuses, `--help`, and tests for each, recorded as `N/A (UI)` for axe.

## Acceptance (done means)
- [ ] Each screen has empty, loading, error and denied states (supports `SS-F4-F`, `SS-F3-F`)
- [ ] axe run: no serious or critical violations on each key screen; evidence recorded
- [ ] Keyboard-only pass of filter, retry and export; reflow at 320 px and 200% zoom
- [ ] Status never shown by colour alone; errors in text; actions announced
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] No PII, tokens or raw payloads in markup or console
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not suppress an axe rule or weaken a test.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results incl. axe summaries, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: output encoding, CSRF, headers, keyboard flow. Propose commit `feat(operator): add run log and export screens` and a PR description.

## Stop and ask if
SS-G1 is unapproved. A requested screen implies a dashboard or buyer data. A UI library is needed. A field that is PII appears in the approved list.
