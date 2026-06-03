# Contributing to api-agent.yaml

This is a public draft RFC. All feedback is welcome.

---

## Before you contribute

Read these specs first. Proposals that duplicate what they already cover will be closed.

- [OpenAPI 3.1 Specification](https://spec.openapis.org/oas/v3.1.0)
- [Arazzo 1.1 Specification](https://spec.openapis.org/arazzo/latest.html)
- [x-agent-trust OpenAPI Extension](https://spec.openapis.org/registry/extension/x-agent-trust.html)
- [RFC 9116 (security.txt)](https://www.rfc-editor.org/rfc/rfc9116)
- [RFC 9727 (api-catalog)](https://www.rfc-editor.org/rfc/rfc9727)

---

## Ways to contribute

**File an issue** for:
- A field or section that is missing
- A field or section that duplicates an existing spec
- A design decision you disagree with
- A real-world failure mode the spec does not cover

**Open a pull request** for:
- Corrections to the spec text
- New or improved examples
- JSON Schema improvements
- Documentation fixes

**Join a discussion** for:
- The nine open questions listed at the end of SPEC.md
- Broader design conversations before filing a PR

---

## What makes a good proposal

A good issue or PR:

- Names the specific field or section it addresses
- Explains the real-world agent behavior it enables or prevents
- Notes whether any existing spec partially covers this already
- Proposes specific YAML field names and types, not just a concept

A weak proposal:
- Proposes something already covered by OpenAPI, Arazzo, or another spec without explaining why this spec should also cover it
- Is vague about what the agent actually does differently with the new field
- Adds fields that require the agent to interpret prose rather than evaluate a structured value

---

## Design constraints

Any proposal must respect these principles from the spec:

1. **Additive, not replacive.** If OpenAPI or Arazzo covers it, point to them. Do not duplicate.
2. **API-authored.** The API owner writes this file. Proposals that require the agent to write the file are out of scope.
3. **Agent-first.** Every field must be interpretable by a reasoning agent without prior knowledge of the API.
4. **Durable.** Fields that would become stale or invalid at deployment boundaries need a durability story.

---

## Code of conduct

Be direct. Be specific. Assume good faith. Disagreements about design are expected and welcome.
