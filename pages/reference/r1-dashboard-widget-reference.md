<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 5ef8f20d-bbc2-44a8-8066-62cda0c6802c
Slug: 10-reading-the-dashboard
Status: PUBLISHED
Version: 5 (2026-07-03T16:12:23.166Z) by Alex Smith
Backed up: BASE-470
-->

> **Who this is for:** admins and operators who land on the platform dashboard and want to know what each number actually means, how fresh it is, and which readings can mislead you. **What you'll learn:** all nine widgets, their data sources in plain terms, and the caveats that matter.

## The layout in one paragraph

The admin dashboard groups nine widgets into three rows: four KPI cards on top (Items Indexed, Active Connectors, Active Agents, Queries 7d), two pairs of cards (Quick Actions + Knowledge Sources, then Recent Agent Runs + System Health), and a full-width Indexing Queue. Every widget has a `?` info icon with a one-sentence explanation of its calculation; this guide is the long-form companion to those tooltips.

## The KPI cards

**Items Indexed** — the running total of documents ingested across every connector. Caveat: disabled connectors still contribute their last count, so switching a source off doesn't shrink this number; a connector removed but not purged won't appear at all.

**Active Connectors** — how many knowledge sources are switched on. Caveat: this counts the on/off setting only — a connector that's enabled but stuck failing still counts as "active." To spot stuck ones, check the Indexing Queue's Failed tile or the connectors admin page.

**Active Agents** — how many agents are currently eligible to be invoked. Draft and deactivated agents are excluded; an active agent that's never been run still counts.

**Queries (7d)** — search volume over the trailing seven days. It's a rolling window, not a calendar week. If the analytics source errors, this shows a dash rather than breaking the page.

## The paired cards

**Quick Actions** — four fixed shortcuts (Search, Chat, Add knowledge source, View agents). The list is deliberately short by product decision; extending it warrants a ticket, not a quick edit.

**Knowledge Sources** — a preview of the five most recently added connectors and whether they're indexing. It's a preview, not the full picture — use "View all" for the complete table.

**Recent Agent Runs** — three agents with their lifetime run counts and time since last run. Caveat worth knowing: the list isn't sorted by most-recent activity, so your busiest agent may not appear here. The "last run" time ticks forward live in the browser without refetching.

**System Health** — a traffic light per backend subsystem (gateway, core API, model router, agent executor, retrieval, indexing, guardrails, PII detection, MCP server), each checked independently and in parallel. Read the colours precisely: **red ("Unhealthy")** means the service responded but reported a problem; **grey ("Unavailable")** means it didn't respond at all — a network-level failure, which is a different diagnosis. Each row has a retry button; probes otherwise refresh at most once a minute.

## The Indexing Queue

Shows in-flight document ingestion — queued, processing, completed today, failed — plus recent sync runs.

**The caveat that matters most on this whole dashboard:** the **Queued and Processing tiles always read 0** — the live queue depth isn't visible to the layer this widget reads from, so those two tiles are placeholders. Don't conclude "nothing is being ingested" from a zero there; the Completed and Failed numbers are the real signals. Also, the "Started" column reflects when the sync run started, not when a document was originally queued.

## How fresh is what I'm seeing?

The dashboard doesn't continuously poll. Numbers load when the page mounts (all widgets fetch in parallel, so the page fills in fast); health lights are cached up to 60 seconds, queue stats up to 10 seconds, and the rest refresh on revisit. If something looks stale, re-entering the page or hitting a widget's retry is the refresh.

---

*Sources: Dashboard Widgets wiki page (OSA-149 lineage); appinfo §3 (service map). Shipped — the wiki page documents the live dashboard, including its known placeholder tiles.*
