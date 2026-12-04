# 16 — Cross-cutting foundations · SheetSync

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** no (may follow `15`)
**Run after:** `12`, `14`, `15`. **This prompt runs before any `20`+ prompt.**
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md` ("Monitoring", "Environment separation"), `docs/product/PILOT_SPEC.md` (F1–F4 validation), `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S3 §S5 §S6`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** SS-03 (PII allow-list contents), SS-06 (run-log fields), SS-05 (retry numbers as config, not code). If unapproved, build the helpers with empty allow-lists that reject everything, and say so.
**Human inputs needed:** none beyond approved SPEC-LOCK values
**Produces:** `src/config`, `src/logging`, `src/errors`, `src/http` helpers, health endpoints, injectable clock and ID source, idempotency/version-guard helpers, shared PII allow-list module, spreadsheet-formula escaper, redaction function. No protected file.

## Role
Senior Node.js engineer building shared plumbing once so features do not reinvent it.

## Context
- Providers: Shopify (inbound), Google Sheets (outbound). Every outbound call needs a timeout; retries are bounded with exponential backoff and jitter (`02-STANDARDS.md §S5`, SS-05).
- Logs must carry request ID and never carry buyer PII, tokens, credentials, raw payloads or sheet contents (`ARCHITECTURE.md` "Security and privacy model").
- One allow-list of buyer-PII-safe fields drives sheet mapping, run-log and export (`BUYER_PII_FIELDS`, SS-03).
- Formula-like cells (`=`, `+`, `-`, `@`, tab, CR prefixes) are escaped everywhere they leave the system (`PILOT_SPEC.md` F2, F4).
- Retry values: `RETRY_MAX_ATTEMPTS`, `RETRY_BACKOFF_SECONDS`, `SHEETS_RATE_LIMIT` come from config (`DEPLOYMENT.md`).
- Health: liveness and readiness (DB reachable, credential present) without secrets (`02-STANDARDS.md §S5`).
- Duplicate or competing mutations are guarded by DB constraints and a claim/version guard (ADR-002; `ARCHITECTURE.md` invariants).

## Task
Build, with tests: (1) typed config loader over the `12` env schema, exposing retry, PII allow-list, mapping version and limits; (2) structured JSON logger to stdout with level, timestamp, request ID and a `redact` that removes configured sensitive keys and any value matching known secret shapes; (3) request-ID middleware; (4) one error envelope (`code`, `message`, optional `details`) and an error-to-status mapper (400/422, 401, 403, 404, 409, 429); (5) liveness and readiness endpoints; (6) body-size-limited raw-body reader for the webhook route (exposes the unparsed bytes); (7) allow-list schema helper for request validation; (8) `escapeSpreadsheetCell(value)`; (9) `piiAllowList` module; (10) `Clock` and `IdSource` interfaces with system and fixed fakes; (11) `claimEventForProcessing` and `withVersionGuard` helpers over the DB (exact signatures follow `PLAN.md`); (12) a bounded-backoff calculator signature stub if `PLAN.md` places it here, otherwise leave it to `22`.

## Process
1. **Explore (read-only):** read the attached docs and `src/` skeleton. Follow the style set in `12`.
2. **Plan:** at most 6 bullets: modules, tests, what stays for `22`. Ask about gaps.
3. **Tests first:** logger redaction (a fake secret, a fake email and a fake token never appear in output), escaper cases (each hostile prefix, benign text unchanged, values with leading spaces), error mapper, env failure prints names only, health endpoints return no secrets, claim helper lets exactly one of two concurrent callers win. Show failures first.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, unit and integration tests, audit.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, injected clock/IDs, no logging framework unless `PLAN.md` names it, no singletons hiding state.
- Standards: `02-STANDARDS.md §S1` (V16 logging, formula escaping, size limits), `§S3` (single PII allow-list), `§S5` (structured logs, health, config fail-fast), `§S6` (error envelope, guards).
- Do not build: a generic plugin system, a metrics or tracing stack, a notification sender, any Telegram or alert client, caching, feature flags.
- No new dependencies beyond `PLAN.md`.
- Never edit or skip existing tests.
- Fixtures use fake secrets and fake emails only.
- Do not let helpers read `.env*` files directly beyond the loader.

## Acceptance (done means)
- [ ] A log call with a webhook-like payload never emits buyer PII or secrets (supports SSX-CRED)
- [ ] `escapeSpreadsheetCell` neutralises every documented prefix (supports SS-F2-P, SS-F4-F)
- [ ] Concurrent `claimEventForProcessing` gives one winner (supports SSX-REPLAY, SS-F3-F)
- [ ] Health endpoints reply; readiness fails cleanly when DB is down
- [ ] Config failure message lists names only
- [ ] Format, lint, typecheck, tests, audit pass; diff only foundations
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not weaken a test or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) commands and results, (3) case IDs partly covered, (4) new dependencies, (5) assumptions (empty allow-list default), (6) open questions, (7) human review focus: redaction, escaper, claim helper. Propose commit `feat: add logging, errors, config and idempotency helpers` and a PR description.

## Stop and ask if
A helper would need a library not in `PLAN.md`. SS-03 or SS-06 contents are unknown and the default of rejecting everything blocks the plan. A doc rule conflicts with the redaction approach.
