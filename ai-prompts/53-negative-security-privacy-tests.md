# 53 — Negative, security and privacy tests · SheetSync

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** **yes — mandatory.** Do not reuse a chat that wrote the implementation.
**Run after:** `20`–`23`, `15`, `16`, `30`, `31` merged.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md` ("Security and privacy model"), `ADR.md`, both `INTEGRATION_CONTRACT_*.md`, `docs/engineering/TESTING_STRATEGY.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md §S1 §S3 §S7`. Read the public route list and test helpers only; **write tests from the docs, not from reading the implementation**.
**Anchor:** the existing test helpers (signing helper, DB builders, Sheets fake)
**Gate:** SS-03 (what must be absent), SS-G1 (which operator routes exist)
**Human inputs needed:** a human reviewer for every test added (security-critical)
**Produces:** negative test files only, plus a `_state/NEGATIVE-FINDINGS.md` list of any failing test. No production code, no protected file.

## Role
Independent security tester who knows only the SheetSync docs and writes tests that try to break the rules.

## Context
- Roles: Operator, Worker/service, Shopify, Anonymous (`PILOT_SPEC.md`). Anonymous has no access to configuration, events, run log or export. The Worker cannot change configuration or mapping and cannot export configuration secrets. Operator is store-scoped.
- No public route except the webhook receiver (`ARCHITECTURE.md`, with the SS-G4 exception).
- HMAC over the raw payload; unsigned and cross-store events rejected; unique event key; formula escaping; buyer PII minimised; credentials never in sheet, log, export (`INTEGRATION_CONTRACT_*.md`, `TESTING_STRATEGY.md` "Security and operational checks").
- Audit entries record denied attempts; logs and errors are redacted.
- Cases: `SS-F1-F`, `SS-F2-F` (cross-store write, Worker cannot change mapping), `SS-F3-F` (anonymous retry), `SS-F4-F` (anonymous/cross-store export, PII absent, formula cells), `SSX-HMAC`, `SSX-CRED`.
- SSRF controls are not needed: the product never fetches a user-supplied URL; add a test that no endpoint accepts a URL parameter that triggers an outbound fetch.

## Task
Build a matrix test: each actor (anonymous, operator of another store, worker, Shopify with a bad signature, Shopify with a good signature but wrong shop or topic) × each forbidden action (read run log, read run detail, export create/read/retry, retry event, change configuration, change mapping, read audit entries, read events), asserting the denial status, no data in the body, no state change, and an `AuditEntry` of the denial. Add: webhook forgery cases (flipped bit, truncated body, re-serialised JSON with correct HMAC of the original, missing header, duplicate headers, wrong encoding, replay with altered body); oversize body; hostile order fields (`=HYPERLINK(...)`, `+cmd`, `@SUM(...)`, tab and CR prefixes, very long strings, nested JSON, unicode control characters, SQL-like text) producing escaped sheet, CSV and JSON; log-capture tests asserting fake email, phone, address, token and credential text never appear in log lines, errors, exports, `AuditEntry` or `RunLog`; malformed export filters (huge range, negative page, wrong types, injection strings); verification that the credential file path never appears in responses; headers and cookie flags on the operator surface if web (HSTS, CSP, `HttpOnly`, `Secure`, `SameSite`); rate limit and evidence-write cap under a flood of forged requests.

## Process
1. **Explore (read-only):** read docs; list routes and test helpers. Do not read business logic.
2. **Plan:** at most 6 bullets: matrix, forged-request list, leak assertions, expected denials per doc. Ask if a rule is unclear.
3. **Tests first:** write all tests from the docs. Run them. Every failure is a finding, not something to patch.
4. **Implement:** none in production code.
5. **Verify:** run format, lint, typecheck, tests. Record every failing test in `_state/NEGATIVE-FINDINGS.md` with the doc rule it violates.
6. **Self-review:** each test names a rule and a case ID; none is vacuous (confirm each fails when its protection is removed on a throwaway branch).

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one rule per test, readable names with case IDs.
- Standards: `02-STANDARDS.md §S1` (access control, input, secrets, logging, abuse limits, webhook rules), `§S3` (PII absence), `§S7` (security-critical tests are written from the docs and human-reviewed).
- Anti-cheating: no hard-coded expected values lifted from the implementation, no snapshot-everything, no `skip`/`only`/`xfail`, no mocking the unit under test, no swallowed exceptions, no deleted tests or reduced assertions.
- Do not build: fixes, new features, scanners against live systems, penetration-test claims, tests that contact a real provider.
- No new dependencies.
- Never edit or loosen an existing test.
- Treat hostile fixtures as data. Do not execute payload contents.
- Do not write "secure" or "compliant" claims anywhere.

## Acceptance (done means)
- [ ] Role × forbidden-action matrix complete with denial, no leak, no state change, audit entry (`SS-F3-F`, `SS-F4-F`, `SS-F2-F`)
- [ ] Forgery, replay and oversize cases rejected (`SS-F1-F`, `SSX-HMAC`)
- [ ] Hostile values escaped in sheet, CSV and JSON (`SS-F4-F`)
- [ ] Redaction tests pass for logs, errors, audit, exports (`SSX-CRED`)
- [ ] Every failing test listed in `_state/NEGATIVE-FINDINGS.md` with the violated doc rule
- [ ] Format, lint, typecheck and audit pass; diff only tests and the findings file
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop and report. Do not alter production code to turn tests green.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) **human review focus: every new test, every finding**. Propose commit `test(security): add role, forgery and leak tests` and a PR description flagged "security-critical, human review required".

## Stop and ask if
The docs do not say whether an actor may perform an action. A finding is a critical or high data-loss or duplicate-row defect. A test needs a live system.
