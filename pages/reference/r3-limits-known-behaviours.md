<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 7ac19f3b-bdcc-4e40-9c36-fa45b9e403ad
Slug: r3-limits-known-behaviours
Status: PUBLISHED
Version: 4 (2026-07-03T16:12:41.052Z) by Alex Smith
Backed up: BASE-470
-->

> **Mode: Reference** · The platform's honest edges, collected in one place. Everything here is by design or known — nothing is a surprise to the people who built it. Each entry links the page that explains it.

## Search & knowledge

- **Permission changes lag the source.** Access granted or revoked in a source system propagates on the permission refresh — within a day by default, minutes where the source pushes notifications. Never instant. (E7)
- **"Anyone with the link" content is excluded.** Anonymously shared items are deliberately dropped from what others can find; the drop is logged for admins. (E7)
- **Permission-lookup failures fail safe.** If an identity provider is briefly unreachable you may temporarily see *fewer* results than you're entitled to — never more. (E7)
- **Indexing changes are future-only.** Chunking configuration applies to future syncs; existing content keeps its old shape until the source is re-synced. A half-migrated source degrades (not breaks) retrieval quality. (H3)
- **Two chunking strategies exist today** — heading-aware and fixed. Sentence-window and parent-child are roadmap. (H3)

## Agents & quality

- **Quality gates cover standalone agent runs** — not supervisor agents' own output (their workers can be gated individually) and not conversational chat turns. Per-step gating is planned, not shipped. (H4)
- **A gated answer can't stream.** With stop or escalate gates, you see "generating…" and then the whole answer at once when the gate releases. Log-only gates stream normally. (H4)
- **Optimisation runs are not resumable.** Stopped, failed, or interrupted runs are terminal; the continuation path is a new run seeded from the best prompt so far. (H5)
- **Optimisation targets instructions only** — it doesn't restructure an agent's tools, knowledge scope, or model choice. (H5)
- **The winner is optimised against the judge.** Human spot-checking before saving is the safeguard against a prompt that merely learned to please the rubric. (H5)
- **Change-making actions always require per-use approval.** Admin allowlists set what's possible; approval never carries over between actions. (E7)

## Models & reliability

- **A streaming answer won't switch models mid-sentence.** Once an answer has started arriving, the platform commits to that model; failover applies to the next request. (E8)
- **Failover chains serve like-for-like as configured** — a fallback model answers with its own capabilities and its own price; a chain across very different models can surprise on both. (E8)
- **Embedding models aren't failover-chained.** (E8)

## Costs

- **Unpriced models read $0.00** and silently under-count totals until rates are set. (H6)
- **Platform-wide $0.00 is a failure signature**, not a bargain — cost recording never blocks requests, so breakage is quiet. (H6)
- **Router estimates ≠ run costs.** Pre-call estimates inform model choice only. (E9)

## Dashboard

- **The Indexing Queue's Queued and Processing tiles always read 0** — placeholders; the real signals are Completed and Failed. (R1)
- **"Active Connectors" counts switched-on, including stuck ones.** Check sync history or the Failed tile for health. (R1)
- **Recent Agent Runs isn't sorted by recency** — your busiest agent may not appear. (R1)
- **Grey vs. red health lights differ**: grey = no response (network-level), red = responded unhealthy. (R1)
- **The dashboard doesn't poll** — numbers refresh on visiting the page; health lights cache up to a minute.

## Personal connections

- **Fetched live, never indexed** — results appear only in your conversation and aren't stored. (H2)
- **Reconnecting starts fresh** — disconnect deletes tokens immediately and nothing from the previous session is remembered. (H2)
