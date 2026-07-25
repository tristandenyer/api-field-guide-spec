# api-agent.yaml

![The API Field Guide](og.jpg)

**[View the interactive one-pager →](https://tristandenyer.github.io/api-field-guide-spec/)**

**A companion spec for OpenAPI that gives AI agents everything they need to work with an API they have never seen before.** The principal idea is that you point your AI agent at an API and the API Field Guide gives it the broader context for the agent to reason through to success, even with auth and human-in-the-loop requirements. In movie terms: think of it as the Ocean's Eleven briefing for your agent. Before anyone touched the vault, they knew the layout, the guards, the alarms, and the way out.

June 2026: This spawned from drafting a CFP submission for a talk at AI Engineer World's Fair. The talk was not accepted, so this RFC takes the other route I had hoped for: straight to the community, in the open, to live or die on its merits.

---

## The problem

OpenAPI tells agents what an API is. Nothing passes on what engineers learned the hard way: the rules behind the call sequence, what a successful response actually means in this domain, how to authenticate, when to stop and ask a human, and what to do when the API changes or shuts down.

APIs were not designed to teach and lend context to the machines that call them. `api-agent.yaml` is how they do that, with the goal that an agent can reason its way to a 200 (sometimes with a human in the loop).

## What it is

A machine-readable YAML file the API author publishes alongside `openapi.yaml`. It does not replace OpenAPI, Arazzo, `auth.md`, or any other existing spec. It points to them via a `refs` block, then adds the layer none of them cover.

It composes cleanly with `auth.md`: `auth.md` answers *how an agent registers and gets credentials*, while `api-agent.yaml` answers *how a credentialed agent operates this API safely*, binding scopes to operations and describing how to recover from auth failures mid-workflow.

Built in four layers:

- **What to know:** conceptual model, key insights, auth guidance (registration via `auth.md`, scopes bound per operation), read-after-write lag, pagination rules, what the docs leave out
- **What to do:** per-endpoint preconditions, constraints, compensation operations, latency expectations, human-approval thresholds
- **What changed:** version diffs, deprecation forwarding, sunset notices with successor pointers
- **What to say:** a feedback channel modeled on `security.txt` so agents can report problems back to the owner

Together these form the **self-healing loop**: an agent that hits undocumented behavior re-fetches the file, compares versions, and either adapts using the migration notes or reports the contract as stale so the owner can fix it. One agent's failure becomes every agent's knowledge.

The file also has a second role: a **directory**. APIs routinely live on origins their owners do not brand — vendor gateway domains, dedicated API subdomains, acquisition-era hosts. A root-domain `api-agent.yaml` can be a thin `apis` index pointing to each API and its field guide, wherever they live. Directories are discovery hints, never authorities: an agent confirms every pointer at the API's own origin before trusting it.

The spec also ships with a **trust model**: the file is advisory, API-authored, and untrusted by default. Descriptive fields are safe to reason over; imperative fields require human approval; declared limits must also be enforced server-side. Authority is origin-anchored — only a file served from the API's own origin speaks for that API. See Security Considerations in [SPEC.md](SPEC.md).

**Cost:** a typical file runs 300 to 1,500 tokens, less than one failed call-and-retry cycle. Every section is optional, and a quarter-filled file is a normal file.

## How agents find it

An agent that knows only the domain looks first at the predictable well-known location, following the same convention as `security.txt`. No prior knowledge of the versioned path required.

```
https://api.example.com/.well-known/api-agent.yaml
```

Where an API serves multiple live versions, each may also publish a Field Guide next to its versioned surface:

```
https://api.example.com/v2/api-agent.yaml
```

The file also carries a `canonical` address pointing to a git-committed copy that survives deployment changes, deprecation, and full shutdown.

## How it is generated

The majority of the file can be AI-generated from the tooling engineers already use: API collections, test runs, catalogs, and monitors, whether they live in Postman, Bruno, Insomnia, Hoppscotch, or an in-house system. A super prompt fills the gaps. Human curation handles what automation cannot reach.

## Status

Draft RFC v0.4, open for public comment.

This spec is proposed directly to the community. Review it, challenge it, and improve it.

## Repository contents

```
SPEC.md                         Full specification
README.md                       This file
CHANGELOG.md                    Version history
CONTRIBUTING.md                 How to contribute
LICENSE                         Apache 2.0
index.html                      Interactive one-pager (GitHub Pages)
schema/
  api-agent.schema.json         JSON Schema for validation
examples/
  orders-api.api-agent.yaml     Financial API example
  crud-api.api-agent.yaml       Simple CRUD API example
  sunset-api.api-agent.yaml     Sunset and successor example
  directory.api-agent.yaml      Root-domain directory example (apis index)
```

An interactive overview, with a clickable example file, lives at [tristandenyer.github.io/api-field-guide-spec](https://tristandenyer.github.io/api-field-guide-spec/).

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

Open questions for the community live in [GitHub Discussions](https://github.com/tristandenyer/api-field-guide-spec/discussions).

## License

Apache 2.0

## Further reading

[Your API has a spec. It doesn't have a field guide.](https://www.tristandenyer.com/work/api-field-guide-for-ai-agents), a write-up on why this exists.
