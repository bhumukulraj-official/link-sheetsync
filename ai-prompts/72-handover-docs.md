# 72 — Handover documentation · SheetSync

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `70`, `71`, `63`, `55`. Artifacts: final code, `_state/RUNBOOK-DRAFT.md`, `_state/DEPENDENCY-AUDIT.md`, evidence register.
**Attach / @-reference:** `docs/handover/HANDOVER.md` (checklist only), `docs/operations/DEPLOYMENT.md`, `docs/architecture/ARCHITECTURE.md`, `docs/product/SCOPE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S3 §S13`, `_state/*`, the final code
**Anchor:** the repo `README.md` style
**Gate:** SS-09 (IP, licence, support, warranty terms are the client's and studio's; do not invent them), SS-08 (signatory name)
**Human inputs needed:** support contact, production host and URL if any, final signatory, counsel-reviewed wording for privacy statements
**Produces:** a `handover/` folder at repo root: `ARCHITECTURE-AS-BUILT.md`, `RUNBOOK.md`, `ENVIRONMENT.md`, `DATA-INVENTORY.md`, `DEPENDENCIES.md`, `LIMITATIONS.md`; updates to `README.md` and `CHANGELOG.md` (Keep a Changelog 1.1.0). Does not edit `docs/` planning files.

## Role
Technical writer-engineer documenting SheetSync exactly as built.

## Context
- Document what exists, not what was intended. Where code and the planning docs differ, describe the code and list the difference under limitations (`02-STANDARDS.md §S13`).
- `docs/handover/HANDOVER.md` is a checklist with each deliverable "not supplied"; this stage supplies facts for it. Updating that file is proposed to the human in `73`, not done here.
- Handover pack (`02-STANDARDS.md §S13`): runbook, environment and secret list with rotation steps, data inventory and processors, dependency and licence list, known limitations, open items.
- Processors to list: Shopify, Google (Sheets), the hosting provider, the database and backup host, any client-approved alert channel.
- Env variables come from the final `.env.example` and config schema (proposed names in `DEPLOYMENT.md` may differ).
- Truthful wording: "SheetSync one-store/one-sheet integration pilot"; do not say "Telegram-enabled", "delivered", "compliant" or "real-time" (`HANDOVER.md` "Acceptance evidence").
- Source and access transfer: invite the client to its own host, store and sheet; rotate temporary secrets; remove developer access only after the client verifies webhook, sheet write, retry/dedup, export and restore.

## Task
Write from the final code and recorded evidence: (1) architecture as built: modules, data model, state machine with the stored statuses, processes, ports, and approved deviations as short ADRs; (2) runbook from `RUNBOOK-DRAFT.md`: start, stop, deploy, migrate, roll back, pause/resume writes, replay an event, manual retry, reconcile, export, restore, health checks, monitoring signals; (3) environment: every variable, meaning, example fake value, where it is stored, who owns it, rotation steps for Shopify, Google and operator secrets; (4) data inventory: each field stored, purpose, location, retention, who sees it, processors, how one order is erased; (5) dependency and licence list from `DEPENDENCY-AUDIT.md`; (6) limitations: SLAs not sold, no real-time or zero-loss claim, one store/one sheet, Telegram and dashboard excluded, anything the evidence register marks `NOT RUN` or failed, and open decisions; (7) README with real commands only; (8) `CHANGELOG.md` with `0.x` entries; (9) a handover checklist table mapping each `HANDOVER.md` row to evidence files or "not provided".

## Process
1. **Explore (read-only):** read code, scripts, `AGENTS.md`, `.env.example`, evidence register, audit and runbook draft.
2. **Plan:** at most 6 bullets: files, sources for each section, facts that need a human.
3. **Tests first:** not applicable. Run each documented command to confirm it works.
4. **Implement:** write the files.
5. **Verify:** every command, path and variable in the docs exists; every limitation maps to evidence or a doc.
6. **Self-review:** remove marketing language and any claim without evidence.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain facts, short sections, no filler.
- Standards: `02-STANDARDS.md §S13` (as-built docs, ADRs for deviations), `§S3` (inventory, no compliance claim), `§S2` (no secrets in docs).
- Do not build: code, new features, new tests, press or case-study copy.
- Do not edit `docs/` planning files or `internal-files/`.
- No new dependencies.
- Never edit, skip or loosen a test.
- Do not include secrets, buyer data, real credentials or private URLs.
- Do not state that payment was received, work accepted or any gate passed.

## Acceptance (done means)
- [ ] Every documented command runs as written
- [ ] Environment list matches `.env.example` and the config schema exactly
- [ ] Data inventory matches the schema and allow-list
- [ ] Limitations include every `NOT RUN` or failed case
- [ ] Handover checklist mapping provided with evidence links or "not provided"
- [ ] `CHANGELOG.md` present in Keep a Changelog format
- [ ] Only the files in *Produces* changed
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not document a behaviour you could not observe.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands run and results, (3) case IDs referenced with status, (4) new dependencies (none), (5) assumptions, (6) open questions for the human, (7) human review focus: environment list, data inventory, limitations. Propose commit `docs: add as-built handover pack` and a PR description.

## Stop and ask if
A doc claim cannot be verified from code or evidence. SS-09 terms are needed for a statement. Privacy wording needs counsel review. A secret appears in a source file.
