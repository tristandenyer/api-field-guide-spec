# api-agent.yaml

**A companion spec for OpenAPI that gives AI agents everything they need to work with an API they have never seen before.** The principle idea is that you point your AI agent at an API and the API Field Guide gives it the broader context for the agent to reason through to success, even with auth and human-in-the-loop requirements. In movie terms: think of it as the Ocean's Eleven briefing for your agent. Before anyone touched the vault, they knew the layout, the guards, the alarms, and the way out.

June 2026: This spawned from drafting through a CFP submission I was working on for an upcoming talk at AI Engineer World's Fair. Hoping that talk gets picked up, so I can propose this on the broader stage, as this repo is a companion piece to that. If it doesn't get picked up, here's to hoping this RFC can live on and get picked up by the community, organically.

---

## The problem

OpenAPI tells agents what an API is. Nothing passes on what engineers learned the hard way: the rules behind the call sequence, what a successful response actually means in this domain, how to authenticate, when to stop and ask a human, and what to do when the API changes or shuts down.

APIs were not designed to teach and lend context to the machines that call them. `api-agent.yaml` is how they do that, with the goal that an agent can reason its way to a 200 (sometimes with a human in the loop).

## What it is

A machine-readable YAML file the API author publishes alongside `openapi.yaml`. It does not replace OpenAPI, Arazzo, `auth.md`, or any other existing spec. It points to them via a `refs` block, then adds the layer none of them cover.

It composes cleanly with `auth.md`: `auth.md` answers *how an agent registers and gets credentials*, while `api-agent.yaml` answers *how a credentialed agent operates this API safely* — binding scopes to operations and describing how to recover from auth failures mid-workflow.

Built in four layers:

- **What to know** — conceptual model, key insights, auth guidance (registration via `auth.md`, scopes bound per operation), what the docs leave out
- **What to do** — per-endpoint preconditions, constraints, compensation paths, human-approval thresholds
- **What changed** — version diffs, deprecation forwarding, sunset notices with successor pointers
- **What to say** — a feedback channel modeled on `security.txt` so agents can report problems back to the owner

## How agents find it

An agent that knows only the domain looks first at the predictable well-known location — the same convention as `security.txt`. No prior knowledge of the versioned path required.

```
https://api.example.com/.well-known/api-agent.yaml
```

Where an API serves multiple live versions, each may also publish a Field Guide next to its versioned surface:

```
https://api.example.com/v2/api-agent.yaml
```

The file also carries a `canonical` address pointing to a git-committed copy that survives deployment changes, deprecation, and full shutdown.

## How it is generated

The majority of the file can be AI-generated from the tooling engineers already use: API collections, test runs, catalogs, and monitors. A super prompt fills the gaps. Human curation handles what automation cannot reach.

## Status

Draft RFC v0.3 — open for public comment.

This spec was proposed at AI Engineer World's Fair 2026. The community is invited to review, challenge, and improve it.

## Repository contents

```
SPEC.md                         Full specification
README.md                       This file
CHANGELOG.md                    Version history
CONTRIBUTING.md                 How to contribute
schema/
  api-agent.schema.json         JSON Schema for validation
examples/
  orders-api.api-agent.yaml     Financial API example
  crud-api.api-agent.yaml       Simple CRUD API example
  sunset-api.api-agent.yaml     Sunset and successor example
```

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

Open questions for the community live in [GitHub Discussions](https://github.com/tristandenyer/api-field-guide-spec/discussions).

## License

Apache 2.0
