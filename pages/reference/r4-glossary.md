<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 0c54cd9d-2258-439e-a4ff-e0df9b752c1b
Slug: r4-glossary
Status: PUBLISHED
Version: 4 (2026-07-03T16:57:36.278Z) by Alex Smith
Backed up: BASE-470
-->

> **Mode: Reference** · The words this documentation uses, in plain English, alphabetically. Where a term has a full page, it's linked by code.

**Agent** — a configured AI specialist with its own instructions, tools, and knowledge scope, built by your organisation for a job (drafting documents, answering RFPs). (E3)

**Approval (per-action)** — the explicit yes you give before an agent performs any change-making action outside the platform. Never carries over to the next action. (E7)

**Chunk / chunking** — the pieces a document is split into before indexing; the split strategy is configurable per source and is the biggest lever on retrieval quality. (H3)

**Citation** — the numbered marker in an answer linking to the exact source passage supporting it. (E2, T1)

**Connector** — the integration that brings a source (SharePoint, Slack, Teams…) into the platform, either as an admin-managed Knowledge Source or a user's Personal Connection.

**Failover** — the automatic substitution of an alternative model when one has problems, in layered order. (E8)

**Guardrails** — the input/output controls that redact, block, or log content per policy before and after models run. (E5)

**Judge / judge gate** — an AI evaluator scoring output against a rubric; a *gate* applies that judgment before an agent's answer is delivered. (H4)

**Knowledge Source** — an admin-connected, organisation-wide content source, indexed for everyone (subject to permissions). (H1)

**Kill switch** — the platform-wide control that halts agent activity immediately. (E3)

**Model pool** — a named group of models the smart router chooses between, with priorities and fallbacks. (E4)

**Optimise loop** — the automated cycle that rewrites an agent's instructions against a rubric until output clears a target, ending in human review. (H5)

**Personal Connection** — your own linked account (email, messages), searched live, visible to you alone, never indexed. (H2)

**Rubric** — a scoring specification: the dimensions, scale, and pass mark a judge scores against. (H4)

**Scorer** — a named pairing of judge + rubric; the single thing you pick anywhere judging happens. (H4)

**Service account** — a dedicated non-personal credential for organisation-wide connections, so a source doesn't break when a person leaves. (H1)

**Smart routing** — the platform choosing which model serves each request based on the task, cost, and availability. (E4)

**Sync / re-sync** — a connector run that ingests new and changed content; a re-sync also re-applies current indexing settings to existing content. (H1, H3)

**Token** — the unit AI models consume and produce text in (roughly ¾ of a word); the basis of all cost arithmetic. (E9)

**Verdict** — a quality evaluation's outcome: pass, warn, or fail. (H4, R2)
