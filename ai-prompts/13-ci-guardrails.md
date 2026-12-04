# 13 — CI pipeline and repo guardrails · SheetSync

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `12-scaffold.md`; commands for install, format, lint, typecheck, test and audit run green locally.
**Attach / @-reference:** `AGENTS.md`, `package.json`, `02-STANDARDS.md §S2 §S7 §S8 §S9`, `01-AGENT-RULES.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** none
**Human inputs needed:** the Git host (the workflows below assume GitHub-style syntax; if the host differs, say so and adapt); the human sets branch protection and reviewer assignment
**Produces:** `.github/workflows/ci.yml` (or host equivalent), `CODEOWNERS`, PR template, small scripts under `scripts/ci/` for the checks below, commit-message check config. Protected files created here: workflows, `CODEOWNERS`.

## Role
Senior engineer making the SheetSync repo reject unsafe or sloppy changes automatically.

## Context
- Protected files per `02-STANDARDS.md §S2`: `AGENTS.md`, `.cursor/rules/`, `.cursorignore`, workflows, Docker files, package scripts, lockfile, lint/format/TS config, `.env*`, applied migrations, existing tests.
- Integration tests need a real PostgreSQL service in CI (ADR-002).
- Secrets that must never be in the repo: Shopify secret, Google credential, `OPERATOR_AUTH_SECRET`, `DATABASE_URL` (`docs/operations/DEPLOYMENT.md`).
- The test harness distinguishes unit and integration projects (from `12`).
- Release rule: `0.x` until the named signatory accepts at M3; `1.0.0` is a human decision (`02-STANDARDS.md §S8`).

## Task
Create a CI pipeline that on every PR and push to the main branch runs: install from lockfile (`npm ci`), format check, lint, strict typecheck, unit tests, integration tests with a PostgreSQL service container, `npm audit` (fail on high/critical), secret scan, invisible-character scan (U+202A–U+202E, U+2066–U+2069, U+200B–U+200D, U+FEFF) on the diff, a **test-deletion check** (fails if a test file is deleted or the count of `skip`/`only`/`xfail` markers or assertions drops against the base branch), a **protected-file check** (fails with a clear message if a protected file changed and the PR body lacks "protected files changed: yes" with a reason), and a Conventional Commits check on commit messages or PR title. Add `CODEOWNERS` assigning protected files and `src/intake`, `src/sheets`, `src/export` to the named human reviewer (placeholder handle, human fills). Add a PR template with: summary, case IDs, test plan, security and privacy impact, AI-assistance record (tool and model), "protected files changed: yes/no".

## Process
1. **Explore (read-only):** read `package.json` scripts, test config, existing `.github/` if any.
2. **Plan:** at most 6 bullets: jobs, scripts, third-party actions used and their pins, what only a human can set. Ask if the host is not GitHub.
3. **Tests first:** for each custom script, write a test with fixture diffs: a deleted test, an added `.only`, a bidi character, a changed lockfile without approval note. Show each fails before the script exists.
4. **Implement:** minimal scripts and workflow. Third-party actions pinned by full commit SHA, workflow `permissions: contents: read` unless a job needs more, no remote script download.
5. **Verify:** run the scripts locally against crafted diffs and the real pipeline if the host allows.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small scripts, plain Node, no clever frameworks.
- Standards: `02-STANDARDS.md §S2` (SHA-pinned actions, least privilege, no `curl | sh`), `§S7` (integration job uses a real DB, not mocks), `§S8` (commit format).
- Do not build: deployment jobs to production, secrets in CI beyond what tests need, auto-merge, bots that edit code, a release publisher.
- Allowed third-party actions: only those the plan names; look up each action's current commit SHA and note the version in a comment. Ask before adding others.
- Never edit, skip or loosen an existing test or lint rule.
- CI secrets for tests use synthetic values; never real Shopify or Google credentials.
- State plainly in the report which guardrails still need a human: branch protection, required reviews, reviewer assignment, secret-scanning on the host.

## Acceptance (done means)
- [ ] Pipeline runs format, lint, typecheck, unit, integration (real PostgreSQL), audit, secret scan, invisible-character scan
- [ ] Test-deletion and protected-file checks fail on crafted diffs and pass on a clean diff (tests included)
- [ ] All actions pinned by commit SHA; workflow permissions least-privilege
- [ ] PR template and `CODEOWNERS` present with a clear list of human-only follow-ups
- [ ] Diff contains only CI, scripts, templates
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not disable a check to get green.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered (none), (4) new dependencies (none, or the secret-scan tool with justification), (5) assumptions, (6) open questions, (7) human review focus: workflow permissions, action SHAs, protected-file list. Propose commit `ci: add checks and repo guardrails` and a PR description with AI-assistance record.

## Stop and ask if
The Git host is unknown, an action cannot be pinned by SHA, a check would require a repository secret, or branch protection settings are needed (human task).
