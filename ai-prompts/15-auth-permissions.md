# 15 — Operator access and permissions · SheetSync

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `12-scaffold.md`, `14-data-model.md`; env schema and DB exist.
**Attach / @-reference:** `docs/architecture/ADR.md` ADR-003, `docs/architecture/ARCHITECTURE.md` "Security and privacy model", `docs/product/PILOT_SPEC.md` "Roles and permissions", `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S6`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** SS-G1 (operator surface and auth mechanism). Stop if it is unapproved.
**Human inputs needed:** approved SS-G1 choice; how the operator reaches the surface (host/OS, VPN, IP allow-list or login)
**Produces:** access-control module (role/ownership checks), operator auth (only if SS-G1 selects app-level login), denial-path tests. Protected files: none beyond new tests.

## Role
Senior backend engineer implementing deny-by-default access control for a single-operator integration worker.

## Context
- Roles: **Operator** configures, reads run history, retries eligible failures, exports. **Worker/service** verifies HMAC, persists, writes rows, retries; cannot change configuration or mark `written` without Sheets confirmation. **Shopify** sends signed webhooks only. **Anonymous** has no access to configuration, events, run log or export (`PILOT_SPEC.md`).
- ADR-003: no public signup, no application user table is required; operator access is host/OS or one maintained operator-only auth mechanism if a UI exists. The Worker runs under a restricted service account.
- Every event, row, run and export query checks store ownership; there are no public routes except the webhook receiver (`ARCHITECTURE.md`).
- Configuration (store, sheet, mapping, retry values) is operator-owned and read-only to the Worker.
- Audit entries are required for configuration, write, retry, export and **denied attempts** (`ARCHITECTURE.md`).
- Cross-store means a request or event for a shop other than the approved one.

## Task
Build a small access layer: an `actor` type (`operator`, `worker`, `anonymous`) resolved once per request or job; a single `authorize(actor, action, resource)` function over the actions `config.read`, `config.change`, `event.read`, `run.read`, `run.retry`, `export.create`, `export.read`, `audit.read` with a table of allowed combinations taken from the roles above; store-scoped query helpers that take `businessId` from the actor, never from request input; denial recording to `AuditEntry` (action, resource, actor kind, outcome, no PII). If SS-G1 selects app-level login: one maintained auth library, single operator credential (hashed with Argon2id or bcrypt) from env, rotating server-side sessions, login rate limiting, CSRF protection on every mutating route, logout that invalidates the session. If SS-G1 selects host-level access: document the exposure boundary in code comments' *why* style and add a test that operator routes are not bound on the public listener.

## Process
1. **Explore (read-only):** read the attached docs and any existing routing. Find the closest pattern in `src/`.
2. **Plan:** at most 6 bullets: actor resolution, permission table, scoped helpers, auth library, tests. Stop if SS-G1 is unapproved.
3. **Tests first (from the docs, not the code):** for each action and each role, one allow or deny test. Include: anonymous denied on every operator action; Worker denied `config.change` and `export.read` of configuration secrets; operator for a different store denied; a store ID in the request body ignored. Show failures first.
4. **Implement:** the smallest layer that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one permission table, plain functions, no policy framework.
- Standards: `02-STANDARDS.md §S1` (deny by default, server-side on every mutation, store scoping, session and CSRF rules if applicable, rate limit on login), `§S6` (401/403/409/429 error envelope), `§S1` logging (denials logged without PII).
- Do not build: signup, password reset, roles beyond the four above, multi-user admin, OAuth sign-in, API keys for third parties, a user table unless SS-G1 requires one.
- No new dependency unless `PLAN.md` names the auth library; otherwise stop and ask.
- Never weaken a denial test. Security-critical tests are human-reviewed.
- Error responses for denials are generic; details go to the audit entry.
- Do not log credentials, session IDs or cookies.

## Acceptance (done means)
- [ ] Permission table covers every action × role; each cell has a test (supports SS-F3-F anonymous retry denied, SS-F4-F anonymous/cross-store export denied, SSX-HMAC Worker cannot change configuration)
- [ ] Store ID cannot be supplied by the client; cross-store access denied and audited
- [ ] If app-level login: rate limit, session rotation, CSRF and logout tests pass
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Diff contains only access-control work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not relax a rule to pass.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs covered, (4) new dependencies (auth library if any, with checks), (5) assumptions, (6) open questions, (7) human review focus: the permission table, session and CSRF code, any route left unauthenticated. Propose commit `feat(auth): add deny-by-default operator access` and a PR description.

## Stop and ask if
SS-G1 is not approved. The docs imply a user account the ADR says is not needed. A route must be public other than the webhook receiver. A dependency not in `PLAN.md` is needed.
