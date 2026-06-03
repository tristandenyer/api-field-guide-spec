# Changelog

All notable changes to the api-agent.yaml spec will be documented here.

This spec uses semantic versioning.
- Patch releases (0.1.x): clarifications only, no schema changes
- Minor releases (0.x.0): additive fields, backward compatible
- Major releases (x.0.0): breaking schema changes, require tooling updates

---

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
