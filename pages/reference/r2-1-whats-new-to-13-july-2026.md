<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 94fedb00-d027-4ec2-900e-9bfaae070e8e
Slug: r2-1-what-s-new-platform-updates-to-13-july-2026
Status: PUBLISHED
Version: 2 (2026-07-13T16:08:47.434Z) by Alex Smith
Backed up: BASE-470
-->

> **Who this is for:** anyone who wants the current state of the platform without reading engineering tickets. **What this covers:** user-visible changes shipped between 23 June and 13 July 2026, plus a clearly labelled "in flight" section. Continues R2 (June releases at a glance). Compiled 13 July 2026 from the live OSA board and the QA Feature Catalogue & Matrix v3; the QA pass of 8 July ran on a build 12 commits behind origin, so several items below post-date that snapshot.

## Audit and compliance integrity — two important fixes (12 July)

Two governance gaps were closed on 12 July, and both matter to anyone producing compliance evidence:

**Blocked and errored turns are now recorded in the audit trail.** Previously, a turn stopped by guardrails could be absent from audit — a genuine gap in the EU AI Act Article 12 record-keeping story. Every turn, including blocked ones, is now logged.

**Retention settings are now enforced.** Retention was configurable but not applied anywhere; it now is.

**Action for anyone holding compliance evidence:** recordings, screenshots, or audit exports captured before 12 July should be re-recorded on a current build before being shown to customers, auditors, or partners.

## Cost control — per-run ceilings are live

A **hard per-run cost ceiling** (a £ cap on a single agent run) is shipped and working — a run that hits its ceiling is halted with a clear reason. This corrects earlier documentation that marked the capability as not built; the confusion came from a duplicate backlog ticket covering the *admin UI* for ceilings, which is still pending. Ceilings sit alongside the existing per-user/group/pool spend caps and the savings counter.

## Connectors — verified for real, with one known caution

All **12 standard connector types have now been verified end-to-end with real credentials**, including a full Slack proof, and **multiple instances of the same connector type** are supported (e.g. two SharePoint tenants side by side). One caution while a fix is in review: **deleting and recreating a connector can currently lose retrieval on the recreated instance** — avoid rebuilding connectors on live or demo deployments until the fix lands.

## Chat and knowledge

**Citations are clickable again** — the June regression where chat citations rendered but didn't navigate is fixed. **Shared multi-user chat sessions** shipped, so two or more people can work in the same conversation. **Team-based visibility** landed: agents, knowledge, and content can be scoped to teams rather than only user/org-wide.

## Branded outputs — rebuilt as a platform service

Document generation (PDF / DOCX / PPTX from skills and agents) was substantially reworked: exports honour the uploaded logo and accent colours, table/text/heading rendering was polished, and rendering is now packaged as a platform service rather than per-feature code. One production render pass is still due to flip the QA status from "needs evidence" to "ready".

## Deployment — HPE Private Cloud AI and self-hosted NVIDIA

The platform now ships an **HPE-adapted Helm umbrella chart** (currently 1.0.3-hpe) installed through PCAI's Tools & Frameworks → Import Framework flow, with EZUA VirtualService and Kyverno templates, auto-generated platform secrets, and an **air-gap overlay** for offline estates. A documented **DGX Spark reference deployment** runs the full stack self-hosted on NVIDIA hardware — vLLM fast-chat and reasoning tiers, local embeddings and reranker, no cloud model dependency — including tested guidance for single-box and two-box GPU memory strategies. See the Deployment section (Hpe, Hpe Porting, Dgx Spark pages).

## In flight — visible soon, do not claim yet

- **Self-serve trial licences** (time-boxed, hard-cutoff trials): umbrella epic in review, first pieces merged.
- **Visual Workflow & Integration Designer** (drag-and-drop agent building): assigned and in active planning; agent building today remains form-based.
- **Model failover hardening**: circuit-breaker wiring and failover UX improvements are mid-flight; one failover fix has already merged.
- **API token lifecycle**: a fix ensuring API tokens do not survive user offboarding is in review — keep public API access out of external demos until it merges.
- **Agent-run concurrency**: per-process run-state capacity work is in review; avoid load-testing agent runs on single-replica deployments.

## Known-stale documentation flagged this cycle

The 8 July QA snapshot and some earlier pages pre-date the fixes above. Specifically: per-run cost ceilings are shipped (not "not built"); connector credential testing is done (not "never tested"); citation clicks are fixed. The Feature Comparison V4 page (April) also pre-dates major competitor launches and should not be used for current competitive claims.

---

*Sources: live OSA board (13 Jul 2026); QA Feature Catalogue & Matrix v3 (wiki, 8 Jul pass — build 12 commits behind origin); Deployment pages (Hpe, Dgx Spark); Roadmap draft (rev 8). Only user-visible or deployment-visible changes listed; internal refactors omitted. Compiled by Claude during the 13 Jul licensing and HPE submission reviews — statuses cross-checked against ticket state, but items marked "needs evidence" in QA retain that label until a recorded test exists.*
