# 20 — Feature F1: receive signed Shopify new-order webhook · SheetSync

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `10`, `11`, `12`, `13`, `14`, `15`, `16` complete. Artifacts: SPEC-LOCK with SS-01, SS-04, SS-G3, SS-G4 approved; DB migrations; foundations (`16`).
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` §2 F1 and "State and action rules", `docs/architecture/INTEGRATION_CONTRACT_SHOPIFY.md`, `ARCHITECTURE.md`, `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S3 §S6 §S7`, `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet. **Your result becomes the golden example, so keep it clean, idiomatic and typical of how this codebase should look.**
**Gate:** SS-01 (store, scopes, secret, webhook version), SS-04 (dedup key), SS-G3 (statuses; where allow-listed fields are held until write), SS-G4 (webhook exposure and acknowledgement time), SS-03 (field allow-list).
**Human inputs needed:** a Shopify development store webhook sample or the documented payload shape; the HMAC secret for development as a local env value only (never pasted into the chat)
**Produces:** `src/intake/*` (route handler, HMAC verifier, payload schema, event store function), tests, shared Shopify-signing test helper. No protected files.

## Role
Senior Node.js engineer building the signed-webhook intake for the SheetSync worker.

## Context
- F1 actor: Shopify sends, the worker receives. Input: raw payload, HMAC header, shop/topic/event headers, new-order fields. Output: `Event` with provider event ID and payload hash (`PILOT_SPEC.md` F1).
- Only `orders/create` for the one approved shop is accepted (`INTEGRATION_CONTRACT_SHOPIFY.md`). Header names and the HMAC encoding come from Shopify's current webhook documentation; look them up and record them in `_state/SPEC-LOCK.md`.
- Persist before acknowledging. Duplicate provider event ID returns the existing event, no second row, no sheet write. Invalid HMAC leaves no persistence beyond sanitized security evidence.
- State path: `received → signature_verified → persisted`. Which of these are stored statuses is SS-G3.
- Case IDs: `SS-F1-P`, `SS-F1-F`, `SSX-HMAC`, `SSX-REPLAY`.
- Empty state: no events means the run log is empty with connection instructions (that UI is `23`/`38`).
- The Event row has no column for order fields in the docs. SS-G3 decides where the allow-listed fields wait for `21`.

## Task
Implement `POST` webhook intake: read raw body with a size cap, verify HMAC over the raw bytes with a constant-time compare, check shop domain equals the approved shop and topic equals `orders/create`, parse and validate the body with an allow-list schema, compute SHA-256 `payloadHash`, keep only allow-listed fields (shared `piiAllowList`), insert `Event` in one transaction (unique `(shop, providerEventId)`), commit, then respond 2xx. On conflict return the existing event with 2xx and write nothing else. On rejection return a generic status (401 bad signature or unknown shop, 400 malformed, 413 oversize) and append a sanitized, rate-capped `AuditEntry`. The handler must not call Google Sheets. The status transitions are a pure function so `50` can test every legal and illegal transition.

## Process
1. **Explore (read-only):** read the attached docs and the `16` helpers (raw-body reader, error envelope, claim helper). Find the router pattern from the scaffold.
2. **Plan:** at most 6 bullets: files, header names, event ID choice, status handling, tests. Ask on any open gate; stop.
3. **Tests first:** write failing tests named for the case IDs. Unit: HMAC verifier (valid, wrong secret, altered byte, whitespace change, wrong length, empty header), transition function, schema allow-list. Integration (real DB): `SS-F1-P: persists a valid signed new-order event once with provider event ID and payload hash`; `SS-F1-F: rejects invalid HMAC`, `unknown shop`, `wrong topic`, `malformed body`, `oversize body`, each with no `Event` and no sheet write; `SSX-REPLAY: returns the existing event for a replay`; `SSX-HMAC: verifies over raw bytes, not re-serialised JSON`. Show them failing for the right reason.
4. **Implement:** smallest change that passes. Keep framework glue thin and logic in pure functions.
5. **Verify:** format, lint, typecheck, unit and integration tests, `npm audit`. Do not weaken tests.
6. **Self-review the diff:** remove anything unneeded. List every changed file not in *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names (`event`, `providerEventId`, `payloadHash`), small functions, no class hierarchy, comments only for *why* with case IDs.
- Standards: `02-STANDARDS.md §S1` (raw-body HMAC, constant-time compare, shop/topic/size/schema validation, replay by unique key, evidence-write cap), `§S3` (store only allow-listed fields plus hash, never raw payload), `§S6` (DB constraint is the dedup authority, 2xx on replay), `§S7` (test names embed case IDs).
- Do not build: Sheets writing (that is `21`), retry (that is `22`), Telegram or any alert, handling of topics other than `orders/create`, multi-store routing, backfill of past orders, acceptance of unsigned test traffic in production mode.
- No new dependencies. If one is needed, stop and ask: name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Never log the body, headers containing the HMAC, or buyer fields. Treat order notes and titles as hostile data.
- Fixtures: synthetic orders on a fake `*.myshopify.com` name, signed by the test helper with a fake secret.

## Acceptance (done means)
- [ ] `SS-F1-P` persists one event with provider event ID and payload hash; response only after commit
- [ ] `SS-F1-F` each rejection case yields no `Event` row, no sheet call, and a sanitized `AuditEntry` (capped)
- [ ] `SSX-REPLAY` a replay and a duplicate after a successful write return the existing event and leave one row
- [ ] `SSX-HMAC` signature verified over raw bytes; cross-store (valid HMAC, other shop) denied
- [ ] Tests added at unit and integration levels, named after case IDs
- [ ] Format, lint, typecheck, tests and `npm audit` pass using the repo's real commands
- [ ] No secrets, buyer fields or raw payload in logs, fixtures or errors
- [ ] Diff contains only F1; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs now covered, (4) new dependencies (should be none), (5) assumptions (header names, event ID choice), (6) open questions, (7) human review focus: HMAC verifier, rejection paths, transaction and constraint use, tests. Propose commit `feat(intake): receive and persist signed order webhooks` and a PR description (summary, case IDs, test plan, security and privacy impact, AI-assistance record, protected files changed: no).

## Stop and ask if
SS-01, SS-04, SS-G3, SS-G4 or SS-03 is not approved. The HMAC secret or header format is unclear. The endpoint would need to be reachable by anything other than Shopify. Acknowledgement would have to happen before persistence. A change crosses into excluded scope.
