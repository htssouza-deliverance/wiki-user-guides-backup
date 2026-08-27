<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: bbcc82bd-9e58-473f-a27b-23465077ef29
Slug: h6-keep-ai-spend-visible-and-controlled
Status: PUBLISHED
Version: 3 (2026-07-03T16:53:49.531Z) by Alex Smith
Backed up: BASE-470
-->

> **Mode: How-to** · **For:** admins and FinOps owners · **Goal:** accurate cost numbers, budgets that bite, and the two $0.00 traps handled. For *how* costs are computed, read **E9** — this page is only the tasks.

## Task 1 — Set (and maintain) model rates

Cost accuracy is exactly as good as the rates you configure. In the model-management screen, set each model's cost per 1,000 input tokens and per 1,000 output tokens when you register a provider — and revisit them whenever a provider reprices. A model with no rates records usage but prices it at zero, silently under-counting your totals.

## Task 2 — Set budgets and caps

Spend caps can be set at user, group, model-pool, or deployment level, with a hard per-run ceiling so a single agent run can't blow through a limit. If you use automatic quality scoring, remember it's billed AI usage too — every completed run is judged, and each rubric is a separate call — so budget for judge spend alongside agent spend. Optimisation runs (H5) carry their own spending cap per run.

## Task 3 — Read costs in the right places

Live agent and optimisation runs show a running total as calls complete; reports and dashboards sum the same records. All of it is *actual* usage — measured tokens × your rates. If a number looks off, first check you're not comparing an actual cost against the router's pre-call *estimate* (used only to pick a model — E9 explains the difference).

## Troubleshooting: the two $0.00 signatures

- **One model reads $0.00 everywhere** → that model has no rates configured. Fix: add rates (Task 1). Historic calls stay unpriced; totals from before the fix under-count.
- **The whole platform reads $0.00, typically after a database change** → the pricing mechanism itself is failing quietly (cost recording deliberately never blocks user requests, so breakage is invisible at the surface). Don't trust the zeros — escalate to your platform operator or support.
