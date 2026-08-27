<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 6bc2bcb5-bc97-49b3-9181-b7ef96f8410d
Slug: 07-quality-gates-scorers
Status: PUBLISHED
Version: 6 (2026-07-03T16:53:57.132Z) by Alex Smith
Backed up: BASE-470
-->

> **Who this is for:** anyone configuring agents, and governance admins. **What you'll learn:** how to make an AI judge check an agent's answer *before* the user sees it, and what happens when the answer fails.

## The idea in one paragraph

The platform's quality evals (Doc 05) originally worked like CCTV — they scored agent output *after the fact*, useful for review but too late to stop anything. The **judge gate** makes the judge active: an agent can be configured so that, when it finishes composing its answer, a judge scores that answer (and the tool calls behind it) against a rubric *before the run commits*. A passing answer goes through as normal. A failing one triggers whichever response you've configured: just log it, make the agent retry with the judge's feedback, or hold it for a human.

## The three building blocks

- **Judge** — an agent marked "Use as a judge." Its instructions become the judging persona; it runs one-shot with no tools. The platform ships a built-in **Default Judge** so nothing needs manual setup to start.
- **Rubric** — the scoring spec: dimensions, a numeric scale, a pass threshold (Doc 05).
- **Scorer** — a named pairing of judge + rubric. This is the single thing you pick anywhere judging happens — the gate, background auto-eval, and the optimise loop all resolve a scorer, so "who judges against what" is always explicit and consistent.

## Setting up a gate (the workflow)

1. In the agent editor, mark an agent as **"Use as a judge"** (or use the Default Judge).
2. In **Governance → Scorers**, create a scorer: name it, pick the judge, pick the rubric.
3. On the agent you want gated, attach the scorer as its judge gate and choose the on-fail behaviour:
  4. **Log** (default) — record the verdict, deliver the answer anyway. Safe to enable everywhere; zero risk of blocking an agent.
  5. **Stop & retry** — the agent re-writes its answer using the judge's feedback, up to a retry cap (0–5); still failing after that → the answer is blocked.
  6. **Escalate** — the run pauses in the human-approval queue; a person approves (release) or rejects (block). This works even on agents that aren't otherwise human-in-the-loop.
7. Choose the **fail mode** for judge errors: fail-open (judge unavailable → answer proceeds) or fail-closed (judge unavailable → answer blocked). Default is open.

## What users actually see

With a log-only gate, nothing changes — answers stream in normally, and a small inline chip shows the verdict (passed / flagged / not-run). With stop or escalate gates, there's a deliberate trade-off: the answer can't stream word-by-word *and* be withheld if it fails, so the user sees a "generating…" state and then the whole answer at once when the gate releases — or an approval card if it escalated. Every gate verdict is a normal eval result, auditable in the same detail drawer as all other quality scores.

## Current limits (honest scope)

The gate covers standalone agent runs. It does **not** yet apply to supervisor agents' own output (their workers can be gated individually) or to conversational chat turns, and per-step gating (judging each tool call, not just the final answer) is a planned separate effort. *(Current vs. planned per the Roadmap page's rule.)*

---

*Sources: Judge Gate wiki page (OSA-289); Evals wiki page; appinfo §2.9. Shipped — corroborated by OSA-289 (Done), OSA-305 (Done), v1.6 lineage.*
