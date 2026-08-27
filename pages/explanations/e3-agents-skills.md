<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 1c52cd20-c119-4fbd-baf3-53ed136a9f04
Slug: 03-agents-skills
Status: PUBLISHED
Version: 4 (2026-07-03T16:56:53.802Z) by Alex Smith
Backed up: BASE-470
-->

## Agents: AI that does work, under control

An **agent** is a configured AI assistant built for a job, not just a chat window. Each agent has a system prompt (its standing instructions), a persona and tone, a list of tools it may use, knowledge sources it's scoped to, optional per-agent memory, and — the part that makes this enterprise-grade — two control dials:

- **Autonomy level** — how independently it acts, on a spectrum: *advisory* (suggests only) → *human-in-the-loop* (pauses for approval at key steps) → *on-loop* (a human monitors and can intervene) → *autonomous*.
- **Risk level** — *low / medium / high / critical* — which can gate the agent behind mandatory human approval regardless of its autonomy setting.

When an agent runs, its steps stream live so you can watch it work: which tool it called, what it retrieved, what it decided. A human can **approve or reject mid-run**, and anyone with the right permission can hit **interrupt** — an immediate stop button designed to satisfy the EU AI Act's Article 14 human-oversight requirement. Every run and every step is stored in the audit trail.

Agents can also **delegate**: a supervisor agent can spawn worker sub-agents for parts of a task (with depth and token budgets so a hierarchy can't run away), and their combined run is stored as a tree.

In chat, choosing "Use this agent" opens a conversation **pinned** to that agent — the model picker locks to the agent's configuration, the pin survives closing and reopening the conversation, and unpinning drops you back to the regular default model **[Post-1.2: OSA-307/308/341/354]**. Opening an agent's card first shows what you're dealing with: its type (human-in-the-loop vs automated), role, overview, tone, connector access, system prompt, and provenance.

### Agents can act, not just read

Beyond reading knowledge, agents can execute **Actions** — outbound operations on other systems (create a Jira ticket, update a Salesforce record, post a message, call any configured HTTP/REST endpoint). Action credentials are encrypted at rest, each action can require approval, and every execution is audited. Since v1.6 **[Post-1.2]**, agents can also call runtime connector tools mid-run (live Outlook/Slack/Teams/Elasticsearch operations), with tool arguments scanned by the input guardrails first — and that guard **fails closed**: if the safety check itself errors, the tool call is blocked rather than waved through.

### The RFP Responder: a worked example of a governed agent swarm

The flagship specialist workload is the RFP Responder — a **swarm** of cooperating agents that answers Request-for-Proposal documents: a Solution Architect drafts, a Validator adversarially reviews the draft and produces a punch list, a Chief-of-Staff orchestrates the loop, and a HITL Coordinator surfaces questions humans need to answer. If the Validator's confidence is low, the output is marked *draft* rather than *completed* — the system is honest about its own uncertainty. It includes a real-time collaborative editor for teams to finish the response together. It's an optional module: licence-entitled and off by default, so it only appears for customers who've bought it.

## Skills: repeatable work as a form

A **skill** is a templated workflow — lighter than an agent, heavier than a prompt. A skill defines a typed input form (e.g. company name, primary domain, primary competitor for an account-research skill), a prompt template that consumes those inputs, an execution mode (straight prompt, or delegating to an agent), and an **output format**: markdown, PDF, PowerPoint, Word, or branded HTML. Twenty built-in skills ship with the platform and refresh on every deploy.

The output side is a real differentiator for document-heavy work: the skill renderer produces finished, branded artifacts — and as of recent releases it honours the deployment's uploaded logo and accent colour, with polished tables, fonts and heading hierarchy **[Post-1.2]**. In the white-label edition, that means AI-generated deliverables come out in the partner's or end customer's brand automatically.

Skills also now inject their own system prompt and citations, and store their artifacts **[Post-1.2, "Cluster K"]**. Roadmap (open tickets, not shipped): skills as pre-chat intake forms feeding an agent run (OSA-319), cloning skills (OSA-393), per-skill render templates (OSA-402, in progress), and team-based visibility for agents/skills/knowledge bases (OSA-385, in review).

## What to check before promising

- Agent building today is **form-based configuration**, not a visual drag-and-drop canvas — the visual builder is the roadmap's top priority (Feature Comparison V4 §8), and a consolidated flow-builder UI component already shipped as groundwork **[Post-1.2: OSA-342]**. Don't demo-promise a canvas yet.
- Template breadth is small (see Doc 01). Lead with governance-per-agent, not library size.
- Multi-step *pipelines* with conditional branching (Writer/Glean style) are not the current model — an agent plans and uses tools within a run, and supervisors delegate, but there's no user-authored branching pipeline yet. **[Confirm before contradicting a prospect's assumption]**

---

*Sources: appinfo §2.3–2.4, §2.6, §2.10 (v1.2.0); v1.6.0 release notes; OSA-289, 300, 307–309, 319, 334, 341–342, 353–354, 385, 393, 402; Feature Comparison V4.*
