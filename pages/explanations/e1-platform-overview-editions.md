<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: dcd2dd9b-4685-4293-883b-5a73ff13d8b1
Slug: 01-platform-overview-editions
Status: PUBLISHED
Version: 8 (2026-07-03T16:57:04.010Z) by Alex Smith
Backed up: BASE-470
-->

## What Deliverance is

Deliverance is an **"Agentic OS for the enterprise"** — a self-hostable AI platform a company runs in its own environment. It connects to the company's own data sources and its own choice of AI model providers, and then lets employees chat, search, and run AI agents over that data — with enterprise controls built into every request: permissions, audit logging, content guardrails, quality scoring, cost control, and EU AI Act / GDPR compliance features.

Two design decisions define everything else:

**It's single-tenant.** One deployment serves one customer. There is no shared infrastructure between customers and no cross-tenant data. The customer's documents, conversations, and model API keys live inside their own deployment, in their own cloud account or data centre.

**It's model-agnostic.** The platform doesn't ship its own AI model. Instead, admins register whichever providers the customer already uses or prefers — Anthropic, OpenAI, Azure OpenAI, AWS Bedrock, Google (Gemini/Vertex), Mistral, Cohere, or self-hosted models via Ollama/vLLM and any OpenAI-compatible endpoint — and the platform's routing layer picks the right one per request (see Doc 04).

## What a user actually experiences

An employee logs into a branded web app and can:

- **Chat** with an AI that answers using the company's own connected documents, with citations back to the source files (Doc 02).
- **Search** across everything the company has connected — SharePoint, Google Drive, Slack, Confluence, Jira, Notion, GitHub, S3, Outlook, Microsoft Teams **[Post-1.2]**, crawled websites, uploaded files — seeing only what their permissions allow (Doc 02).
- **Use agents**: purpose-built AI assistants that do multi-step work — call tools, read knowledge bases, take real actions in other systems — with human approval gates where the risk warrants it (Doc 03).
- **Run skills**: templated, repeatable workflows (fill in a short form, get a finished branded document out) (Doc 03).

Meanwhile, admins get a full control plane: connector management, model and routing configuration with a live preview, guardrail policies, quality-eval rubrics, spend caps and budgets, audit and compliance reporting, branding, and user/role management (Docs 04–06).

## The two delivery editions

The same platform ships in two commercial shapes. The product is identical underneath; what differs is who fronts it and how it's branded.

### Direct edition ("Sell To")

Deliverance sells directly to the end customer. The deployment carries Deliverance branding (configurable), Deliverance handles the commercial relationship, and the customer's users know they're using Deliverance. The standard/generic offering and the named enterprise verticals sold directly both use this edition.

### White-label edition ("Sell Through")

A partner sells the platform to *their* customers under *their* brand.

**Important distinction — capability vs. sales motion.** The platform *capability* for white-labelling is shipped today; white-label as a *formal route to market* is listed as "NEXT" (not yet live) in the H2 2026 GTM plan, behind partner/channel-led, OEM co-sell, direct, and events motions. Describe the capability confidently; do not describe partner-branded selling as an established, operating motion yet. (See Doc 07 — Roadmap.)

The capability rests on two platform properties:

- **Single-tenant-per-deployment**: each end customer gets their own isolated install, so a partner can run one deployment per client with no data adjacency concerns. Per Feature Comparison V4, white-labelling is delivered via separate installs — there is no shared multi-tenant white-label plane. This is also called out there as a differentiator neither Writer nor Glean offers.
- **Deep branding controls**: the deployment's name, logo, and accent colours are configurable in settings, and — as of recent releases **[Post-1.2]** — generated document exports (PDF/Word/PowerPoint from skills and agents) honour the uploaded logo and accent colour too, so even artifacts the AI produces carry the partner's (or end customer's) brand, not Deliverance's.

Target sell-through verticals per current planning: Telco and Neocloud; the standard/generic offering is intended to be sold both ways.

**Licensing** underpins both editions: deployments are activated with signed licences carrying feature entitlements (e.g. the RFP Responder is a separately entitled module), expiry/renewal heartbeats, and support for fully air-gapped activation via file import — meaning even offline, sovereign environments can run licensed deployments (Doc 06).

## What makes it different (the honest version)

From the platform's own competitive analysis (Feature Comparison V4) — the genuine differentiators to lead with:

- **Governance enforced at runtime** — guardrails, audit, EU AI Act compliance metadata, and a human kill switch are built into the request path, not bolted-on reporting (Doc 05). The comparison doc rates this "significantly ahead" of both Writer and Glean.
- **Cost/complexity-aware LLM routing** — rated "significantly ahead"; competitors mostly let an admin pick one default model (Doc 04).
- **Single-tenant self-hosting and white-label capability** — rated a "unique differentiator" vs both major competitors.

And the honest gaps (do not oversell): no visual drag-and-drop agent flow builder yet (in roadmap as top priority), a small agent template library versus competitors' 30–100+ (expansion to a 48-agent catalogue is a September 2026 target — see Doc 07), and SSO/SCIM still maturing. These matter when a prospect asks "why not Writer/Glean" — the answer is governance, deployment freedom, and cost control, not template breadth.

---

*Sources: appinfo §1–2, §11 (v1.2.0 snapshot); Feature Comparison V4 (wiki); v1.6.0 release notes; OSA licensing epic (OSA-179–186, 260–262, 374–381, Done); H2 2026 Kickoff deck (routes-to-market slide, 2026-07-01). Updated 2026-07-03 following deck gap analysis.*
