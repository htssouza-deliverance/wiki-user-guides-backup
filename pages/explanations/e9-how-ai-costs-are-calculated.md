<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 45293dba-154c-4c04-bc87-38cf6fccbc26
Slug: e9-how-ai-costs-are-calculated
Status: PUBLISHED
Version: 3 (2026-07-03T16:56:11.433Z) by Alex Smith
Backed up: BASE-470
-->

> **Mode: Explanation** · **For:** anyone who has to answer "what is this AI actually costing us — and can I trust the number?" The admin tasks (rates, budgets, troubleshooting) live in **H6**; this page is the understanding.

## The idea in one paragraph

Every single model call the platform makes — a chat reply, each step of an agent run, a quality-judge scoring, an optimisation iteration — records exactly how many tokens it consumed, and is priced *at the moment it's recorded* against the per-model rates your admins configure. Any cost figure anywhere in the platform is just a sum over those priced records. There is no estimation layer in reporting: it's measured usage × configured rates, every time.

## The arithmetic

Per call: *(input tokens ÷ 1,000 × input rate) + (output tokens ÷ 1,000 × output rate)*.

Worked example: 5,000 input tokens at $0.003 per thousand, plus 1,000 output tokens at $0.015 per thousand → $0.015 + $0.015 = **$0.03**. A feature's total — say, an optimisation run showing a live $0.08 — is the sum of every call belonging to it: drafts, judge calls, improver calls, all of it.

## The two numbers people confuse

- **Actual cost** — computed from tokens a call *really used*, after it returns. Every report, run total, and budget uses this.
- **Estimated cost** — computed by the smart router *before* a call, from predicted tokens, purely to help choose which model should serve the request (E4). Same arithmetic, different purpose; it is never shown as a run cost.

If a number seems to disagree with itself, check which of these you're looking at.

## Why you can (and can't) trust the numbers

You *can* trust that nothing is sampled or approximated after the fact — every priced record reflects a real, measured call. You *can't* trust totals beyond the rates behind them: an unpriced model contributes zero, invisibly. And by design, cost recording never blocks or fails a user's request — which is right for availability, but means a broken pricing mechanism looks like a suspiciously cheap platform rather than an error. The recognisable failure patterns and their fixes are in **H6**.

## How budgets use these records

The same priced records are what spend caps enforce against — per user, group, model pool, or deployment, plus a hard per-run ceiling. Because automatic quality scoring is itself billed AI usage (every completed run judged; each rubric a separate call), quality assurance has a visible, budgetable cost rather than a hidden one.
