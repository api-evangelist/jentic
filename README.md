# Jentic

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Jentic is an AI infrastructure company building the agentic knowledge layer for APIs. Founded in late 2024 and backed by $4.5M in pre-seed funding, Jentic enables enterprises to confidently manage, scale, and govern AI agent initiatives in a unified platform built on open standards. The platform provides secure execution, managed authentication, unified permissions, and observability for AI agents accessing 1,500+ public APIs and 2,000+ agent-ready workflows. Jentic's bet is that AI agents need a standards-based control plane built on OpenAPI plus Arazzo workflows plus MCP, rather than ad-hoc tool wiring inside every agent framework. The platform ships the Jentic Public APIs catalog, the Arazzo Engine (workflow runner), the Standard Agent (a composable ReWOO-style reasoning agent), the Jentic Mini self-hosted execution layer, a hosted Remote MCP server at api.jentic.com/mcp, and the Jentic API AI-Readiness Framework (JAIRF) for scoring API readiness for agents.

**Areas:** AI Agents · Arazzo · OpenAPI · MCP · Workflows · Integration · Agent Runtime · Standard Agent · Just In Time Tooling · Credential Vault · Agent Governance · Observability

## Jentic on APIs.io

Everything profiled for Jentic is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/jentic/](https://apis.io/providers/jentic/)** — or go straight to one of the APIs or properties below.

### APIs (37)

- [Jentic Remote MCP Server](https://apis.io/apis/jentic/jentic-mcp/) — The Jentic Remote MCP Server is the hosted Model Context Protocol endpoint that exposes the Jentic catalog to MCP-capable clients (Claude Desktop, ChatGPT,…
- [Arazzo Engine](https://apis.io/apis/jentic/arazzo-engine/) — Open-source Python engine that executes Arazzo workflow specifications alongside OpenAPI operation definitions. Powers the Jentic platform's workflow…
- [Jentic Standard Agent](https://apis.io/apis/jentic/standard-agent/) — Open-source composable reasoning agent framework that plans, acts, and recovers from failures, preconfigured with Jentic tools and a ReWOO reasoning loop.…
- [Jentic Mini](https://apis.io/apis/jentic/jentic-mini/) — Free, open-source, self-hosted API execution layer that sits between an agent and the outside world. The agent says what it wants to do and Jentic Mini…
- [Jentic API AI-Readiness Framework (JAIRF)](https://apis.io/apis/jentic/jairf/) — Technical specification for evaluating how interpretable, operable, and trustworthy an API is for AI systems and autonomous agents. Defines the signals,…
- [Jentic Search API](https://apis.io/apis/jentic/jentic-search-api/) — Semantic search over the Jentic API and workflow catalog using natural language queries.
- [Jentic Access Requests API](https://apis.io/apis/jentic/jentic-access-requests-api/) — Actor-agnostic, multi-item access-request surface (Core / Access bounded context). When an agent's brokered call is rejected by a permission rule — or the…
- [Jentic Actors API](https://apis.io/apis/jentic/jentic-actors-api/) — Unified actor directory — a lightweight read-only view across all actor types (users, agents, service accounts). Returns ID-to-name mappings for UI cache…
- [Jentic Agent Registration API](https://apis.io/apis/jentic/jentic-agent-registration-api/) — Dynamic agent registration (RFC 7591-style) — register a new agent client, poll registration status, update, or delete a registration.
- [Jentic Agents API](https://apis.io/apis/jentic/jentic-agents-api/) — Agent actors — autonomous principals that call the Broker. Covers the agent lifecycle (list, read, approve / deny, enable / disable, archive) and the…
- [Jentic API Operations API](https://apis.io/apis/jentic/jentic-api-operations-api/) — Sub-resource of **APIs** (Registry bounded context). Enumerate the operations exposed by a registered API — either the live (`current_revision_id`) view or…
- [Jentic API Spec API](https://apis.io/apis/jentic/jentic-api-spec-api/) — Sub-resource of **APIs** (Registry bounded context). Download the underlying OpenAPI document for a registered API — either the live (`current_revision_id`)…
- [Jentic APIs API](https://apis.io/apis/jentic/jentic-apis-api/) — The `Api` aggregate root — what APIs are registered for this deployment, addressable by the loose `(vendor, name, version)` tuple. Every successful import…
- [Jentic Audit API](https://apis.io/apis/jentic/jentic-audit-api/) — Append-only administrative audit trail — who did what, when. Distinct from `Executions` (brokered upstream calls); this records control-plane mutations.
- [Jentic Catalog API](https://apis.io/apis/jentic/jentic-catalog-api/) — The public API **catalog** — a registry-side browse/preview/import surface over the Jentic public-APIs GitHub manifest. Powers the Discover experience: list…
- [Jentic Configuration API](https://apis.io/apis/jentic/jentic-configuration-api/) — Runtime, DB-backed platform configuration. Lets an operator set, read, and list configuration that previously required hand-editing backend YAML and…
- [Jentic Credentials API](https://apis.io/apis/jentic/jentic-credentials-api/) — Part of the **Core / Access** bounded context — the authoritative record of "who can call what, with which secret". A `Credential` is the auth secret +…
- [Jentic Discovery API](https://apis.io/apis/jentic/jentic-discovery-api/) — Unauthenticated metadata discovery — the JWKS document and OAuth authorization server metadata under `/.well-known/*`.
- [Jentic Events API](https://apis.io/apis/jentic/jentic-events-api/) — Curated, severity-tagged event stream surfaced to dashboards and operators. Each event is either **informational** (no action required, e.g.…
- [Jentic Executions API](https://apis.io/apis/jentic/jentic-executions-api/) — Append-only audit log of every Broker call (sync or async) — timing, status, trace IDs, and the upstream API reference (`vendor:name:version`). Bodies are…
- [Jentic Identity API](https://apis.io/apis/jentic/jentic-identity-api/) — Identity introspection for the calling principal (human, agent, or service account) — `GET /me` returns the resolved subject, scopes, and permissions behind…
- [Jentic Inspect API](https://apis.io/apis/jentic/jentic-inspect-api/) — Resolve a single registered operation to its full structural detail — parameters, response schema, security scheme, server URL. Heavier than `Lookup` (which…
- [Jentic Jobs API](https://apis.io/apis/jentic/jentic-jobs-api/) — In-flight async-job tracker for both Registry import jobs and Broker async-execution jobs — one uniform `Job` shape keyed by `kind`. Lifecycle only —…
- [Jentic MCP API](https://apis.io/apis/jentic/jentic-mcp-api/) — MCP (Model Context Protocol) transport reporting. The `jentic mcp` stdio server terminates all MCP protocol traffic locally; the control plane only sees…
- [Jentic Monitoring API](https://apis.io/apis/jentic/jentic-monitoring-api/) — Dashboard-oriented aggregation endpoints — execution volume, success/failure ratios, and top operations over a bounded time window. Results are cached…
- [Jentic Notes API](https://apis.io/apis/jentic/jentic-notes-api/) — Free-form annotations attached to registry resources — an `Api`, an `ApiRevision`, a registered `operation_id`, an `ExecutionRecord`, or a `Credential`.…
- [Jentic OAuth API](https://apis.io/apis/jentic/jentic-oauth-api/) — OAuth 2.0 / OIDC endpoints exposed by the platform authorization server — the authorize, token, introspection, revocation, and assertion-mint endpoints plus…
- [Jentic OAuth Clients API](https://apis.io/apis/jentic/jentic-oauth-clients-api/) — Admin-managed registry of third-party OAuth clients (confidential, secret-bearing). Registered clients integrate with Jentic One via the standard…
- [Jentic Overlays API](https://apis.io/apis/jentic/jentic-overlays-api/) — OpenAPI Overlay 1.0 (`https://spec.openapis.org/overlay/v1.0.0`) documents that correct an imported spec without rewriting it. Overlays capture wrong…
- [Jentic Permissions API](https://apis.io/apis/jentic/jentic-permissions-api/) — Part of the **Admin / Audit** bounded context — the catalogue of grantable permission strings. Permissions are namespaced `resource:action` strings…
- [Jentic Service Accounts API](https://apis.io/apis/jentic/jentic-service-accounts-api/) — Machine principals for non-interactive integrations — lifecycle (create, list, read, approve / deny, enable / disable, archive) mirroring the agent surface.
- [Jentic System API](https://apis.io/apis/jentic/jentic-system-api/) — Operational endpoints for service health and platform tooling. Not part of any bounded context — surfaced here so orchestrators and load balancers have a…
- [Jentic Toolkit Credentials API](https://apis.io/apis/jentic/jentic-toolkit-credentials-api/) — Sub-resource of **Toolkits** (Core / Access bounded context). A toolkit doesn't own credentials directly — it **binds** to credentials that already exist in…
- [Jentic Toolkit Keys API](https://apis.io/apis/jentic/jentic-toolkit-keys-api/) — Sub-resource of **Toolkits** (Core / Access bounded context). A toolkit can hold many API keys at once — different agents, machines, or environments…
- [Jentic Toolkit Permissions API](https://apis.io/apis/jentic/jentic-toolkit-permissions-api/) — Sub-resource of **Toolkits** (Core / Access bounded context). The fine-grained PBAC tier — per-`(toolkit, credential)` allow / deny / require-approval rules…
- [Jentic Toolkits API](https://apis.io/apis/jentic/jentic-toolkits-api/) — Part of the **Core / Access** bounded context — a `Toolkit` is a scoped bundle of credentials and permissions issued to an agent or service. This tag covers…
- [Jentic Users API](https://apis.io/apis/jentic/jentic-users-api/) — Part of the **Admin / Audit** bounded context — the human roster of the organisation. One organisation, many users; admin surfaces here cover create / list…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [jentic](https://apis.io/servers/jentic/jentic/)

#### Agent skills (3)

Agent skills built on the API.

- [jentic](https://apis.io/agent-skills/jentic/jentic/)
- [jentic-v1](https://apis.io/agent-skills/jentic/jentic-v1/)
- [jentic-workflows](https://apis.io/agent-skills/jentic/jentic-workflows/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Jentic Agentic Access](https://apis.io/agentic-access/jentic/jentic-agentic-access/)

#### JSON Schema (109)

The data models the API reads and writes.

- [AccessRequestFileRequest](https://apis.io/schemas/jentic/jentic-access-request-file-request/)
- [AccessRequestListResponse](https://apis.io/schemas/jentic/jentic-access-request-list-response/)
- [AccessRequestResponse](https://apis.io/schemas/jentic/jentic-access-request-response/)
- [ActorListResponse](https://apis.io/schemas/jentic/jentic-actor-list-response/)
- [Jentic Agent](https://apis.io/schemas/jentic/jentic-agent/)
- [AgentCreateRequest](https://apis.io/schemas/jentic/jentic-agent-create-request/)
- [AgentPatchRequest](https://apis.io/schemas/jentic/jentic-agent-patch-request/)
- [AgentResponse](https://apis.io/schemas/jentic/jentic-agent-response/)
- [AmendRequest](https://apis.io/schemas/jentic/jentic-amend-request/)
- [ApiImportRequest](https://apis.io/schemas/jentic/jentic-api-import-request/)
- [ApiImportResponse](https://apis.io/schemas/jentic/jentic-api-import-response/)
- [ApiKeyCreateRequest](https://apis.io/schemas/jentic/jentic-api-key-create-request/)
- [ApiKeyInfoResponse](https://apis.io/schemas/jentic/jentic-api-key-info-response/)
- [ApiKeyUpdateRequest](https://apis.io/schemas/jentic/jentic-api-key-update-request/)
- [ApiListResponse](https://apis.io/schemas/jentic/jentic-api-list-response/)
- [ApiResponse](https://apis.io/schemas/jentic/jentic-api-response/)
- [ApiUpdateRequest](https://apis.io/schemas/jentic/jentic-api-update-request/)
- [AuditListResponse](https://apis.io/schemas/jentic/jentic-audit-list-response/)
- [AuditResponse](https://apis.io/schemas/jentic/jentic-audit-response/)
- [CatalogEntryResponse](https://apis.io/schemas/jentic/jentic-catalog-entry-response/)
- [CatalogListResponse](https://apis.io/schemas/jentic/jentic-catalog-list-response/)
- [CatalogRefreshResponse](https://apis.io/schemas/jentic/jentic-catalog-refresh-response/)
- [CatalogSnoozeRequest](https://apis.io/schemas/jentic/jentic-catalog-snooze-request/)
- [CreateAdminRequest](https://apis.io/schemas/jentic/jentic-create-admin-request/)
- [CredentialRedactedResponse](https://apis.io/schemas/jentic/jentic-credential-redacted-response/)
- …and 84 more published on APIs.io

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [Jentic Operation Structure](https://apis.io/json-structure/jentic/jentic-operation-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Jentic Context](https://apis.io/jsonld/jentic/jentic-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Jentic Vocabulary](https://apis.io/vocabularies/jentic/jentic-vocabulary/)

#### Examples (5)

Example requests and responses.

- [Jentic Execute Example](https://apis.io/examples/jentic/jentic-execute-example/)
- [Jentic Load Example](https://apis.io/examples/jentic/jentic-load-example/)
- [Jentic Register Example](https://apis.io/examples/jentic/jentic-register-example/)
- [Jentic Search Example](https://apis.io/examples/jentic/jentic-search-example/)
- [Jentic Workflow Execute Example](https://apis.io/examples/jentic/jentic-workflow-execute-example/)

#### Collections (7)

Postman and Open Collection request collections.

- [Jentic API](https://apis.io/collections/jentic/open-jentic/)
- [Jentic Authentication API](https://apis.io/collections/jentic/open-jentic-authentication-api/)
- [Jentic Authentication Execution API](https://apis.io/collections/jentic/open-jentic-execution-api/)
- [Jentic Authentication Search API](https://apis.io/collections/jentic/open-jentic-search-api/)
- [Jentic Authentication API](https://apis.io/collections/jentic/postman-jentic-authentication-api/)
- [Jentic Authentication Execution API](https://apis.io/collections/jentic/postman-jentic-execution-api/)
- [Jentic Authentication Search API](https://apis.io/collections/jentic/postman-jentic-search-api/)

#### Overlays (32)

OpenAPI overlays, including conversational phrasing for each operation.

- [Jentic Access Requests Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-access-requests-api-phrasing-overlay/)
- [Jentic Actors Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-actors-api-phrasing-overlay/)
- [Jentic Agent Registration Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-agent-registration-api-phrasing-overlay/)
- [Jentic Agents Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-agents-api-phrasing-overlay/)
- [Jentic Api Operations Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-api-operations-api-phrasing-overlay/)
- [Jentic Api Spec Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-api-spec-api-phrasing-overlay/)
- [Jentic Apis Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-apis-api-phrasing-overlay/)
- [Jentic Audit Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-audit-api-phrasing-overlay/)
- [Jentic Catalog Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-catalog-api-phrasing-overlay/)
- [Jentic Configuration Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-configuration-api-phrasing-overlay/)
- [Jentic Credentials Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-credentials-api-phrasing-overlay/)
- [Jentic Discovery Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-discovery-api-phrasing-overlay/)
- [Jentic Events Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-events-api-phrasing-overlay/)
- [Jentic Executions Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-executions-api-phrasing-overlay/)
- [Jentic Identity Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-identity-api-phrasing-overlay/)
- [Jentic Inspect Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-inspect-api-phrasing-overlay/)
- [Jentic Jobs Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-jobs-api-phrasing-overlay/)
- [Jentic Mcp Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-mcp-api-phrasing-overlay/)
- [Jentic Monitoring Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-monitoring-api-phrasing-overlay/)
- [Jentic Notes Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-notes-api-phrasing-overlay/)
- [Jentic Oauth Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-oauth-api-phrasing-overlay/)
- [Jentic Oauth Clients Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-oauth-clients-api-phrasing-overlay/)
- [Jentic Overlays Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-overlays-api-phrasing-overlay/)
- [Jentic Permissions Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-permissions-api-phrasing-overlay/)
- [Jentic Search Api Phrasing Overlay](https://apis.io/overlays/jentic/jentic-search-api-phrasing-overlay/)
- …and 7 more published on APIs.io

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Jentic — jsonschema rules](https://apis.io/rules/jentic/jentic-jsonschema-spectral-rules/)
- [Jentic API Rules](https://apis.io/rules/jentic/jentic-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Jentic Authentication](https://apis.io/security/jentic/jentic-authentication/)
- [Jentic Domain Security](https://apis.io/security/jentic/jentic-domain-security/)
- [Jentic Trust Center](https://apis.io/security/jentic/jentic-trust-center/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Jentic Plans Pricing](https://apis.io/plans/jentic/jentic-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Jentic Rate Limits](https://apis.io/rate-limits/jentic/jentic-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Jentic Finops](https://apis.io/finops/jentic/jentic-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://jentic.com/)
- [Documentation](https://docs.jentic.com/)
- [Pricing](https://jentic.com/pricing)
- [Support](https://docs.jentic.com/community/support/)
- [Blog](https://jentic.com/blog)
- [Security](https://docs.jentic.com/community/security/)
- [Compliance](https://jentic.com/trust)
- [Terms of service](https://jentic.com/terms)
- [Privacy policy](https://jentic.com/privacy)
- [GitHub](https://github.com/jentic)

## API Evangelist rating

**Kin Score 62.8** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 68.3 |
| Contract quality | 85.6 |
| Contract governance | 27.3 |
| Operational transparency | 21.4 |
| Developer ergonomics | 62.4 |
| Access clarity | 76.6 |

**Agent readiness 45.0** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | verified |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | full |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 24.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/jentic/](https://apis.io/providers/jentic/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Jentic: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/jentic/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
