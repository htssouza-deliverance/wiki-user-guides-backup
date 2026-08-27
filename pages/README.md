<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 49a6fc09-ed9a-4879-90b7-98eda78ab1d8
Slug: platform-explained-overview
Status: PUBLISHED
Version: 30 (2026-07-05T12:20:44.592Z) by Alex Smith
Backed up: BASE-470
-->

**Version 2026-07-05 (rev 8 — status column corrected to reflect that all series pages are Published; MCP coverage added to E6).**

This documentation explains exactly how the platform operates today, in plain language, for the people who use it. It follows the **Diátaxis framework**, which separates documentation into four modes because a reader learning, doing, understanding, and looking-up needs four different kinds of page. Every page here belongs to **exactly one** mode, states its mode in its banner, and lives under the matching section:

- **Tutorials (T)** — *learning by doing.* Follow-along walkthroughs for your first time. Read once, do once.
- **How-To Guides (H)** — *getting a task done.* One bounded task per page: goal, steps, pitfalls.
- **Explanations (E)** — *understanding.* How and why the platform works the way it does. Nothing to do; everything to understand.
- **Reference (R)** — *looking it up.* Facts, structured for fast retrieval: dashboard readings, release changes, limits, vocabulary.

The boundary rule that keeps pages honest: a tutorial or how-to that needs a concept **links to** the explanation rather than explaining; an explanation that implies a task **links to** the how-to rather than instructing; anything a reader would *consult repeatedly* lives in reference.

## Start here, by who you are

- **New user** → T1, then E2 when curious.
- **New admin** → T2 → H1 → H3 → R1.
- **Agent builder / quality owner** → E3 → H4 → H5.
- **Evaluator, security or compliance reviewer** → E1, E5, E6, E7, then R3 for the honest edges.
- **Everyone, monthly** → R2 (what's new).

## All pages

All pages in the series are written and Published. The four ARCHIVED entries below are superseded originals kept only for history — use their replacements.

| Code | Page | For | Status |
| --- | --- | --- | --- |
| **T** | **Tutorials — Learn by Doing** |  | section |
| T1 | Your First Day: Ask, Search, and Trust an Answer | everyone | Published |
| T2 | Your First Day as an Admin: Connect a Source End to End | admins | Published |
| **H** | **How-To Guides — Get a Task Done** |  | section |
| H1 | Connect a Company Knowledge Source | admins | Published |
| H2 | Link and Manage Your Personal Connections | everyone | Published |
| H3 | Tune How Documents Are Indexed | admins | Published |
| H4 | Put a Quality Gate on an Agent | admins / builders | Published |
| H5 | Optimise an Agent Automatically | admins / builders | Published |
| H6 | Keep AI Spend Visible and Controlled | admins / FinOps | Published |
| **E** | **Explanations — How the Platform Works** |  | section |
| E1 | Platform Overview & Editions | everyone | Published |
| E2 | Chat, Search & Knowledge | everyone | Published |
| E3 | Agents & Skills | everyone | Published |
| E4 | Models & Smart Routing | admins / evaluators | Published |
| E5 | Governance, Compliance & Audit | evaluators / admins | Published |
| E6 | Deployment, Security & Administration | evaluators / admins | Published |
| E7 | How Your Permissions and Data Stay Safe | everyone | Published |
| E8 | Reliability: What Happens When an AI Model Has Problems | everyone | Published |
| E9 | How AI Costs Are Calculated | admins / FinOps | Published |
| **R** | **Reference — Look It Up** |  | section |
| R1 | Dashboard Widget Reference | admins | Published |
| R2 | What's New: June 2026 Releases at a Glance | everyone | Published |
| R3 | Limits & Known Behaviours | everyone | Published |
| R4 | Glossary | everyone | Published |

Related, outside the series: the **Roadmap** page (what's current vs. coming — nothing outside its "Current" section may be described in the present tense anywhere in these guides) and the **Open Questions Log** (items pending engineering confirmation).

## Coverage — wiki-git folders → this series (extraction complete)

`architecture` → E2, E4, E5, E8, E9, H4, H5, R1 (Observability / Monitoring / Postgres HA are operator-internal, excluded) · `connectors` → H1, H2, H3, E7 (Migration = internal ops; **finding pending: the Security Model page's tenant-RLS description looks stale vs. v1.6.0**) · `deployment` → E1, E6 (per-cloud install guides are operator docs, excluded) · `security` → E7 (+ E5, E6) · `reference` → E1 + Roadmap (Feature Comparison V4 is internal competitive material, excluded; §3.3 fix pending) · `release` → R2 · `operations`, `local-development`, `adr`, `rfcs` → excluded, internal · `improvements`, `reviews`, `superpowers` → **not present in the wiki mirror; confirm sync scope** · `README.md` → this page.

**Feature-coverage audit (2026-07-05):** every appinfo feature (§1–2, §11) is now covered by the Explanation series. The one gap found — MCP / programmatic tool access (appinfo §8) — has been added to E6 under "Programmatic access & MCP integration."

## Sources & confidence

In order of authority: (1) the internal `appinfo` product reference (v1.2.0 snapshot, 2026-06-16); (2) the OS-Platform wiki collection — the synced mirror of the `os-platform-wiki` repo, all client-relevant pages extracted; (3) release notes v1.3.0–v1.6.0, read in full, plus the OSA board; (4) internal strategy decks, treated as claims to verify. Marks: **[Post-1.2]** = shipped after the snapshot; **[Confirm]** = verify with engineering before customer-facing use.

## Rules for anything customer-facing derived from these docs

Plain language, capability-level — no flag names, schema names, service names, ports, or file paths. Gated capabilities are "optional modules." No hard commitments (SLAs, certifications, exact-stack claims) without sign-off — "in audit" ≠ "certified." Present tense is earned: only what's documented as shipped is described as existing. Security internals stay internal.
