# SmartHR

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

SmartHR is a leading Japanese cloud‑based Human Resources platform offering comprehensive SaaS solutions for employee management, payroll, labor compliance, and personnel data. Its multi‑tenant REST API allows secure access to crew (employee) records, department structures, employment types, business establishments, and customizable field templates, with webhook support for real‑time change notifications. Each tenant operates under its own subdomain (https://{tenant}.smarthr.jp/api) using Bearer token authentication, providing a robust, scalable foundation for modern HR operations across Japan.

**Areas:** Human Resources · HRIS · Labor Management · Payroll · Japan · Employees · Personnel · Onboarding · Software-as-a-Service

## SmartHR on APIs.io

Everything profiled for SmartHR is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/smarthr/](https://apis.io/providers/smarthr/)** — or go straight to one of the APIs or properties below.

### APIs (7)

- [SmartHR Business Establishments API](https://apis.io/apis/smarthr/smarthr-business-establishments-api/) — Business establishments (jigyosho) registered for the tenant.
- [SmartHR Crews API](https://apis.io/apis/smarthr/smarthr-crews-api/) — Employee ("crew") records - the core personnel objects in SmartHR.
- [SmartHR Custom Field Templates API](https://apis.io/apis/smarthr/smarthr-custom-field-templates-api/) — Templates defining custom fields attached to crew records.
- [SmartHR Departments API](https://apis.io/apis/smarthr/smarthr-departments-api/) — Organizational departments that crews belong to.
- [SmartHR Employment Types API](https://apis.io/apis/smarthr/smarthr-employment-types-api/) — Employment type master data (full-time, part-time, contract, etc.).
- [SmartHR Webhooks API](https://apis.io/apis/smarthr/smarthr-webhooks-api/) — Webhook subscriptions that notify external systems of changes.
- [SmartHR カスタム家族項目テンプレート API](https://apis.io/apis/smarthr/smarthr-default-api/) — カスタム家族項目テンプレートを操作します

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Kufu Smarthr Webhooks](https://apis.io/asyncapis/smarthr/kufu-smarthr-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [SmartHR Agentic Access](https://apis.io/agentic-access/smarthr/smarthr-agentic-access/)

#### JSON Schema (16)

The data models the API reads and writes.

- [BizEstablishment](https://apis.io/schemas/smarthr/smarthr-biz-establishment/)
- [Crew](https://apis.io/schemas/smarthr/smarthr-crew/)
- [CrewCustomFieldTemplate](https://apis.io/schemas/smarthr/smarthr-crew-custom-field-template/)
- [CrewCustomFieldTemplateInput](https://apis.io/schemas/smarthr/smarthr-crew-custom-field-template-input/)
- [CrewInput](https://apis.io/schemas/smarthr/smarthr-crew-input/)
- [Department](https://apis.io/schemas/smarthr/smarthr-department/)
- [DepartmentInput](https://apis.io/schemas/smarthr/smarthr-department-input/)
- [Dependent](https://apis.io/schemas/smarthr/smarthr-dependent/)
- [EmploymentType](https://apis.io/schemas/smarthr/smarthr-employment-type/)
- [EmploymentTypeInput](https://apis.io/schemas/smarthr/smarthr-employment-type-input/)
- [patchV1CrewsId](https://apis.io/schemas/smarthr/smarthr-patch-v1-crews-id/)
- [postV1Crews](https://apis.io/schemas/smarthr/smarthr-post-v1-crews/)
- [putV1CrewsId](https://apis.io/schemas/smarthr/smarthr-put-v1-crews-id/)
- [TaxWithholdingSlip](https://apis.io/schemas/smarthr/smarthr-tax-withholding-slip/)
- [Webhook](https://apis.io/schemas/smarthr/smarthr-webhook/)
- [WebhookInput](https://apis.io/schemas/smarthr/smarthr-webhook-input/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Smarthr Context](https://apis.io/jsonld/smarthr/smarthr-context/)

#### Collections (7)

Postman and Open Collection request collections.

- [SmartHR API](https://apis.io/collections/smarthr/open-smarthr/)
- [SmartHR Business Establishments API](https://apis.io/collections/smarthr/open-smarthr-business-establishments-api/)
- [SmartHR Business Establishments Crews API](https://apis.io/collections/smarthr/open-smarthr-crews-api/)
- [SmartHR Business Establishments Custom Field Templates API](https://apis.io/collections/smarthr/open-smarthr-custom-field-templates-api/)
- [SmartHR Business Establishments Departments API](https://apis.io/collections/smarthr/open-smarthr-departments-api/)
- [SmartHR Business Establishments Employment Types API](https://apis.io/collections/smarthr/open-smarthr-employment-types-api/)
- [SmartHR Business Establishments Webhooks API](https://apis.io/collections/smarthr/open-smarthr-webhooks-api/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [SmartHR Default Api Certification Overlay](https://apis.io/overlays/smarthr/smarthr-default-api-certification-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [SmartHR API Rules](https://apis.io/rules/smarthr/smarthr-rules/)

#### Security (5)

Authentication, trust centre, and vulnerability disclosure.

- [Kufu Authentication](https://apis.io/security/smarthr/kufu-authentication/)
- [SmartHR Authentication](https://apis.io/security/smarthr/smarthr-authentication/)
- [SmartHR Domain Security](https://apis.io/security/smarthr/smarthr-domain-security/)
- [SmartHR Trust Center](https://apis.io/security/smarthr/smarthr-trust-center/)
- [SmartHR Vulnerability Disclosure](https://apis.io/security/smarthr/smarthr-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [SmartHR Plans Pricing](https://apis.io/plans/smarthr/smarthr-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [SmartHR Rate Limits](https://apis.io/rate-limits/smarthr/smarthr-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [SmartHR Finops](https://apis.io/finops/smarthr/smarthr-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://smarthr.jp/)
- [Documentation](https://developer.smarthr.jp/)
- [Pricing](https://smarthr.jp/pricing/)
- [Support](https://support.smarthr.jp/ja/)
- [Security](https://smarthr.jp/about/security/)
- [Compliance](https://smarthr.jp/about/security/)
- [Terms of service](https://smarthr.jp/terms/)
- [GitHub](https://github.com/kufu)

## API Evangelist rating

**Kin Score 40.6** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 65.9 |
| Contract governance | 18.2 |
| Operational transparency | 33.3 |
| Developer ergonomics | 48.8 |
| Access clarity | 6.4 |

**Agent readiness 29.3** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | — |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 18.6** — Employment & Payroll

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/smarthr/](https://apis.io/providers/smarthr/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for SmartHR: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/smarthr/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
