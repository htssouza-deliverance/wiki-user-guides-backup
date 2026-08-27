<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: c17e52fe-4af2-4f2c-8d7d-8acb1092eb8d
Slug: 07-roadmap-modules-verticals-what-s-coming-h2-2026
Status: DRAFT
Version: 4 (2026-07-03T14:52:43.670Z) by Alex Smith
Backed up: BASE-470
-->

# 07 — Roadmap: Modules, Verticals & What's Coming (H2 2026)

Docs 01–06 describe what exists. This page exists to keep "what's coming" clearly separate — because internal decks and external collateral keep blurring the two. Everything below is sorted by its actual delivery status as of 2026-07-03, sourced to the H2 2026 Kickoff deck (1 July 2026), the OSA board, and v1.6.0 release notes. When something ships, move it to the relevant 01–06 doc and out of here.

## Current (shipped — recently moved out of "planned")

- **Microsoft Teams connector** — channel ingestion + chat runtime. Shipped in v1.6.0 (OSA-353, Done). Note: the H2 Kickoff roadmap slide still marks this as a target — the deck is behind the code here.
- **RFP Responder + agents + built-in skills** — live (see Docs 02–03). Skill count discrepancy: appinfo (v1.2.0) documents 20 built-in skills; the H2 deck claims 25 live. **[Confirm — count them in `packages/skills` when repo access is available]**
- **Hard per-run cost ceiling + global deployment budget** — shipped (OSA-27, OSA-25, Done); these are the real mechanisms behind "budget circuit-breakers at workflow level" in competitive material.

## In progress (Q3 — Jul/Aug/Sep 2026)

- **RFP OS** (Jul–Aug) — evolution of the RFP Responder into a fuller module. Per H2 deck roadmap; no dedicated OSA epic identified yet. **[Confirm scope]**
- **Core platform features GA + hardening complete** (target Sep) — Engineering KR: "6-layer OS at 99.9% uptime." Note: "6-layer OS" is not a term defined anywhere in the wiki or appinfo (governance layers L1–L4 are); definition tracked in the Open Questions Log.
- **Telemetry / Graph OS** (Sep build, Q4 GA) — the platform's `graph` database schema (entities/relationships) already exists marked "future," so groundwork is real; the module itself is roadmap.
- **Vertical packs + agent catalogue / eval expansion** — target: 48-agent catalogue across 11 domains (Sep+). Current shipped catalogue is 3 agents (RFP Response, Default Judge, Document Exporter). Any external material claiming a large agent library today is describing this roadmap item, not the present.
- **ISO 42001 Stage 1 → certification; ISO 9001; SOC 2 Type II window opens** — per H2 compliance roadmap. ISO 27001 Stage 2 reported passed in June 2026 with certificate received **[Confirm — certificate reference needed before customer-facing use]**.

## Planned (Q4 2026 and beyond)

- **Telemetry / Graph OS — GA** (Q4).
- **SLM routing with 30%+ inference cost reduction** — Engineering/AI Product KR. Cost-aware routing exists today (Doc 04); SLM-specific routing and the 30% measured figure are targets, not shipped capabilities.
- **White-label as a formal route to market** — the platform *capability* (per-deployment branding, branded document exports, single-tenant installs, licence entitlements) is shipped (Docs 01, 06); the *sales motion* is listed as "NEXT" in the H2 GTM plan. Don't describe partner-branded selling as an established motion yet.
- **NVIDIA OpenShell** — appears in competitive material as a sovereign GPU compute stack; the corresponding ticket (OSA-66 "Nvidia Openshell") is **Backlog, priority LOW**. DGX/HPE deployment support is real today; "OpenShell" as a named end-to-end offering is not shipped. Treat all competitive-deck claims about it as forward-looking.
- **Developer portal / SDK / CLI, governance-tier skill manifests, MCP library governance features** (data-classification propagation, per-connector PII masking, agent-level connector allowlists, credential-vault integration) — claimed as differentiators in competitive material; none are documented in the wiki, appinfo, or tickets as shipped. Tracked in the Open Questions Log pending a code check. The documented reality today: OpenAPI 3.1 spec + Swagger UI, and an MCP server exposing search/agents/connectors as tools.
- **DORA scoping, Cyber Essentials Plus, TSA position, NIS2 scoping** (Q4, compliance).

## Why this page exists

Three different "current agent/skill counts" were circulating in July 2026 materials (3 shipped / 25 skills claimed / "100+ agents, 150+ skills" in the competitive deck). The rule this page enforces: **anything not in the Current section above may not be described in the present tense in any derived material.** The wiki-marketing-collateral skill treats this page as the boundary between "is" and "will be."

---

*Sources: H2 2026 Kickoff deck (2026-07-01); Competitive Intelligence deck (June 2026); OSA-25, 27, 53, 66, 353; v1.6.0 release notes; appinfo v1.2.0 §2.4, §5.*
