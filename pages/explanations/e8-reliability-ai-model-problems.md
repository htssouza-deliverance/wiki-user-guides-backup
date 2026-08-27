<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: cbe21508-1972-43d2-bdfa-281c23b1212f
Slug: 14-reliability-what-happens-when-an-ai-model-has-problems
Status: PUBLISHED
Version: 5 (2026-07-03T16:56:06.976Z) by Alex Smith
Backed up: BASE-470
-->

> **Who this is for:** anyone who wants to understand why the platform keeps answering even when an AI provider is having a bad day — and admins deciding how much protection to configure. **What you'll learn:** the three safety nets behind every request, what happens mid-answer, and the honest trade-offs.

## The idea in one paragraph

AI providers have outages, slowdowns, and rate limits — that's a fact of life the platform is designed around rather than surprised by. Every request is protected by **three independent safety nets**, each catching a different kind of failure, layered so that if one doesn't apply, the next takes over. The result: a provider having problems usually shows up in an admin log, not in a user's error message.

## The three safety nets

**1. Within a group of models.** Models are organised into groups (Doc 04) with a ranked order. If the first-choice model is down or has been flagged as unhealthy, the request simply goes to the next one in the list. A per-model "circuit breaker" watches failure rates and temporarily takes a misbehaving model out of rotation, retrying it after a cooldown rather than hammering it.

**2. Across groups.** If an entire group is exhausted — say, a whole provider region is out — requests fall back to a designated backup group, and beyond that to an emergency fallback.

**3. On the individual call.** Even the first two nets can miss one case: the *very first* request to hit a newly failing model, before the circuit breaker has seen enough failures to react. For that, admins can give any model its own explicit **failover chain** (up to five alternatives, in order): if the chosen model errors on your specific request, the platform immediately retries your exact request — same question, same context — on the next model in the chain, and the answer you receive is billed and recorded against the model that actually served it. If you've ever wondered why a brief provider blip didn't seem to affect you: this is why.

## What happens mid-answer?

A subtle but honest detail: if a model fails *before* it has produced anything, the platform silently retries elsewhere and you never notice. But once an answer has started streaming to your screen, the platform commits to that model — switching mid-sentence would mean duplicated or garbled output, so a genuine mid-stream failure surfaces as an error you can retry, rather than a stitched-together answer. Failing cleanly beats failing confusingly.

## When everything is bad at once

If enough models are failing simultaneously, the platform stops strategising and drops into a configured **survival mode**: reuse the last model that worked, answer only from its cache of recent identical questions, or return an honest error — the admin chooses the behaviour that fits their risk appetite (Doc 04).

## Around the models: the wider safety story

The same philosophy applies below the AI layer, at capability level: deployments ship with monitoring and alerting on every subsystem (the dashboard's health panel in Guide 10 is the visible tip of it), documented backup and restore procedures, multi-region disaster recovery options, and a highly-available database configuration for production installs. Every fallback that fires is logged and can trigger an alert, so operators see patterns — "this provider degrades every Tuesday evening" — not just individual incidents.

## Honest trade-offs admins should know

- **A failover chain retries are real calls.** Each attempt costs real time (and, on success, real money to the serving model). Chains are capped at five and should be kept short — a long chain on a slow provider can turn one request into a long wait.
- **Alternatives must actually be able to do the job.** The retry sends the *same* request — if the fallback model can't handle images, or has a smaller memory for long documents, that attempt fails for its own reason and the chain moves on. Pick fallbacks with matching capabilities.
- **Failover ≠ load balancing.** Spreading normal traffic across providers is what the ranked groups already do; chains exist for failure moments only.

---

*Sources: Model Failover wiki page (OSA-253); Smart Router wiki page; appinfo §7, §3; Doc 06 (backups/DR/monitoring at capability level). Written for a client audience; internal identifiers omitted.*
