# Adaptyv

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

Adaptyv builds an automated laboratory platform that generates high‑quality experimental data for AI‑driven protein design. Their service delivers rapid protein‑engineering cycles—producing data in as little as three days with Adaptyv Prime—enabling researchers to iterate quickly and accelerate biotech breakthroughs. The platform offers clean, reproducible data, comprehensive APIs, and a secure cloud environment for scalable experiments.

**Areas:** Company · Biotechnology · AI · ProteinDesign · Automation

## Adaptyv on APIs.io

Everything profiled for Adaptyv is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/adaptyv/](https://apis.io/providers/adaptyv/)** — or go straight to one of the APIs or properties below.

### APIs (12)

- [Adaptyv Experiments API](https://apis.io/apis/adaptyv/adaptyv-experiments-api/) — Experiments are the core resource for submitting protein sequences to Adaptyv's characterization services. ## Lifecycle Experiments progress through these…
- [Adaptyv Feedback API](https://apis.io/apis/adaptyv/adaptyv-feedback-api/) — Use this endpoint to give us feedback, report bugs that are not already caught by our observability or request features (or have your agents do it).
- [Adaptyv Info API](https://apis.io/apis/adaptyv/adaptyv-info-api/) — Programmatic discovery and health probes. Anonymous-eligible liveness and database connectivity probes; admin-only assay-type catalog (internal builds).
- [Adaptyv Invoices API](https://apis.io/apis/adaptyv/adaptyv-invoices-api/) — Invoice listing for organization billing history. Read-only access to invoices generated from accepted Stripe quotes, mirrored locally with org context,…
- [Adaptyv Quotes API](https://apis.io/apis/adaptyv/adaptyv-quotes-api/) — Stripe quote lifecycle: list, retrieve, confirm, and reject quotes for experiment pricing.
- [Adaptyv Results API](https://apis.io/apis/adaptyv/adaptyv-results-api/) — Results contain the characterization data from completed experiments. ## Result Availability Results appear when an experiment reaches the **Done** status.…
- [Adaptyv Sequences API](https://apis.io/apis/adaptyv/adaptyv-sequences-api/) — Sequences provide read-only access to protein sequences submitted across experiments. ## Sequence Format Sequences are amino acid strings in standard…
- [Adaptyv Targets API](https://apis.io/apis/adaptyv/adaptyv-targets-api/) — Targets represent the molecules your samples will be tested against in binding experiments (affinity and screening). ## Target Catalog Adaptyv maintains a…
- [Adaptyv Tokens API](https://apis.io/apis/adaptyv/adaptyv-tokens-api/) — Create restricted versions of your API token for delegation to team members or automated systems. ## Token Attenuation Attenuation **reduces** the…
- [Adaptyv Updates API](https://apis.io/apis/adaptyv/adaptyv-updates-api/) — Real-time feed of experiment status changes, progress notifications, and operational alerts. Supports cursor-based pagination for efficient polling.
- [Adaptyv Webhooks API](https://apis.io/apis/adaptyv/adaptyv-webhooks-api/) — Register an HTTPS endpoint that receives signed push notifications for the experiments in your organization that have not registered a webhook of their own.…
- [Adaptyv Whoami API](https://apis.io/apis/adaptyv/adaptyv-whoami-api/) — Identify yourself: the organizations your token can access (with the active one marked), your user id, the permissions your token grants, and its expiry.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Adaptyv Agentic Access](https://apis.io/agentic-access/adaptyv/adaptyv-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [CreateExpRequest](https://apis.io/schemas/adaptyv/adaptyv-create-exp-request/)
- [ExpInfo](https://apis.io/schemas/adaptyv/adaptyv-exp-info/)
- [ModifyExpRequest](https://apis.io/schemas/adaptyv/adaptyv-modify-exp-request/)
- [PayInvoiceResponse](https://apis.io/schemas/adaptyv/adaptyv-pay-invoice-response/)
- [QuoteInfo](https://apis.io/schemas/adaptyv/adaptyv-quote-info/)
- [TargetDetails](https://apis.io/schemas/adaptyv/adaptyv-target-details/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Adaptyv Context](https://apis.io/jsonld/adaptyv/adaptyv-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Adaptyv API Rules](https://apis.io/rules/adaptyv/adaptyv-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Adaptyv Authentication](https://apis.io/security/adaptyv/adaptyv-authentication/)
- [Adaptyv Domain Security](https://apis.io/security/adaptyv/adaptyv-domain-security/)
- [Adaptyv Vulnerability Disclosure](https://apis.io/security/adaptyv/adaptyv-vulnerability-disclosure/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.adaptyvbio.com/)
- [Documentation](https://docs.adaptyvbio.com/)
- [Getting started](https://docs.adaptyvbio.com/docs/getting-started/introduction)
- [API reference](https://docs.adaptyvbio.com/api-reference/api-introduction)
- [Blog](https://www.adaptyvbio.com/blog)
- [Terms of service](https://www.adaptyvbio.com/terms)
- [Privacy policy](https://www.adaptyvbio.com/privacy)
- [GitHub](https://github.com/adaptyvbio)

## API Evangelist rating

**Kin Score 54.0** — developing · rubric 0.32.0 · scored 2026-12-07

| Facet | Score |
|---|---|
| Discoverability | 85.7 |
| Contract quality | 69.6 |
| Contract governance | 79.1 |
| Operational transparency | 14.3 |
| Developer ergonomics | 56.4 |
| Access clarity | 17.0 |

**Agent readiness 45.2** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | unknown |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |

**Regulatory alignment 28.2** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/adaptyv/](https://apis.io/providers/adaptyv/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Adaptyv: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/adaptyv/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
