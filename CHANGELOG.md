# Changelog

All notable changes to the api-agent.yaml spec will be documented here.

This spec uses semantic versioning.
- Patch releases (0.1.x): clarifications only, no schema changes
- Minor releases (0.x.0): additive fields, backward compatible
- Major releases (x.0.0): breaking schema changes, require tooling updates

---

## [0.5.0] — 2026-11-30

**Setup and feedback release.** A field guide can now point agents to the publisher's client setup page, and the `feedback` channel gains opt-in success reports, per-category routing, and rules on where reports may go and when the operator must see them. 0.4 files remain valid, except one with an `http:` `feedback.report` URI (see Changed). The schema accepts `apiAgent` values `"0.3"`, `"0.4"` and `"0.5"`.

### Added
- **`tooling.setup`** (`url`, `purpose`): points to the publisher's page on connecting agent clients (skills, plugins, MCP registration, credentials). The spec points to the page and does not model its steps. Imperative fields rules: agents MUST NOT carry out setup steps without human approval, use the URL only from an origin-confirmed guide, and show the operator both hosts when the setup host differs from the API host.
- **`feedback.accepts: task_succeeded`**: an opt-in report that the operations the agent called behaved as the guide said and the task finished. Agents MUST NOT send it unless it appears in `accepts`.
- **`feedback.routes`**: per-category HTTPS reporting URIs, so guide errors and API errors can go to different teams. Unrouted categories fall back to `report`, then `contact`.
- **Where reports may go**: `report` and `routes` count only from an origin-confirmed guide; no cross-origin redirects when sending; a destination off the API's origin is named to the operator before the first report.
- `accepts` rules made explicit: when present, only listed categories are sent; `accepts: []` means no reports.

### Changed
- **`feedback.report` must use HTTPS** (prose and schema), matching `routes`. A 0.4 file with an `http:` report URI no longer validates.
- Feedback channel abuse: reports are outbound messages on the operator's behalf. Agents SHOULD show each report and its destination before sending, and MUST NOT send reports when the operator has declined. The Self-Healing Loop and the one-pager now say the same.
- `apiAgent` in the spec, the Complete Example and all files in `examples/` is now `"0.5"`.

---

## [0.4.0] — 2026-07-25

**Directory release.** APIs routinely live on origins their owners do not brand — vendor gateway domains, dedicated API domains, acquisition-era hosts. 0.4 makes `api-agent.yaml` the entry point to all of them: a root-domain file can now be a **directory** pointing to each API's own field guide, and a new **origin-anchored authority rule** makes the pattern safe. Fully additive; 0.3 files remain valid (the schema accepts both versions).

### Added
- **`apis` directory form** (the headline): a root-domain `api-agent.yaml` MAY be a directory pointing to APIs and their field guides on other origins (vendor gateway domains, dedicated API domains, acquisition-era hosts). Deliberately thin — `name`, `baseUrl`, `agentContract`, `summary` per entry — and a directory MUST NOT contain operational sections (schema enforces this via `dependentSchemas`). Reconciled with RFC 9727: publish the directory form, an api-catalog with `agent-contract` relations, or both; equal standing as hints, SHOULD list the same APIs.
- **Origin-anchored authority rule** in Discovery: a field guide is authoritative for a base URL only when reachable through that API's own origin (well-known, path-append, or a `Link` header the API itself serves); a file found anywhere else is a discovery hint that agents MUST confirm at the API's origin. Modeled on the bidirectional attestation of `apple-app-site-association` / `assetlinks.json`. Subdomains are distinct origins; conflicts between hints are harmless by construction, so no precedence rules are needed.
- **Origin anchoring** subsection in Security Considerations: directory spoofing is unprofitable because a hostile directory cannot make the target API's origin corroborate a forged field guide.
- Open Question 13: thin vs. rich directory entries and the RFC 9727 duplication boundary.
- **The Self-Healing Loop** section: the normative detect → re-fetch (conditional requests) → compare `lifecycle.version` → adapt-or-report → regenerate → benefit cycle connecting `lifecycle`, `feedback`, `tooling`, `canonical`, and `memory`. The loop is the spec's core value proposition, now stated explicitly.
- **Design Principle 7 — sparse by default, cheap to read**: every section optional, 25%-filled files are the norm, publisher token budget (typical file 300–1,500 tokens), agents read selectively.
- **Payments alignment**: AP2 and x402 relationship-table rows; `humanGates` design note (gates declare *when*, AP2 proves *how* — a valid mandate MAY satisfy a payment gate); `402` entries in the failure taxonomy examples.
- **Determinism note** on `humanGates.conditions`: machine-evaluable predicates, decidable before the call, no LLM judgment required.
- **Non-HTTP surfaces**: endpoint keys MAY be protocol-native operation names (operationId, gRPC `pkg.Service/Method`, GraphQL operations); schema `propertyNames` patterns relaxed to allow them. `"METHOD /path"` remains normative for HTTP.
- MCP relationship row now positions `api-agent.yaml` as the enrichment input for MCP server generation.
- Open Questions 10–12: auth delegation declarations (Cross-App Access / actor profiles / AIMS), CEL-style condition grammar, and section-level retrieval for very large APIs.

## [0.3.0] — 2026-07-22

**Breaking release.** Field renames and removals mean 0.2 files are not valid 0.3 files; see "Removed" and "Changed (naming)". Nothing was in production use.

### Added
- **Security Considerations and Trust Model** section in SPEC.md. Defines the file as advisory, API-authored, and untrusted by default; separates descriptive fields (safe to reason over) from imperative fields (require human approval or verification: `tooling.testRunner.*`, `failures[*].failoverTo`, `lifecycle.successor.agentContract`); names free-text fields as a prompt-injection surface; requires server-side enforcement of limits; cautions against `humanGates.onTimeout: proceed` on irreversible actions; clarifies that `signed` is not yet a verified-authenticity signal. Prose only — no schema changes.
- `LICENSE` file (Apache 2.0). The license was previously stated in README/SPEC but the license text was not included in the repository.
- Relationship table rows for `agents.json` (Wildcard) and `ai-agent.json` (Aiia), clarifying composition vs. orthogonality.
- Credential-broker guidance in the `auth` section: `humanRequired` is satisfied by broker-granted access; raw secrets never transit the agent's context.
- Vendor-neutral note in the Generation Pipeline (Postman, Bruno, Insomnia, Hoppscotch, or in-house tooling as generation sources).
- **Behavior-over-time fields** (additive): `model.consistency` (read-after-write lag — verify, don't retry), `model.pagination` (traversal rules: style, cursor TTL, offset ceiling, order stability), `constraints.defaults`/per-endpoint `expectedLatencyMs` + `timeoutRecommendedMs`, and per-endpoint `async` (polling pattern: status operation, cadence, terminal states, give-up threshold).
- **Operational-context fields** (additive): `constraints.rateLimits` (API-wide quota model: scope, headers, sustained rate; per-endpoint `limits.callsPerMinute` overrides it, `info.rateLimitDocs` stays the prose pointer), per-endpoint `sensitivity` (PII flag, `doNotLog` fields — also excluded from memory persistence), `concurrency` (optimistic locking; conflict-response semantics live in `failures`), and `costNote` (billing impact).
- `refs.asyncapi` pointer and AsyncAPI row in the relationship table (event-driven surface; does not model latency, consistency, pagination, or polling behavior).
- Orders example (SPEC + examples/) demonstrates the new fields; schema updated to match.
- **Endpoint keys** section in SPEC.md: `"METHOD /path"` is the canonical key form for `constraints.endpoints`, `failures.endpoints`, `humanGates.endpoints`, and `auth.operationScopes` (where the method is REQUIRED). Bare-path keys remain valid and mean "all methods on that path"; method-specific keys win on overlap. Call-target fields (`compensationOperation`, `failoverTo`, `preconditions[*].operation`, `happyPath.steps[*].operation`, `async.statusOperation`) SHOULD use the same form. Schema adds `propertyNames` patterns; SPEC and orders examples updated to canonical form.

### Removed (dedup — every fact now has exactly one home)
- `info.sandbox` — the sandbox lives in `tooling.sandbox` (which carries `purpose`).
- `info.rateLimitDocs` — moved to `constraints.rateLimits.docs` so all rate-limit knowledge is in one section.
- `refs.collection` — the collection lives in `tooling.collection`.
- `refs.auth` — per-scheme `setupGuide` covers human auth docs; `refs.authMd` remains the machine-readable pointer.
- `failures[*].humanEscalate` boolean — `action: "humanEscalate"` already expresses it.
- `constraints.defaults.maxRetriesOnTimeout` — replaced by the reserved `"timeout"` key in `failures`, so all retry policy lives in one section.
- `constraints.rateLimits.burst` — underspecified (no window semantics); headers are ground truth.

### Changed (naming)
- Operation references standardized on `operation` naming: `preconditions[*].operation` (was `path`) and `compensationOperation` (was `compensationPath`) — a field holding `"METHOD /path"` no longer has "path" in its name.

### Fixed
- Version drift: README status and SPEC File Structure comment said v0.1 in a v0.2 document; "out of scope for v0.1" now version-neutral.
- Orders example (SPEC + examples/): `limits.maxAmountUsd` raised to 500 so the `amount > 50` human gate is reachable; added a per-endpoint 500 override on `/orders/place` (`checkIdempotency`) so the global 500 retry cannot double-charge a payment call.
- crud example: `humanGateOnSetup` moved from inside a scheme item to the `auth` object level, matching the 0.2.0 correction.
- `memory.suggestPersist` path syntax defined (dot notation, `[*]` wildcard); orders example updated from `[0]` to `[*]`.
- Schema: clarified `feedback.reportSchema` is a declaration map of type names, not typed values.

### Changed
- `source` documented as free-form, informational provenance with multi-vendor examples; the SPEC complete example now uses `generated:super-prompt` instead of a vendor-specific value. Schema description updated to match (no structural schema change).
- Security Considerations: server-side enforcement wording now explicitly includes gateway/policy layers.
- Discovery: clarified that RFC 9727 `api-catalog` is distinct from vendor products sharing the "API catalog" name.

## [0.2.0] — 2026-06-02

Merges coauthor review feedback. Additive and backward compatible; existing 0.1.0 files remain valid.

### Added
- `refs.authMd` — pointer to the API's `auth.md` (machine-readable agent registration/credential standard).
- `refs.protectedResourceMetadata` — pointer to `.well-known/oauth-protected-resource` (RFC 9728).
- `auth.protocol` — declares the auth standard governing registration (e.g. `auth.md`).
- `auth.operationScopes` — direct `METHOD /path` → required-scopes map, more agent-actionable than scheme-level scope prose.
- `auth.md` and RFC 9728 added to the "Relationship to Existing Specs" table, with a dedicated relationship section.
- Example `403 insufficient_scope` failure demonstrating mid-workflow auth recovery via `auth.operationScopes` + `refs.authMd`.

### Changed
- **Discovery order:** `.well-known/api-agent.yaml` is now the primary location; the versioned path-append is the secondary/per-version location. (Was reversed in 0.1.0.)
- `auth.humanGateOnSetup` documented at the `auth` object level in examples (previously shown nested inside a scheme item).

## [0.1.0] — 2026-05-30

Initial draft RFC.

### Sections included
- `info` — API identity
- `refs` — Pointers to existing sources of truth
- `model` — Conceptual understanding, happy path, key insights, common mistakes, parameter gotchas
- `auth` — Authentication guidance and human-in-the-loop triggers
- `constraints` — Per-endpoint preconditions, limits, idempotency, compensation
- `failures` — Global and per-endpoint error taxonomy with recovery actions
- `humanGates` — Approval thresholds and escalation paths
- `lifecycle` — Versioning, deprecation, sunset, and successor pointers
- `feedback` — Agent-to-owner reporting channel modeled on RFC 9116
- `tooling` — Sidechannel connections for reasoning and enrichment
- `memory` — Fields the agent should persist across sessions

### Open questions
Nine open questions are listed in SPEC.md for community input.
