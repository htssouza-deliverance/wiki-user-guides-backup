<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 86c48ec3-02e8-443e-b914-ae9a4dca67de
Slug: 08-understanding-ai-costs
Status: ARCHIVED
Version: 3 (2026-07-03T16:08:34.553Z) by Alex Smith
Backed up: BASE-470
-->

# 08 — Understanding AI Costs: How Every Penny Is Tracked

> **Who this is for:** admins, FinOps owners, and anyone who has to answer "what is this AI actually costing us?" **What you'll learn:** where cost numbers come from, why there are two different numbers, and the traps that make costs read as £0.

## The idea in one paragraph

Every single model call the platform makes — a chat reply, each step of an agent run, a quality-judge scoring, an optimise-loop iteration — records exactly how many tokens it consumed, and is priced *at the moment it's recorded* against per-model rates that admins configure. Any cost figure anywhere in the platform (a live run total, a budget dashboard, a spend report) is just a sum over those priced records. There is no estimation layer in reporting: it's measured usage × configured rates, every time.

## The two numbers people confuse

- **Actual cost** — computed from tokens a call *really used*, after it returns. This is what every report, run total, and budget uses.
- **Estimated cost** — computed by the SmartRouter *before* a call, from predicted tokens, purely to inform the routing decision (Doc 04). Same arithmetic, different purpose. It is never shown as a run cost.

If a number seems to disagree with itself, check which of these you're looking at.

## How a cost is calculated

Per call: `(input tokens ÷ 1,000 × input rate) + (output tokens ÷ 1,000 × output rate)`.

Worked example: 5,000 input tokens at $0.003/1k plus 1,000 output tokens at $0.015/1k = $0.015 + $0.015 = **$0.03**. A feature's total (say, an optimisation run showing a live $0.08) is the sum of every call belonging to it — drafts, judge calls, improver calls, all of it.

## What admins must maintain

Rates live in the model-management screen, per model: cost per 1,000 input tokens and per 1,000 output tokens. **The platform's cost accuracy is exactly as good as these rates.** Set them when you register a provider; revisit them when providers reprice.

## Troubleshooting: when costs read as zero

- **One model shows $0.00 everywhere** → that model has no rate configured. Its calls record tokens but stay unpriced, and totals silently under-count. Fix: add rates.
- **The whole platform shows $0.00 after a database change** → the pricing mechanism itself is failing quietly (cost recording deliberately never blocks or errors a user request, so breakage is invisible at the surface). This is a known failure signature — escalate to engineering rather than trusting the zeros.

## How this connects to budgets

These priced records are what spend caps and budgets (Doc 05) enforce against: caps at user, group, pool, or deployment level; a hard per-run ceiling so a single agent run can't blow a limit; and separate budgeting for quality-judge spend, since auto-eval scores every completed run and each rubric is a separate billed call.

---

*Sources: Inference Cost Tracking wiki page; Smart Router wiki page; Evals wiki page; appinfo §2.12; OSA-25/27/299 (Done).*
