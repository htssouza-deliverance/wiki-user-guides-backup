<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 229c2b54-e7ed-450f-9a83-7bcc8d53148a
Slug: 09-optimising-agents-automatically
Status: PUBLISHED
Version: 6 (2026-07-03T16:54:48.842Z) by Alex Smith
Backed up: BASE-470
-->

> **Who this is for:** agent builders and governance admins. **What you'll learn:** how to let the platform iteratively improve an agent's instructions against a quality rubric, what a run looks like while it's happening, and why the human review step at the end is not optional.

## The idea in one paragraph

Writing a good agent system prompt is trial and error: draft, test, squint at the output, tweak, repeat. The **optimise loop** automates that cycle. You pick an agent, describe a task, and choose a rubric that defines "good." The platform then drafts with the agent's current instructions, has the quality judge score the result, and — if it falls short — has an "improver" model rewrite the instructions specifically targeting the lowest-scoring dimensions. It drafts and judges again, carrying the best candidate forward, until a draft clears your target score or the loop ceiling is reached. At the end, a human reviews the winning instructions and their output, and saves them as a **brand-new agent**. The original agent is never touched.

## Launching a run (the workflow)

The **Layer 4 · Optimise** card lives on the governance Rules page (it appears only when quality evals are enabled and a judge model is configured — see Doc 05).

1. **Pick the agent** whose instructions you want to improve.
2. **Write a task brief** — the concrete piece of work the agent will attempt each iteration. Drafting runs the *full* agent pipeline, tools included, so results reflect how the agent really behaves, not a simplified simulation.
3. **Choose the fitness rubric** (via its scorer — Doc 07) and a **target score** on that rubric's scale.
4. **Set the ceilings**: maximum loops (1–10) and beam width (1–5). Beam width is how many rewrite variants the improver produces per loop — 1 is a single conservative rewrite; wider beams explore more divergent candidates.
5. **Pick the optimiser model** — the model doing the rewriting (independent of the agent's own model and the judge).

## What you see while it runs

The run streams live: narrated stage messages ("drafting…", "judging…", "improving…"), a score trajectory across iterations with the best candidate highlighted, a **running cost total** that updates as each call completes (priced exactly as described in Doc 08 — drafts, judge calls, and improver calls all included), and a **Stop** button.

A run ends in one of four states: **succeeded** (a draft hit the target), **exhausted** (ceiling reached — the best draft is still saved for review), **stopped** (you cancelled — terminal; to continue, launch a new run seeded from the winning prompt), or **failed** (an error, or the service restarted mid-run — in-flight runs don't survive restarts and are marked failed automatically).

## The review checkpoint — why it matters

When a run finishes, you get the winning instructions, the draft they produced, and the score, with a **Save as new agent** action. Review before saving is deliberate, not ceremony: the loop optimises *against the judge*, so a winning prompt has, by definition, learned to please the rubric — which is usually but not always the same as genuinely better work. Spot-check the winning draft yourself. If it's genuinely better, save it; the new agent is a clone of the original's configuration with the improved instructions.

## Things worth knowing

- **Costs are bounded.** The loop/beam ceilings are hard limits, judge and improver spend rides the normal cost tracking (Doc 08), and runs carry a budget cap.
- **A side-effect fix shipped with this feature:** agents run standalone now honour their saved system prompt (previously only supervisor agents did). This is precisely what makes a *saved* optimised agent behave in production the way it behaved in review.
- **Every iteration is auditable.** Each judging is a normal eval result, so any iteration opens in the same detail drawer as every other quality score.

## Current limits

Runs are not resumable once stopped or failed — the continuation path is a new run seeded from the best prompt so far. Optimisation targets an agent's *instructions*; it doesn't restructure its tools, knowledge scope, or model choice.

---

*Sources: Loop To Optimise wiki page; Evals wiki page; Judge Gate wiki page (scorers); Inference Cost Tracking wiki page; v1.6.0 release notes (optimise-loop polish: baseline, budget cap, labels). Shipped — corroborated by the v1.6 lineage.*
