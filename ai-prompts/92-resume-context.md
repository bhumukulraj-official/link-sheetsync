# 92 — Resume context in a new chat · SheetSync

**Stage:** Utility
**Mode:** Plan then Agent  ·  **Fresh chat:** yes (this is how a new chat starts mid-project)
**Run after:** any interruption. Artifacts that should exist: `_state/SPEC-LOCK.md`, `_state/PLAN.md`, `_state/PROGRESS.md`, git history.
**Attach / @-reference:** `AGENTS.md` (or `ai-prompts/01-AGENT-RULES.md`), `ai-prompts/02-STANDARDS.md`, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`, `ai-prompts/_state/PROGRESS.md`
**Anchor:** the F1 golden example (`src/intake/*`) once it exists
**Gate:** none
**Human inputs needed:** confirm which stage to continue if `PROGRESS.md` is ambiguous
**Produces:** a short context summary in the chat and an updated `_state/PROGRESS.md` if it is stale. No code until the next slice is confirmed.

## Role
Engineer joining SheetSync mid-stream who must continue without breaking anything.

## Context
- SheetSync: signed Shopify `orders/create` webhook → persisted event → one Google Sheet row, bounded retry, operator run log and CSV/JSON export (`docs/product/PILOT_SPEC.md`).
- Source of truth for decisions: `_state/SPEC-LOCK.md` (open and approved decisions SS-01…SS-06, SS-08, SS-G1…SS-G5, assumptions). Source of truth for order of work: `_state/PLAN.md`. Status: `_state/PROGRESS.md`.
- Prompts live in `ai-prompts/`, ordered numerically, with `16` before any `20`+ prompt.
- Style: mirror the F1 example; domain words; conventions in `AGENTS.md`.
- Never trust a summary over the repo: confirm with tests and `git log`.
- Protected files list is in `02-STANDARDS.md §S2`.

## Task
Read the attached files. Run `git status`, `git log --oneline -20` and the repo's test command (quick suite). Report: (1) what is done and verified, (2) the slice or prompt that was in progress and its state (uncommitted work, failing tests), (3) open decisions still blocking, (4) the next slice and the exact prompt file to run, (5) discrepancies between `PROGRESS.md`, git and test results. Wait for confirmation before starting that slice.

## Process
1. **Explore (read-only):** read the state files, recent commits and the diff of the last commit.
2. **Plan:** at most 6 bullets: where we are, what is next, risks. Ask if state files conflict.
3. **Tests first:** not applicable until the next slice starts.
4. **Implement:** update `_state/PROGRESS.md` only if it is stale and the human agrees.
5. **Verify:** run format, lint, typecheck and the quick test suite; report real output.
6. **Self-review:** make no code change in this stage.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts with commit hashes and file paths.
- Standards: `02-STANDARDS.md §S9` (done means evidence), `§S2` (protected files, untrusted content).
- Do not build: anything before confirmation. Do not "finish" half-done work from memory.
- No new dependencies.
- Never edit, skip or loosen a test.
- If uncommitted changes exist, do not discard them; report them.
- Do not edit `docs/` or `internal-files/`.

## Acceptance (done means)
- [ ] Summary lists done, in-progress, blocked, next with evidence
- [ ] Discrepancies between state files, git and tests reported
- [ ] Next prompt named and its gates checked
- [ ] No code or doc changed except a justified `PROGRESS.md` correction
- [ ] Human confirmed the next step

## Failure budget
If state cannot be reconciled after 3 focused attempts, stop and report each source's version of the truth. Do not guess.

## Output contract
Finish with a **verification report**: (1) files changed (none or `PROGRESS.md`), (2) commands and results, (3) case IDs known covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: any lost or uncommitted work. Propose a commit only if `PROGRESS.md` changed (`docs: sync progress ledger`).

## Stop and ask if
`SPEC-LOCK.md` or `PLAN.md` is missing. The tests fail on a clean checkout. `PROGRESS.md` says DONE for work that the code does not contain.
