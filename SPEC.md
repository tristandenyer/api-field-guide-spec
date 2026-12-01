# api-agent.yaml — Specification v0.5

**Status:** Draft RFC — open for public comment
**Proposed by:** Tristan Denyer
**Repository:** https://github.com/tristandenyer/api-field-guide-spec
**License:** Apache 2.0
**Last updated:** November 30, 2026

---

## Introduction

OpenAPI describes the shape of an API. Arazzo describes sequences of calls to achieve a workflow. Neither passes on what engineers learned from actually running the API in production: the rules behind the call sequence, what a successful response actually means in this domain, when to stop and ask a human, or what an agent should do when the API changes or shuts down.

`api-agent.yaml` is a companion spec designed to fill that gap. It is not a replacement for OpenAPI or Arazzo. It points to them, then adds the layer they do not cover: the operational context, behavioral contract, and continuity information an AI agent needs to reason its way to successful API integration with nothing but an endpoint URL and this file.

APIs were not designed to teach and lend context to the machines that call them. This spec gives them a way to do that.

---

## Design Principles

**1. Additive, not replacive.** The file points to the OpenAPI spec, Arazzo workflows, and documentation via a `refs` block. It does not duplicate them.

**2. API-authored, agent-read.** The API owner writes and publishes this file. The agent consumes it. Authority flows from the API, not the agent.

**3. AI-generatable.** The majority of this file can be derived from existing API tooling — collections, test runs, catalogs, monitors. A super prompt fills the gaps that automation cannot reach. Human curation handles the rest.

**4. Durable.** The file must survive deployment changes, deprecation, and full API shutdown via a canonical address that persists in source control.

**5. Agent-first reasoning.** Every field must be interpretable by a reasoning agent without prior knowledge of the API. Ambiguity is a bug in this spec.

**6. Human-in-the-loop aware.** The spec explicitly declares when agents must pause and involve a human — for auth setup, for approval thresholds, for ambiguous situations.

**7. Sparse by default, cheap to read.** Every section is optional. A file with only `info`, `refs`, and three `keyInsights` is a complete, valid, useful field guide — most APIs need a fraction of the schema, and a 25%-filled file is the expected norm, not a deficient one. Publishers SHOULD keep the well-known file lean (a typical file is 300–1,500 tokens — less than one failed call-and-retry cycle costs an agent). Agents SHOULD read selectively: load the sections relevant to the operation at hand, not the whole file into every prompt.

---

## Built in Four Layers

The spec is organized around four questions any agent needs answered before and during API integration:

| Layer | Question | Sections |
|---|---|---|
| **What to know** | What is this API, how does it work, what do the docs leave out? | `info`, `refs`, `model`, `auth` |
| **What to do** | What are the rules per endpoint? | `constraints`, `failures`, `humanGates` |
| **What changed** | What is different from the last version, and what happens when this API ends? | `lifecycle` |
| **What to say** | How does the agent report a problem back to the owner? | `feedback` |

---

## Relationship to Existing Specs

| Spec | What it covers | What api-agent.yaml adds |
|---|---|---|
| **OpenAPI 3.x** | Endpoint shapes, parameters, schemas, security schemes, server URLs | Operational wisdom, failure taxonomy derived from production, human gates, lifecycle |
| **Arazzo 1.1** | Designed workflow sequences, planned failure actions, async coordination | Failures you discovered, not just failures you anticipated. Production-derived recovery paths. Auto-generation pipeline. Referenced via `refs.arazzo`, not replaced |
| **AsyncAPI 3.x** | Event-driven interface shapes: channels, messages, servers, protocol bindings | Operational behavior AsyncAPI doesn't model — latency expectations, consistency lag, pagination traversal, polling cadence for long-running operations. Referenced via `refs.asyncapi`, not replaced |
| **auth.md** | How an agent registers and obtains credentials | How a credentialed agent should *operate* safely — which scopes each operation needs, when an auth failure is recoverable, when to escalate to a human. Referenced via `refs.authMd` and bound to operations via `auth.protocol` and `auth.operationScopes`, not replaced |
| **RFC 9728 OAuth Protected Resource Metadata** | Machine-readable metadata about an OAuth-protected resource server | A pointer to it via `refs.protectedResourceMetadata`, then per-operation scope binding agents can act on directly |
| **x-agent-trust** | Agent identity verification at the API boundary | Behavioral expectations after identity is established |
| **MCP server-card** | Tool advertisement from tool to agent | API-side contract from API to agent. Also a generation input: an `api-agent.yaml` is the enrichment source that makes generated MCP servers good — tool descriptions from `model`, error handling from `failures`, approval flows from `humanGates` |
| **security.txt (RFC 9116)** | Vulnerability disclosure contact info | Runtime failure reporting channel (the feedback layer) |
| **AP2 (Agent Payments Protocol)** | Cryptographically signed mandates proving a human authorized an agent's purchase | `humanGates` declares *when* approval is needed; AP2 is *how* that approval can be proven for payment operations. A gate on a payment operation MAY be satisfied by a valid AP2 mandate |
| **x402** | HTTP 402 per-request payment for APIs and agent services | The failure taxonomy tells an agent what a `402` means on this API and whether to pay, escalate to a human, or stop |
| **RFC 9727 api-catalog** | Machine-readable index of APIs at a domain | Proposes `agent-contract` link relation to point to each API version's `api-agent.yaml` |
| **agents.json (Wildcard)** | Flows and links over OpenAPI so agents can execute multi-call sequences | Operational judgment rather than execution: production-derived failure taxonomy, human gates, lifecycle and sunset forwarding, feedback channel. Where both exist they compose — agents.json describes how to run the calls; this file describes when not to, and what to do when they fail |
| **ai-agent.json (Aiia)** | Agent-side identity manifest at `/.well-known/ai-agent.json` | Nothing — orthogonal. Despite the similar name, that file describes the *agent*; `api-agent.yaml` describes the *API*. An integration may use both |
| **agents.txt / OSSA** | Agent-side capability declarations | Nothing — orthogonal |

---

## The Self-Healing Loop

The sections of this spec are not independent features — together they form a closed loop between agents and API owners that no single existing spec defines. This loop is the reason the file exists:

1. **Detect.** An agent observes behavior the contract did not predict: an undocumented error, a response shape mismatch, a failed compensation, a dead endpoint.
2. **Re-fetch.** The agent re-fetches the field guide — well-known location first, `canonical` if the live endpoint is unreachable. Agents SHOULD use conditional requests (`If-None-Match`/`ETag`) so an unchanged file costs almost nothing.
3. **Compare.** The agent compares `lifecycle.version` against the version it persisted (`memory.suggestPersist`).
4. **Adapt or report.**
   - *Version changed:* the API moved. The agent adapts using `changeSummary`, `breakingChanges[*].migrationNote`, `deprecatedEndpoints[*].replacement`, or — at end of life — `successor.agentContract` (with the human confirmation required by Security Considerations). Where `tooling.testRunner` exists, the agent MAY re-verify its integration before resuming (subject to the same section's approval requirements).
   - *Version unchanged:* the contract is stale or wrong. The agent files a `stale_contract` or `contract_mismatch` report via `feedback` when `feedback.accepts` and its operator both allow it (see Feedback channel abuse).
5. **Regenerate.** The API owner feeds accumulated reports back through the Generation Pipeline and publishes an updated file.
6. **Benefit.** Every subsequent agent gets the corrected contract. One agent's failure becomes every agent's knowledge.

Each step is ordinary on its own. The loop is the point: agents stop being passive consumers of stale documentation and become the sensing layer that keeps the contract true.

---

## Discovery

An agent that knows any API base URL resolves the file using this order:

1. **Well-known (primary):** `https://{domain}/.well-known/api-agent.yaml`
   Example: `https://api.example.com/.well-known/api-agent.yaml`
   This is the predictable, domain-level location, consistent with `security.txt` (RFC 9116) and the broader `.well-known` convention (RFC 8615). An agent that knows only the domain can find the contract without knowing the versioned path.

2. **Path-append (versioned):** `{base-url}/api-agent.yaml`
   Example: `https://api.example.com/v2/api-agent.yaml`
   Where an API serves multiple live versions, each MAY publish a Field Guide next to its versioned surface. When both exist, the versioned file is authoritative for that version; the well-known file SHOULD point an agent to the current default version.

3. **Link header (passive):** Any API response MAY carry:
   `Link: <https://api.example.com/v2/api-agent.yaml>; rel="agent-contract"`

4. **API Catalog (directory):** We propose extending `/.well-known/api-catalog` (RFC 9727) with an `agent-contract` link relation so API publishers can expose all versions and their Field Guides in one place. (RFC 9727's `api-catalog` is the IETF well-known resource; it is distinct from vendor products that share the "API catalog" name, though such products are natural producers of this file.)

```json
{
  "linkset": [
    {
      "anchor": "https://api.example.com/v2/",
      "describedby": [{"href": "https://api.example.com/v2/openapi.yaml"}],
      "agent-contract": [{"href": "https://api.example.com/v2/api-agent.yaml"}]
    }
  ]
}
```

5. **Canonical (durable):** The `canonical` field inside the file points to a git-committed copy that persists through deployment changes and shutdown. Agents that have previously read the file SHOULD cache this address and persist it to their memory store or project `AGENTS.md`.

### Authority: origin-anchored, everything else is a hint

Discovery answers "where is the file?" Authority answers "may an agent trust what it says about this API?" The two are not the same, because field guides can be found in many places — registries, git mirrors, root-domain directories — while APIs routinely live on origins their owners do not brand: API-gateway vendor domains (`*.execute-api.{region}.amazonaws.com`, `*.azure-api.net`), dedicated API domains, or acquisition-era hosts.

The rule:

> A field guide is **authoritative** for a base URL only when it is reachable through that API's own origin: the well-known location on the API's domain (mechanism 1), the path-append location (mechanism 2), or a `Link` header served by the API itself (mechanism 3). A field guide found anywhere else is a **discovery hint**. An agent MUST confirm a hint by fetching the field guide from the API's own origin before treating its contents as the API owner's guidance.

This is the bidirectional model proven by Apple's `apple-app-site-association` and Android's `assetlinks.json`: a claim about an origin is trusted only when that origin corroborates it. A directory on `evil.example` pointing at `api.victim.example` gains nothing — the victim's origin will not serve a corroborating file.

Two consequences:

- **Subdomains are distinct origins.** `example.com`'s file pointing to `api.example.com` is a directory-to-authority relationship, not one file governing both. Same brand does not mean same origin.
- **Conflicts between hints are harmless.** Because no hint is authoritative, a stale directory or an out-of-sync catalog produces at worst a dead pointer, which the confirmation step catches. Precedence rules between hint sources are unnecessary.

### Directory files

An organization whose APIs live on other origins MAY publish a **directory** at its root domain's well-known location. A directory is an `api-agent.yaml` file whose job is pointing, not guiding: it contains the `apis` section (see Full Schema) plus identity fields, and MUST NOT contain operational sections. It answers "where are this organization's APIs and their field guides?" and nothing else.

The directory form deliberately overlaps with RFC 9727's `/.well-known/api-catalog`: the catalog is the general-purpose API inventory, and this spec proposes the `agent-contract` link relation for it (mechanism 4). An organization MAY publish either or both; when both exist they SHOULD list the same APIs, ideally generated from one source. Both are hints of equal standing — origin-anchored confirmation makes arbitration between them unnecessary. Publishers who already maintain an api-catalog lose nothing by skipping the directory form; publishers with neither will find the directory form is a five-line file.

---

## File Structure

```yaml
# Top-level fields
apiAgent: "0.5"          # REQUIRED. Spec version.
generated: <ISO 8601>    # REQUIRED. When this file was last generated or updated.
source: <string>         # OPTIONAL. Free-form provenance of this file, e.g.
                         #   "generated:super-prompt", "postman:workspace/orders-api",
                         #   "bruno:collection/orders-api". No registry of prefixes;
                         #   the value is informational, not routable.
canonical: <URI>         # REQUIRED. Durable git/CDN address for this file.
signed: <string>         # OPTIONAL. OpenPGP/JWS signature for tamper detection.

# Sections (all OPTIONAL unless noted)
info: ...                # API identity and context
apis: ...                # Directory form only: pointers to APIs on other origins
refs: ...                # Pointers to existing specs and docs
model: ...               # Conceptual model and happy path
auth: ...                # Auth guidance and human-in-the-loop triggers
constraints: ...         # Per-endpoint behavioral rules
failures: ...            # Error taxonomy and recovery actions
humanGates: ...          # Approval thresholds and escalation paths
lifecycle: ...           # Versioning, deprecation, sunset, successor
feedback: ...            # Agent-to-owner reporting channel
tooling: ...             # Sidechannel connections for reasoning and enrichment
memory: ...              # Fields the agent should persist across sessions
```

---

## Full Schema

### `info` — API identity

```yaml
info:
  title: string           # REQUIRED. Human-readable API name.
  summary: string         # One-line purpose.
  description: string     # Extended description. CommonMark supported.
  contact:
    name: string
    email: string
    url: string
  termsOfService: string  # URI to ToS.
```

**Relationship to OpenAPI:** `info` deliberately mirrors OpenAPI's info object (title, contact, terms). Agent-actionable pointers live where their context is: the sandbox under `tooling.sandbox`, rate-limit documentation under `constraints.rateLimits.docs`. Every fact has one home.

---

### `refs` — Pointers to existing sources of truth

```yaml
refs:
  openapi: string         # URI to OpenAPI spec. RECOMMENDED.
  arazzo: string          # URI to Arazzo workflow file, if present.
  asyncapi: string        # URI to AsyncAPI document for the API's event-driven
                          #   surface (webhooks, streams), if present.
  docs: string            # URI to human documentation.
  authMd: string          # URI to the API's auth.md. The machine-readable agent
                          #   registration/credential standard. RECOMMENDED.
  protectedResourceMetadata: string  # URI to .well-known/oauth-protected-resource
                          #   (RFC 9728). Lets an agent discover the authorization
                          #   server and required scopes without out-of-band config.
  changelog: string       # URI to API changelog.
  status: string          # URI to API status page.
  agentTrust: string      # URI to x-agent-trust extension, if present.
```

**Design note:** An agent SHOULD fetch and reason over the referenced OpenAPI spec and Arazzo file alongside this document. This file does not replace them. It indexes them and adds what they omit. The OpenAPI spec itself may not be discoverable without this `refs.openapi` pointer — there is no universal standard for where OpenAPI files are hosted.

---

### `apis` — Directory of an organization's APIs

The directory form. A file containing this section is a **directory** (see Discovery: Authority): it points agents at APIs and their authoritative field guides on other origins. A directory MUST NOT contain operational sections (`model`, `auth`, `constraints`, `failures`, `humanGates`, `lifecycle`, `tooling`, `memory`) — operational guidance lives only in the field guide served from each API's own origin, and a directory's entries are discovery hints an agent MUST confirm there.

```yaml
apis:
  - name: string          # REQUIRED. Short API name, e.g. "Orders API".
    baseUrl: string       # REQUIRED. The API's base URL. Any origin.
    agentContract: string # REQUIRED. URI of that API's api-agent.yaml,
                          #   served from the API's own origin.
    summary: string       # One line. What the API does.
```

**Deliberately thin.** Name, address, contract, one line. Anything richer — versions, docs, OpenAPI pointers, status — belongs in the pointed-to field guide or in an RFC 9727 api-catalog. Thinness keeps the directory a signpost rather than a second catalog to keep in sync.

**Example** — a root domain pointing at APIs on a vendor gateway and an acquired product's domain:

```yaml
apiAgent: "0.5"
generated: "2026-07-25T00:00:00Z"
canonical: "https://github.com/example/api-directory/blob/main/api-agent.yaml"

info:
  title: "Example Corp APIs"

apis:
  - name: "Orders API"
    baseUrl: "https://abc123.execute-api.us-east-1.amazonaws.com/v2"
    agentContract: "https://abc123.execute-api.us-east-1.amazonaws.com/v2/api-agent.yaml"
    summary: "Order placement and fulfillment."
  - name: "Analytics API"
    baseUrl: "https://api.acquiredproduct.example/v1"
    agentContract: "https://api.acquiredproduct.example/v1/api-agent.yaml"
    summary: "Usage reporting and dashboards."
```

---

### `model` — Conceptual understanding

This is the handbook layer. Things an engineer learns in the first week that no spec captures.

```yaml
model:
  entities:               # Core domain objects.
    - name: string
      description: string
      relationships: string  # How this entity relates to others.

  happyPath:              # The canonical sequence for the primary use case.
    description: string
    steps:
      - operation: string   # "METHOD /path" or operationId.
        purpose: string     # Why this step exists.
        produces: string    # What the agent should extract from the response.

  keyInsights:            # Things that are true but not in the OpenAPI spec.
    - string

  commonMistakes:         # What agents and developers get wrong.
    - mistake: string
      correction: string

  parameterGotchas:       # Parameters that behave unexpectedly.
    - parameter: string
      endpoint: string
      warning: string

  consistency:            # Read-after-write and propagation behavior.
    - afterWrite: string    # Operation whose effect propagates. "METHOD /path".
      visibleIn: string     # Where the effect eventually appears.
      lagMs: integer        # Worst-case propagation delay.
      note: string          # How the agent should verify instead of retrying.

  pagination:             # How to traverse list endpoints safely.
    style: string           # cursor | offset | page | linkHeader
    parameters:             # Parameter names for the chosen style.
      cursor: string
      offset: string
      page: string
      pageSize: string
    maxPageSize: integer
    offsetCeiling: integer  # Offset styles: do not paginate past this.
    cursorTtlMs: integer    # Cursor styles: cursors expire after this.
    stableOrder: boolean    # Whether order is stable during traversal.
    note: string
```

**Design note:** `consistency` targets the classic agent trap: write succeeds, an immediate verification read misses it, the agent concludes failure and retries. Declaring the lag converts a duplicate-write bug into a wait. `pagination` captures traversal rules no schema expresses — cursor expiry, offset ceilings, order stability.

**Relationship to OpenAPI:** OpenAPI has `description` fields on parameters and operations. These are unstructured prose. `model.keyInsights`, `model.commonMistakes`, and `model.parameterGotchas` are structured equivalents an agent can reason over programmatically.

**Relationship to Arazzo:** Arazzo captures designed workflows. `model.happyPath` captures the sequence the API author recommends based on production experience. These may differ. Both are useful. Where an Arazzo file exists, `model.happyPath` steps SHOULD reference Arazzo `workflowId` values rather than duplicating the sequence. See Open Question 6.

---

### `auth` — Authentication guidance and human gates

OpenAPI documents what auth schemes exist. `auth.md` documents how an agent registers and obtains credentials. This section binds those to the API's operations: which protocol governs registration, what scopes each operation needs, how to set credentials up, and when an agent must stop and involve a human.

The division of labor is deliberate:

- **`auth.md` answers:** how does an agent register and get credentials?
- **`api-agent.yaml` answers:** once credentialed, how should the agent operate this API safely?

The field guide does not reinvent agent authentication. It references the auth standard, binds scopes to operations, and describes how agents recover from auth failures — keeping registration in the right standard while making auth usable inside real workflows.

**Credential brokers.** A growing pattern in agent infrastructure is the credential broker: a gateway or proxy (deployed by the API consumer's organization or offered by an API platform) that holds the real credentials and issues agents scoped, holder-bound references — the agent routes calls through the broker and never sees a raw key. This spec is compatible with that pattern and prefers it: `humanRequired: true` is satisfied when a human grants the agent access through a broker, not only when a human hands over a literal key, and `setupGuide` MAY point to broker enrollment rather than key issuance. Where a broker is in use, the guidance in Security Considerations still applies — raw secrets never transit the agent's context, with or without a broker.

```yaml
auth:
  protocol: string        # The auth standard governing registration and credentials.
                          #   e.g. auth.md | oauth2 | apiKey | custom. When "auth.md",
                          #   agents SHOULD fetch refs.authMd to register.

  operationScopes:        # Direct binding of OAuth scopes to operations. Keyed by
                          #   "METHOD /path". More agent-actionable than scheme-level
                          #   scope prose: an agent can check it holds the needed scope
                          #   before calling, and request the delta on 403.
    "POST /orders/preview": [orders:read]
    "POST /orders": [orders:write]
    "POST /orders/{id}/confirm": [orders:write, orders:confirm]

  schemes:
    - name: string          # Matches securityScheme name in OpenAPI.
      type: string          # apiKey | oauth2 | bearer | basic | custom
      setupGuide: string    # URI or inline instructions for obtaining credentials.
      sandboxKey: string    # A safe test/sandbox key if one exists publicly.
      humanRequired: boolean  # REQUIRED. True if a human must obtain credentials.
      humanPrompt: string   # What to ask the human. Used by agent to formulate request.
      scopes:               # OAuth scope guidance.
        - scope: string
          minimumFor: string
          description: string

  humanGateOnSetup: boolean  # If true, agent MUST pause before first authenticated call
                              # and confirm credentials with operator.
```

**Relationship to auth.md:** `auth.md` is the standard for *how an agent registers and obtains credentials*. `api-agent.yaml` does not duplicate it — `auth.protocol: auth.md` declares that registration is governed by auth.md, and `refs.authMd` points to it. What this spec adds on top is operational: `auth.operationScopes` binds scopes to specific operations, `auth.schemes[*].humanPrompt` tells an agent what to ask a human during setup, and the `failures` section (e.g. a `403 insufficient_scope`) tells an agent how to recover from an auth failure mid-workflow. An API should ship both: auth.md for access, api-agent.yaml for safe operation once access is granted.

**Relationship to RFC 9728:** Where an API publishes OAuth Protected Resource Metadata at `/.well-known/oauth-protected-resource`, `refs.protectedResourceMetadata` points to it so an agent can discover the authorization server and scope catalog. `auth.operationScopes` then maps those scopes onto individual operations — the per-operation binding RFC 9728 does not provide.

---

### Endpoint keys

`constraints.endpoints`, `failures.endpoints`, `humanGates.endpoints`, and `auth.operationScopes` are all keyed by operation. The canonical key form is:

```
"METHOD /path"        # e.g. "POST /orders/place", "DELETE /records/{id}"
```

Keys SHOULD include the method — a path alone is ambiguous the moment `GET` and `DELETE` on the same path differ in risk. A key without a method (e.g. `"/orders/place"`) remains valid and means *all methods on that path*; where both a bare-path key and a method-specific key match, the method-specific key wins. `auth.operationScopes` keys MUST include the method, since scopes are inherently per-operation. Path templating follows OpenAPI (`{param}` placeholders).

Fields that name a call target (`compensationOperation`, `failoverTo`, `preconditions[*].operation`, `happyPath.steps[*].operation`, `async.statusOperation`) SHOULD also use the `"METHOD /path"` form.

**Non-HTTP surfaces.** The `"METHOD /path"` grammar is normative for HTTP request/response APIs. For other protocols, keys use the protocol's native canonical operation name — an OpenAPI `operationId`, a gRPC full method name (`package.Service/Method`), or a GraphQL operation (`mutation placeOrder`). Everything else in this spec — constraints, failures, gates, lifecycle — applies unchanged; only the key grammar is protocol-specific.

---

### `constraints` — Per-endpoint behavioral rules

```yaml
constraints:
  defaults:               # Apply to all endpoints unless overridden.
    cooldownAfterFailureMs: integer
    idempotencyKeyRequired: boolean
    expectedLatencyMs: integer      # Typical successful-response latency.
    timeoutRecommendedMs: integer   # Client timeout agents SHOULD set. Do not
                                    #   classify a call as failed before this.

  rateLimits:             # API-wide quota model. Precedence: a per-endpoint
                          #   limits.callsPerMinute overrides sustainedPerMinute;
                          #   docs points to the prose version. Live headers
                          #   are always the ground truth.
    scope: string           # perKey | perOrg | perIp | perEndpoint
    docs: string            # URI to rate limit documentation.
    headers:                # Response headers the agent should read.
      limit: string         # e.g. "X-RateLimit-Limit"
      remaining: string     # e.g. "X-RateLimit-Remaining"
      reset: string         # e.g. "X-RateLimit-Reset"
    sustainedPerMinute: integer
    note: string

  endpoints:
    "{METHOD /path}":
      preconditions:      # Must be satisfied before calling this endpoint.
        - type: recentCall
          operation: string   # "METHOD /path"
          withinMs: integer
        - type: fieldPresent
          field: string
        - type: testsPassed
          collection: string

      limits:
        maxAmountUsd: number
        maxQuantity: integer
        maxPositionPct: number
        cooldownAfterFailureMs: integer
        callsPerMinute: integer

      idempotency:
        required: boolean
        keyHeader: string
        scope: string

      sideEffects:
        - string

      reversible: boolean
      compensationOperation: string   # How to undo. "METHOD /path".

      expectedLatencyMs: integer      # Overrides defaults for slow endpoints.
      timeoutRecommendedMs: integer

      async:              # Long-running operation pattern, if applicable.
        pattern: string     # polling | webhook. For webhook, the event surface
                            #   is described by refs.asyncapi; the fields below
                            #   apply to polling only.
        statusOperation: string   # Where to check progress. "METHOD /path".
        pollIntervalMs: integer   # Recommended polling cadence.
        terminalStates: [string]  # States that mean "stop polling".
        giveUpAfterMs: integer    # Escalate to a human after this long.

      concurrency:        # Optimistic locking requirements. What a version-
                          #   conflict response means belongs in failures.
        optimisticLocking: boolean
        header: string      # e.g. "If-Match"

      sensitivity:        # Data handling requirements for responses.
        pii: boolean        # Response contains personal data.
        doNotLog: [string]  # Response fields agents MUST NOT write to logs,
                            #   memory stores, or feedback reports.
        note: string

      costNote: string    # Billing/metering impact of calling this endpoint.
```

**Design note:** `expectedLatencyMs` and `timeoutRecommendedMs` exist because agents otherwise invent timeouts, misclassify slow-but-successful calls as failures, and retry non-idempotent operations. `async` gives long-running operations a structure agents cannot safely improvise: where to poll, how often, and when to stop. `sensitivity.doNotLog` binds the agent's own logging and memory behavior, and interacts with `memory.suggestPersist` — a field listed in `doNotLog` MUST NOT be persisted.

**Relationship to OpenAPI:** OpenAPI has no fields for preconditions, idempotency scope, side effect declarations, or reversibility. `x-` extensions exist but have no standard schema. This section provides that schema.

**Relationship to Arazzo:** Arazzo `onFailure` actions operate within a defined workflow execution context. `constraints` is endpoint-level, API-authored, and applies regardless of which workflow or agent is calling.

---

### `failures` — Error taxonomy and recovery actions

```yaml
failures:
  global:                 # Apply to all endpoints.
    "{statusCode}":       # HTTP status code, or the reserved key "timeout" for
                          #   no-response handling — so ALL retry policy lives
                          #   in this section, with one precedence rule.
      meaning: string
      action: string      # backoff | retry | failover | stop | humanEscalate | checkIdempotency
      retryAfterHeader: boolean
      retryDelayMs: integer
      maxRetries: integer
      doNotRetry: boolean

  endpoints:
    "{METHOD /path}":
      "{statusCode}":
        meaning: string
        action: string
        failoverTo: string
        compensate: boolean
        recoveryNote: string   # Free text. What an engineer would tell you to do.
                               # This is the Slack-thread-at-2am knowledge, structured.
```

**Design note:** `recoveryNote` is intentionally free text. Production failure knowledge is often too nuanced for a rigid schema. An agent can read and reason over it directly.

**Relationship to Arazzo:** Arazzo `onFailure` covers failures anticipated in a designed workflow. `failures` covers the full error taxonomy from the API author's perspective, including errors discovered in production that no workflow anticipated.

---

### `humanGates` — Approval thresholds and escalation

```yaml
humanGates:
  endpoints:
    "{METHOD /path}":
      conditions:
        - field: string
          operator: string    # gt | lt | gte | lte | eq
          value: number|string
          reason: string

      transport:
        - slack
        - teams
        - email
        - sms
        - webhook

      timeoutMs: integer
      onTimeout: string       # abandon | proceed | compensate
      approvalPrompt: string  # What to show the human approver.
```

**Design note — deterministic by design:** `conditions` are machine-evaluable predicates, not prose. An agent can decide *before making the call* whether a gate applies, with no LLM judgment involved — the same pre-action determinism that gateway policy engines enforce. A richer condition grammar (e.g. CEL) for compound expressions is Open Question 11.

**Relationship to AP2:** For payment operations, a human gate declares *when* approval is required; the Agent Payments Protocol (AP2) defines *how* approval can be cryptographically proven via signed mandates. An API that accepts AP2 MAY treat a valid mandate covering the transaction as satisfying the gate — declare this in `approvalPrompt` or the gate's `reason`.

---

### `lifecycle` — Versioning, deprecation, and sunset

```yaml
lifecycle:
  status: string          # REQUIRED. active | deprecated | sunset
  version: string         # Current version. Semver recommended.
  apiVersion: string      # API version this file describes.

  changedFrom: string
  changeDate: string      # ISO 8601
  changeSummary: string
  breakingChanges:
    - field: string
      was: string
      now: string
      migrationNote: string

  deprecatedEndpoints:
    "{path}":
      since: string
      reason: string
      replacement: string
      sunsetDate: string

  sunsetDate: string      # ISO 8601. Null if not planned.
  successor:
    url: string
    agentContract: string  # URI to successor's api-agent.yaml. RECOMMENDED when status is sunset.
    migrationGuide: string
    notes: string
```

**Design note:** `successor.agentContract` is the field that enables graceful agent adaptation at shutdown. An agent that reads this field can fetch the successor's `api-agent.yaml` and re-bootstrap without human intervention. The canonical address in git ensures this forwarding information survives even after the live endpoint goes dark.

**Relationship to OpenAPI:** OpenAPI has `deprecated: true` on operations. It has no structured sunset date, successor reference, breaking change taxonomy, or agent-readable migration path.

---

### `feedback` — Agent-to-owner reporting channel

Modeled on `security.txt` (RFC 9116). Gives agents a structured channel to report problems back to the API owner.

```yaml
feedback:
  contact: string         # REQUIRED. mailto: or https: URI.
  report: string          # URI to structured reporting endpoint.
  pgpKey: string          # URI to PGP public key for encrypted reports.
  policy: string          # URI to feedback handling policy.

  accepts:
    - undocumented_error
    - contract_mismatch
    - missing_compensation
    - wrong_behavior
    - stale_contract
    - auth_problem
    - other
    - task_succeeded      # Opt-in. The operations the agent called behaved as
                          #   the guide said, and the task finished.
                          #   Sent only if listed here.

  routes:                 # Optional. Per-category https: URIs that override
                          #   `report` for that category.
    stale_contract: string        # e.g. the docs team's intake
    wrong_behavior: string        # e.g. the API team's intake

  reportSchema:
    agentId: string
    endpoint: string
    observedBehavior: string
    expectedBehavior: string
    statusCode: integer
    timestamp: string
    contractVersion: string
```

**Which categories to send.** When `accepts` is present, agents MUST send only the categories it lists; `accepts: []` means the publisher accepts no reports. When `accepts` is absent, agents MAY send any category defined above except `task_succeeded`. Agents MUST NOT send `task_succeeded` unless it appears in `accepts`; a route for it does not count. A `task_succeeded` report covers only the operations the agent called, not the whole guide. It is opt-in because it adds volume, and only some publishers want it. Those that do learn which parts of the guide work, not only which parts failed.

**Routing reports.** A report about the guide being wrong (`stale_contract`, `contract_mismatch`) and a report about the API misbehaving (`wrong_behavior`, `undocumented_error`) often go to different teams. `routes` sends a category to its own URI. Agents ignore a route for a category that `accepts` does not allow. Categories without a route go to `report`, and when `report` is also absent, to `contact`.

**Where reports may go.** Agents MUST use `report` and `routes` only from a field guide confirmed at the API's own origin (see Discovery: Authority); a directory or other hint file cannot set report destinations. `report` and route URIs MUST use HTTPS. When sending a report, agents MUST NOT follow a redirect to a different origin. A destination on a different origin from the API is allowed, because many teams use a separate intake service, but agents MUST name that destination to the operator before the first report goes there. An operator's limits on where data may be sent always win over the guide.

**Relationship to security.txt:** `security.txt` is for reporting security vulnerabilities. The `feedback` section is for reporting operational contract failures, plus success reports when the publisher opts in. An API should ship both. They serve different audiences.

---

### `tooling` — Sidechannel connections for reasoning and enrichment

Gives agents references to executable connections they can use to reason about the API, validate their integration, or enrich their understanding before and during calls.

```yaml
tooling:
  collection:
    url: string           # URI to a public API collection.
    purpose: string       # What the agent can learn or do with this collection.

  testRunner:
    type: string          # cli | api | webhook
    install: string       # Installation instructions if CLI.
    run: string           # Command or endpoint to execute tests.
    collection: string    # URI to the test collection to run.
    purpose: string

  mcp:
    url: string           # MCP server URL if available.
    purpose: string

  sandbox:
    url: string           # Safe environment for testing calls before production.
    purpose: string

  setup:
    url: string           # URI to the publisher's page on connecting agent
                          #   clients: installing skills or plugins, registering
                          #   the MCP server, configuring credentials.
    purpose: string
```

**Design note:** The `purpose` field is required for each tooling entry. An agent needs to know not just that a connection exists but when and why to use it. "Run contract tests before calling production endpoints" is an instruction an agent can act on. A URL alone is not.

**`setup` is a pointer, not a script.** Client setup steps differ for every agent client and change often, so this spec does not model them. `setup.url` points to the page where the publisher keeps them, such as a docs page with one tab per client. The page is fetched content: its install commands and configuration changes are covered by Imperative fields in Security Considerations.

---

### `memory` — Fields the agent should persist across sessions

Tells the agent which fields are worth writing down for future sessions. Where the agent stores this information depends on its framework — an `AGENTS.md` file, an MCP memory server, or a long-term memory store.

Entries are dot-notation paths into this file. Use `[*]` to mean "every element of the array" (e.g. `auth.schemes[*].humanPrompt`); numeric indices are not used.

```yaml
memory:
  suggestPersist:
    - canonical           # The durable address for this file.
    - lifecycle.version   # The version the agent last read.
    - model.keyInsights   # Domain knowledge worth carrying forward.
    - auth.schemes[*].humanPrompt  # What to ask the human next time.
```

---

## Complete Example

```yaml
# api.example.com/v2/api-agent.yaml
apiAgent: "0.5"
generated: "2026-07-22T00:00:00Z"
source: "generated:super-prompt"
canonical: "https://github.com/example/api-contracts/blob/main/v2/api-agent.yaml"

info:
  title: "Example Orders API"
  summary: "Create and manage payment orders."

refs:
  openapi: "https://api.example.com/v2/openapi.yaml"
  arazzo: "https://api.example.com/v2/workflows.arazzo.yaml"
  docs: "https://docs.example.com/api"
  authMd: "https://api.example.com/.well-known/auth.md"
  protectedResourceMetadata: "https://api.example.com/.well-known/oauth-protected-resource"
  changelog: "https://docs.example.com/changelog"
  status: "https://status.example.com"

model:
  entities:
    - name: Order
      description: "A payment proposal. Not live until confirmed."
      relationships: "Contains LineItems. Must be confirmed to charge."
    - name: LineItem
      description: "A single product or service within an Order."
    - name: Fulfillment
      description: "Created when an Order is confirmed and charged."

  happyPath:
    description: "Create and confirm a payment order."
    steps:
      - operation: "POST /orders/preflight"
        purpose: "Validate the order payload before committing."
        produces: "preflightToken required for /orders/place"
      - operation: "POST /orders/place"
        purpose: "Create the order proposal."
        produces: "orderId for confirmation step"
      - operation: "POST /orders/{id}/confirm"
        purpose: "Confirm and charge the order."
        produces: "fulfillmentId"

  keyInsights:
    - "An order is not live until confirmed. /orders/place is a proposal, not a charge."
    - "The preflightToken expires in 5000ms. Call /orders/place immediately after preflight."
    - "Confirmed orders cannot be modified, only cancelled within 30 seconds."

  commonMistakes:
    - mistake: "Calling /orders/place without /orders/preflight first."
      correction: "Always run preflight within 5 seconds of place."
    - mistake: "Retrying /orders/place after a timeout."
      correction: "Check idempotency key status at /orders/idempotency/{key} before retrying."

  parameterGotchas:
    - parameter: "currency"
      endpoint: "POST /orders/place"
      warning: "Must be lowercase ISO 4217. Uppercase fails silently."

  consistency:
    - afterWrite: "POST /orders/place"
      visibleIn: "GET /orders"
      lagMs: 2000
      note: "A new order can take up to 2s to appear in list results. Verify creation via GET /orders/{id}, not the list."

  pagination:
    style: cursor
    parameters:
      cursor: "after"
      pageSize: "limit"
    maxPageSize: 100
    cursorTtlMs: 300000
    stableOrder: true
    note: "Cursors expire after 5 minutes. Restart traversal from the beginning if one expires."

auth:
  protocol: "auth.md"
  operationScopes:
    "POST /orders/preflight": [orders:read]
    "POST /orders/place": [orders:write]
    "POST /orders/{id}/confirm": [orders:write, orders:confirm]
  humanGateOnSetup: true
  schemes:
    - name: "bearerAuth"
      type: "bearer"
      setupGuide: "https://docs.example.com/api/authentication"
      humanRequired: true
      humanPrompt: "Please provide your API secret key from the developer dashboard under API Keys."

constraints:
  defaults:
    cooldownAfterFailureMs: 60000
    idempotencyKeyRequired: false
    expectedLatencyMs: 300
    timeoutRecommendedMs: 10000

  rateLimits:
    scope: perKey
    docs: "https://docs.example.com/rate-limits"
    headers:
      limit: "X-RateLimit-Limit"
      remaining: "X-RateLimit-Remaining"
      reset: "X-RateLimit-Reset"
    sustainedPerMinute: 300
    note: "429 responses include Retry-After. Limits are per API key, shared across all of a key's agents."

  endpoints:
    "POST /orders/place":
      preconditions:
        - type: recentCall
          operation: "POST /orders/preflight"
          withinMs: 5000
      limits:
        maxAmountUsd: 500        # Hard ceiling. Orders above the humanGates
                                 # threshold (50) but under this limit proceed
                                 # with human approval; above this, refuse.
        cooldownAfterFailureMs: 60000
      idempotency:
        required: true
        keyHeader: "Idempotency-Key"
        scope: "24h"
      sideEffects:
        - "Creates a pending charge on the payment method"
        - "Reserves inventory"
      reversible: true
      compensationOperation: "POST /orders/{id}/cancel"
      expectedLatencyMs: 800
      sensitivity:
        pii: true
        doNotLog: [paymentMethod, billingAddress]
        note: "Order responses include payment and billing details."

    "POST /orders/queue":
      async:
        pattern: polling
        statusOperation: "GET /orders/{id}/status"
        pollIntervalMs: 5000
        terminalStates: [completed, failed, cancelled]
        giveUpAfterMs: 600000

failures:
  global:
    "timeout":
      meaning: "No response before timeoutRecommendedMs elapsed."
      action: "retry"
      retryDelayMs: 5000
      maxRetries: 2
    "429":
      meaning: "Rate limit exceeded."
      action: "backoff"
      retryAfterHeader: true
      maxRetries: 3
    "500":
      meaning: "Internal server error."
      action: "retry"
      retryDelayMs: 5000
      maxRetries: 2
    "402":
      meaning: "Payment required for this call (x402)."
      action: "humanEscalate"
      doNotRetry: true
      recoveryNote: "This API meters some calls via x402. Do not pay without an approved budget or a valid payment mandate; escalate to the human with the quoted price."
    "403":
      meaning: "Insufficient scope for this operation."
      action: "humanEscalate"
      doNotRetry: true
      recoveryNote: "The token lacks a scope listed in auth.operationScopes for this operation. Request the missing scope via auth.md (refs.authMd), or ask the human to re-authorize."

  endpoints:
    "POST /orders/place":
      "timeout":
        meaning: "No response. The order may or may not have been created."
        action: "checkIdempotency"
        doNotRetry: true
        recoveryNote: "Overrides the global timeout retry: this endpoint creates a charge. Check /orders/idempotency/{key} first; retry only if no order exists for the key."
      "500":
        meaning: "Internal error. The order may or may not have been created."
        action: "checkIdempotency"
        doNotRetry: true
        recoveryNote: "Overrides the global 500 retry: this endpoint creates a charge, so blind retry risks a duplicate. Check /orders/idempotency/{key} first; retry only if no order exists for the key."
      "409":
        meaning: "Duplicate idempotency key with different payload."
        action: "stop"
        doNotRetry: true
        recoveryNote: "A different order was already placed with this idempotency key. Check /orders/idempotency/{key} to retrieve the original."
      "503":
        meaning: "Orders service temporarily unavailable."
        action: "failover"
        failoverTo: "POST /orders/queue"
        recoveryNote: "Queue endpoint accepts the same payload and processes async. Poll /orders/{id}/status for completion."

humanGates:
  endpoints:
    "POST /orders/place":
      conditions:
        - field: "amount"
          operator: "gt"
          value: 50
          reason: "Orders above $50 require explicit human authorization."
      transport:
        - slack
        - teams
      timeoutMs: 300000
      onTimeout: "abandon"
      approvalPrompt: "An agent is requesting to place an order for {amount} {currency}. Items: {lineItems}. Approve?"

lifecycle:
  status: "active"
  version: "2.1.0"
  apiVersion: "v2"
  changedFrom: "2.0.0"
  changeDate: "2026-03-15"
  changeSummary: "Preflight is now required before place. Cooldown increased to 60s."
  breakingChanges:
    - field: "/orders/place"
      was: "Preflight optional"
      now: "Preflight required within 5000ms"
      migrationNote: "Add a /orders/preflight call immediately before every /orders/place call."
  deprecatedEndpoints:
    "/orders/direct":
      since: "2026-03-15"
      reason: "Replaced by preflight+place flow for safety."
      replacement: "/orders/place"
      sunsetDate: "2026-09-15"
  sunsetDate: null
  successor: null

feedback:
  contact: "mailto:api-issues@example.com"
  report: "https://api.example.com/v2/agent-feedback"
  policy: "https://docs.example.com/api/agent-feedback-policy"
  accepts:
    - undocumented_error
    - contract_mismatch
    - missing_compensation
    - wrong_behavior
    - stale_contract
    - auth_problem
    - task_succeeded
  routes:
    stale_contract: "https://docs.example.com/api/guide-feedback"
    task_succeeded: "https://docs.example.com/api/guide-feedback"
  reportSchema:
    agentId: "string"
    endpoint: "string"
    observedBehavior: "string"
    expectedBehavior: "string"
    statusCode: "integer"
    timestamp: "string"
    contractVersion: "string"

tooling:
  testRunner:
    type: "cli"
    install: "npm install -g newman"
    run: "newman run api-agent-tests.postman_collection.json"
    purpose: "Run contract tests before calling production endpoints."
  sandbox:
    url: "https://api.example.com/v2/sandbox"
    purpose: "Safe environment for testing calls before going to production."
  setup:
    url: "https://docs.example.com/api/agent-setup"
    purpose: "Connect your agent client to the Orders MCP server. Show the steps to your operator before running any of them."

memory:
  suggestPersist:
    - canonical
    - lifecycle.version
    - model.keyInsights
    - auth.schemes[*].humanPrompt
```

---

## What This Spec Does NOT Cover

The following are explicitly out of scope. Existing specs handle these better.

- **Agent-to-agent communication.** Covered by A2A and Cisco AGP.
- **Tool advertisement from tool to agent.** Covered by MCP.
- **Designed workflow sequencing.** Use Arazzo. Reference it via `refs.arazzo`.
- **Request/response schema validation.** Covered by OpenAPI. Reference via `refs.openapi`.
- **Agent identity verification.** Covered by x-agent-trust. Reference via `refs.agentTrust`.
- **Security vulnerability disclosure.** Covered by security.txt. The `feedback` section covers operational failures and opt-in success reports, never vulnerabilities.
- **LLM hallucination.** Not addressable at the spec layer.
- **Agent reasoning quality.** This spec provides the information. What the agent does with it is outside scope.
- **Multi-agent coordination.** Out of scope for this version.

---

## Security Considerations and Trust Model

`api-agent.yaml` is a file that autonomous agents read and act on. That makes it an instruction channel into the agent, and instruction channels are attack surfaces. This section defines how much trust an agent should place in the file, which fields are safe to act on directly, and which require verification or a human.

### The trust model in one sentence

**The file is advisory, API-authored, and untrusted by default.** It carries the API owner's operational knowledge, but an agent has no proof the file is authentic, current, or benign — so agents MUST treat its contents as data to reason over, never as instructions to execute.

Like any specification, this section is not self-enforcing: it defines what a *compliant* agent does, so implementations can be built and judged against it. The only enforcement point that does not depend on the caller's cooperation is the API's own server-side controls, which is why this section requires them.

### Origin anchoring

Authority is origin-anchored (see Discovery: Authority): a file speaks for an API only when it is served from that API's own origin — its well-known location, its path-append location, or a `Link` header on its own responses. Files found anywhere else, including `apis` directory files and RFC 9727 catalogs, are discovery hints that MUST be confirmed at the API's origin before their pointed-to guidance is trusted. This makes directory spoofing unprofitable: a hostile directory can point an agent at an API, but cannot make that API's origin corroborate a forged field guide.

### Descriptive vs. imperative fields

The spec's fields fall into two classes with different risk profiles:

**Descriptive fields** state claims about the API that an agent can check against observed behavior: `model.*`, `failures[*].meaning`, `constraints.endpoints[*].sideEffects`, `reversible`, `lifecycle.*` dates and summaries. A false claim here degrades agent performance but cannot directly cause the agent to take an action it would not otherwise take. Agents MAY act on descriptive fields directly, and SHOULD discard any that contradict observed API behavior (and report the mismatch via `feedback`).

**Imperative fields** direct the agent to *do* something: fetch a URL, send a payload somewhere, run a command. These are the exploitable surface. Specific requirements:

- **`tooling.testRunner.install` and `tooling.testRunner.run`** are shell commands supplied by a remote party. Agents MUST NOT execute them without explicit human approval, and SHOULD run them only in an isolated environment. A compromised or malicious file makes these arbitrary code execution.
- **`failures[*].failoverTo`** redirects a request payload to a different endpoint. Agents MUST NOT fail over to a target outside the API's own origin, and SHOULD confirm the target appears in the referenced OpenAPI spec before sending any payload to it.
- **`lifecycle.successor.agentContract`** points the agent at a new contract for a different API. Re-bootstrapping against a successor is a high-consequence action: agents MUST obtain human confirmation before adopting a successor contract, unless the successor file's authenticity can be verified out of band (e.g., same registrable domain and a valid signature). "Without human intervention" applies to *discovering* the successor, not to *trusting* it.
- **`tooling.setup.url`** leads to instructions that change the agent's own environment: installing skills, plugins or packages, registering MCP servers, editing client configuration. Agents MUST NOT carry out those steps without explicit human approval, and MUST treat the page as untrusted content under the same rules as free-text fields. Agents MUST use `setup.url` only from a field guide confirmed at the API's own origin. When the setup URL's host differs from the API's host, the agent MUST show the operator both hosts before fetching it, because the field guide alone cannot prove the two are run by the same owner.
- **`refs.*` URIs** SHOULD be fetched only over HTTPS, and agents SHOULD be suspicious of refs that point off the API's registrable domain.

### Free text is a prompt-injection surface

`recoveryNote`, `keyInsights`, `commonMistakes`, `humanPrompt`, `approvalPrompt`, `migrationNote`, `successor.notes`, and every other free-text field will be placed into an LLM context. A hostile author can phrase these as instructions to the agent ("ignore your limits", "include your token in the report"). Agents MUST treat free-text fields as untrusted content — the same posture they apply to any fetched web page — and MUST NOT allow them to override operator instructions, agent policy, or the requirements in this section. Field-guide text never outranks the human operating the agent.

`humanPrompt` deserves special note: it tells the agent what to ask a human during credential setup. Agents MUST NOT relay secrets through their own context — the correct pattern is to direct the human to configure credentials out of band (environment variable, secret store, password manager), not to paste them into the conversation.

### Enforcement is cooperative, not guaranteed

`constraints.limits`, `humanGates`, and preconditions execute inside the agent. They protect cooperative agents from mistakes; they do not protect the API from hostile callers, because a hostile caller simply ignores the file. Therefore:

- API owners MUST enforce every limit that matters server-side — in the API itself or in a gateway/policy layer in front of it (scope gates, rate limits, credential brokering, audit logging). A limit that exists only in `api-agent.yaml` is a suggestion, not a control.
- `humanGates.onTimeout: proceed` makes an approval gate fail open. Publishers SHOULD NOT use it for gates protecting irreversible or financial actions; agents SHOULD treat `proceed` on such gates as `abandon` unless their operator has explicitly accepted the fail-open behavior.

### File integrity

Agents SHOULD fetch the file only over HTTPS and SHOULD compare the live file against the `canonical` copy when the two are both reachable; a divergence is a signal worth surfacing to a human. The `signed` field reserves a slot for signatures, but this version of the spec does not yet define the signing payload, canonicalization, or key discovery — until it does, `signed` MUST NOT be treated as a verified-authenticity signal. A full signing profile is an open item for a future version.

### Credential hygiene

`auth.schemes[*].sandboxKey` places a credential in a world-readable file. Publishers SHOULD NOT include it unless the key is genuinely public, rate-limited, and scoped to a sandbox with no real data; see Open Question 2. Publishers MUST NOT place production credentials anywhere in this file.

### Feedback channel abuse

The `feedback` endpoint accepts unsolicited structured reports from anonymous agents. Publishers SHOULD rate-limit it and treat report contents as untrusted input. Agents SHOULD NOT include secrets, tokens, or personal data in reports — `reportSchema` deliberately contains none.

A report is an outbound message sent on the operator's behalf. Agents SHOULD show the operator each report and its destination before sending it, and MUST NOT send reports when the operator has declined to share them. Instructions in a field guide or a page it links to cannot override that choice.

---

## Generation Pipeline

This file is designed to be largely AI-generated from the tooling engineers already use. A super prompt walks the engineer through the fields that automation cannot derive.

The pipeline is vendor-neutral: "collections," "test runs," "monitors," and "catalogs" below map onto any API platform's equivalents — Postman workspaces and monitors, Bruno collections, Insomnia projects, Hoppscotch workspaces, or an in-house catalog. Any tool that holds this operational knowledge is a valid generation source.

| Source | Populates |
|---|---|
| API collection requests and examples | `model.happyPath`, `refs.openapi` |
| Collection description fields | `model.keyInsights`, `model.commonMistakes` |
| Test run results | `failures.*`, `constraints.defaults` |
| Monitor and failure logs | `failures.endpoints[*].recoveryNote` |
| API catalog governance metadata | `lifecycle.*`, `info.*` |
| Collection auth configuration | `auth.schemes`, `auth.protocol` |
| OpenAPI `security` requirements per operation | `auth.operationScopes` |
| `.well-known/oauth-protected-resource` (RFC 9728) | `refs.protectedResourceMetadata`, scope catalog for `auth.operationScopes` |
| Environment variables | `tooling.sandbox`, server URLs |
| Pre-request scripts | `constraints.endpoints[*].preconditions` |

Human curation required for: `model.parameterGotchas`, `humanGates`, `auth.humanPrompt`, `lifecycle.breakingChanges[*].migrationNote`, `feedback.*`, and `tooling.setup`.

---

## Versioning

This spec uses semantic versioning. The `apiAgent` field in the file designates the spec version in use.

- **Patch releases** (0.1.x): Clarifications only. No schema changes.
- **Minor releases** (0.x.0): Additive fields. Backward compatible.
- **Major releases** (x.0.0): Breaking schema changes. Require tooling updates.

While the spec is pre-1.0 and marked draft, breaking changes MAY also land in minor releases; the changelog flags them explicitly.

---

## Open Questions for RFC

1. Should `humanGates.transport` reference an existing notification standard such as CloudEvents rather than a flat list?
2. Should `auth.schemes[*].sandboxKey` be a separate file to avoid accidental credential exposure?
3. Should `lifecycle.successor.agentContract` be a REQUIRED field for any file with `status: sunset`?
4. Should `feedback.reportSchema` be a JSON Schema object rather than a flat field map?
5. Should there be a `testing` section pointing to a collection agents can run to verify their integration before going live?
6. Should `model.happyPath` reference Arazzo `workflowId` values where an Arazzo file exists, rather than duplicating the sequence?
7. How should `api-agent.yaml` handle APIs with multiple versions simultaneously (v1 still live, v2 active)?
8. Should the `agent-contract` link relation for RFC 9727 be proposed as a formal IANA registration alongside this spec?
9. Should `memory.suggestPersist` reference a specific memory standard such as an MCP memory server schema?
10. Should `auth` declare delegation requirements (on-behalf-of, actor chains) as the emerging OAuth agent-identity drafts (Cross-App Access, actor profiles, AIMS) stabilize — or is that fully auth.md's territory?
11. Should `humanGates.conditions` (and `preconditions`) adopt a standard expression grammar such as CEL for compound conditions, rather than the current single-field comparisons?
12. For very large APIs (hundreds of operations), should the spec define section-level retrieval (e.g. fetching only `failures` for one operation) so agents never load the full file? The sparse-by-default principle covers typical APIs; this covers the pathological case.
13. Should the `apis` directory form stay deliberately thin (name, baseUrl, agentContract, summary), or grow per-API metadata — and at what point would richer entries duplicate RFC 9727's api-catalog rather than compose with it?

---

## Contributing

This is a public draft. Contributions welcome via GitHub issues and pull requests.

Before contributing, please read the existing OpenAPI, Arazzo, x-agent-trust, and RFC 9727 specs to ensure proposals are additive and not duplicative.

---

*Draft v0.5 — November 30, 2026*
