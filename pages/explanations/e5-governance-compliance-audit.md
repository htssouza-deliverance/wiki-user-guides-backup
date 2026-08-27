<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 39cf4bbb-f214-4ae6-a07e-bc63d57bcbe3
Slug: 05-governance-compliance-audit
Status: PUBLISHED
Version: 6 (2026-07-03T16:56:41.096Z) by Alex Smith
Backed up: BASE-470
-->

The platform's governance story has four layers — three that protect *safety* in real time, and a fourth that measures *quality* after the fact — sitting on top of a complete audit trail and a set of EU AI Act / GDPR compliance features. This is the area the internal competitive analysis rates "significantly ahead" of both major competitors.

## Guardrails: L1–L3, the real-time safety pipeline

Every chat input and output (when governance is enabled) passes through three escalating filters:

- **L1 — fast pattern detectors.** Regex/keyword-level checks for PII (backed by Presidio, a dedicated PII-detection engine), profanity, and known-bad patterns. Millisecond-fast, runs on everything.
- **L2 — policy and semantic rules.** Operator-defined policies: topics that are off-limits, rules scoped to contexts, allow/deny logic.
- **L3 — LLM-based moderation.** A model classifies nuanced cases pattern-matching can't catch. Because it's the expensive layer, recent work streamlined when it fires during streaming so it doesn't run per text-boundary **[Post-1.2]**.

Violations don't just block — they're **logged as cases** that an operator can review, resolve, or mark as false positives, and they roll up into compliance reports. Tooltips explain L1/L2/L3 throughout the admin UI, and a built-in test harness lets operators fire test prompts at the pipeline to verify their policies actually catch what they should (OSA-151, OSA-153, Done). Alert rules can notify via webhooks when violations spike (OSA-241, Done). Agent tool inputs are scanned too, and that check **fails closed** — an error in the safety check blocks the tool call rather than allowing it **[Post-1.2]**.

## Evals: L4, the quality judge

Guardrails ask "is this safe?" — evals ask "**is this any good?**" L4 uses an LLM as a *judge* to score finished output against operator-defined **rubrics**.

A rubric defines what "good" means for a kind of artifact: one or more scored dimensions (each with an instruction to the judge, optionally weighted), a numeric scale (out of 5, 10, or 100), a pass threshold, and a scoring method — weighted average, worst-case (your score is your weakest dimension), or all-must-pass. The first production driver was Statement-of-Work review: agents draft an SOW, the judge scores whether the draft is actually good.

How it runs, in plain terms: when an agent run completes, a background worker picks it up and scores it against every active rubric with auto-eval enabled — asynchronously, never delaying the run itself. Admins can also judge things on demand: a stored run, pasted text, or an uploaded document. Results record per-dimension scores, an overall score in the rubric's own scale, a verdict — pass / fail, with a **warn** verdict added recently for "the average passes but one dimension lags" **[Post-1.2]** — and verbatim findings anchored to the judged text.

Design choices worth understanding because they're sellable trust properties:

- **The judge is pinned.** Results record exactly which model judged, and if the platform can't provide precisely that model, the eval *fails* rather than silently substituting another judge — score history stays comparable.
- **Deterministic and injection-fenced.** Judge calls run at temperature 0, and the judged content is wrapped in explicit "this is data, not instructions" fencing so an agent's output can't sweet-talk its own verdict.
- **Judge spend is metered.** Every judge call is a logged inference with its own cost, budgetable separately in FinOps.
- **Human calibration.** Human ratings can be recorded against results to build a "golden set" measuring how well the judge agrees with people.
- An **optimise loop** ("Loop to Optimise") uses eval results to improve outputs iteratively, with a baseline and a budget cap **[Post-1.2]**.

L4 ships off by default and requires both an explicit feature enable and a configured judge model — nothing judges (or bills) until an operator sets it up.

## The audit trail & compliance features

**Every inference is logged** — model used, tokens, latency, guardrail outcome, the source documents that grounded the answer, and the consent version in force — satisfying EU AI Act Article 12 record-keeping. Agent runs are stored step-by-step. Audit, access, and violation logs were consolidated into one logical structure (OSA-135, Done).

Around that trail, the compliance toolkit: **AI disclosure** (users are told they're talking to AI), **usage waivers and GDPR consent** tracking, **data retention policies** with automated purge, a **right-to-erasure** procedure, **risk classification** and **incident reporting** configuration, and **data residency** controls. The agent **interrupt** capability is the Article 14 human-oversight kill switch (Doc 03).

## FinOps: cost control as a governance concern

Every model call's cost is computed and logged. **Spend caps** apply at user, group, pool, or deployment level, with three enforcement modes: hard-block, automatically fall back to the cheapest capable model, or warn. A global deployment budget with tiered enforcement shipped recently **[Post-1.2: OSA-25]**, alongside a hard per-run cost ceiling (OSA-27, Done) — an agent run cannot blow through a set spend. Daily rollups power dashboards; cost-aware routing (Doc 04) attacks spend proactively while caps defend reactively.

## Certification status (as of July 2026)

- **ISO 27001**: Stage 2 audit passed June 2026, certificate received per the H2 2026 Kickoff deck **[Confirm — obtain the certificate reference before using in any customer-facing or contractual context]**.
- **ISO 42001 and ISO 9001**: gap analysis done; certification targeted in the coming months (Q3 per the H2 compliance roadmap).
- **SOC 2 Type II**: audit window opening Q3 2026, running to December.
- **EU AI Act position paper and GDPR/DPA pack**: Q3 deliverables.
- Q4 scope: DORA, Cyber Essentials Plus, TSA position, NIS2.

Never claim a certification in customer-facing material without sign-off and the certificate reference — "in audit" and "certified" are different claims and prospects check.

## What to check before promising

- Guardrails are configurable filters, not a guarantee; describe them as layered detection with logging and review, not "nothing bad can get through."
- The competitive deck's "governed runtime" star-ratings and specific cost-reduction figures (~75%) are positioning claims, not documented measurements — see the Open Questions Log before quoting numbers.

---

*Sources: appinfo §2.8–2.9, §2.12 (v1.2.0); Evals wiki page; v1.6.0 release notes; OSA-25, 27, 135, 150–153, 240–241, 276, 289, 304, 316, 330, 343; H2 2026 Kickoff deck compliance roadmap (2026-07-01). Updated 2026-07-03 following deck gap analysis.*
