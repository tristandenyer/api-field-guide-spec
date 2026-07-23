# Changelog

All notable changes to the api-agent.yaml spec will be documented here.

This spec uses semantic versioning.
- Patch releases (0.1.x): clarifications only, no schema changes
- Minor releases (0.x.0): additive fields, backward compatible
- Major releases (x.0.0): breaking schema changes, require tooling updates

---

## [Unreleased]

### Added
- **Security Considerations and Trust Model** section in SPEC.md. Defines the file as advisory, API-authored, and untrusted by default; separates descriptive fields (safe to reason over) from imperative fields (require human approval or verification: `tooling.testRunner.*`, `failures[*].failoverTo`, `lifecycle.successor.agentContract`); names free-text fields as a prompt-injection surface; requires server-side enforcement of limits; cautions against `humanGates.onTimeout: proceed` on irreversible actions; clarifies that `signed` is not yet a verified-authenticity signal. Prose only — no schema changes.
- `LICENSE` file (Apache 2.0). The license was previously stated in README/SPEC but the license text was not included in the repository.
- Relationship table rows for `agents.json` (Wildcard) and `ai-agent.json` (Aiia), clarifying composition vs. orthogonality.
- Credential-broker guidance in the `auth` section: `humanRequired` is satisfied by broker-granted access; raw secrets never transit the agent's context.
- Vendor-neutral note in the Generation Pipeline (Postman, Bruno, Insomnia, Hoppscotch, or in-house tooling as generation sources).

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
