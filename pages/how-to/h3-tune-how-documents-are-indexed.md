<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 329f846e-5ad9-403c-9a8f-2bf5a42340d2
Slug: 11-tuning-how-documents-are-indexed
Status: PUBLISHED
Version: 6 (2026-07-03T16:54:03.109Z) by Alex Smith
Backed up: BASE-470
-->

> **Who this is for:** admins configuring knowledge sources, and anyone diagnosing "why didn't search find that?" **What you'll learn:** what chunking is, the two strategies available today, how to pick settings per content type, and the one rule people forget — changes only apply to future syncs.

## The idea in one paragraph

Before a document can be searched, the platform splits it into **chunks** — the pieces that actually get indexed and retrieved. This split is the highest-leverage decision in retrieval quality: chunk too small and an answer gets scattered across fragments; chunk too large and each piece blurs several topics together, so search returns noise. Because a Slack message, a Confluence page, and a source file all want different treatment, chunking is configured **per knowledge source**, in that connector's Configure screen.

## The three settings

- **Strategy** — *how* the document is split (see below). Default: heading-aware.
- **Max chunk size** — the target ceiling per chunk, in tokens (default 512; range 64–2,048).
- **Overlap** — how many tokens repeat between adjacent chunks so an answer straddling a boundary isn't lost (default 50; range 0–256).

## The two strategies available today

**Heading-aware (default).** Splits on the document's own headings first, only sub-dividing a section when it exceeds the size ceiling. Each chunk keeps its section breadcrumb (e.g. *Setup → Prerequisites*), so every indexed piece is "about one thing." Best for wikis, knowledge bases, and formatted documents. Its weakness: content with no structure degrades toward one chunk per document — use fixed instead there.

**Fixed.** Slices content into uniform token windows regardless of structure. Predictable, robust, works on anything. Best for chat messages, logs, source code, and flat text — the content heading-aware can't get a grip on.

Two further strategies — *sentence-window* (tiny precise chunks expanded to neighbours at query time) and *parent-child* (index small pieces, retrieve their larger parent) — are **roadmap, not selectable today**. The configuration dropdown currently offers heading-aware and fixed only.

## Recommended settings by content type

- Structured docs and wikis (Confluence, SharePoint, Notion, uploaded Word/markdown): **heading-aware, 512 tokens, 50 overlap** — the defaults.
- Slack and short messages: **fixed, larger window (1,024+), overlap 0** — one message is already atomic; overlap just duplicates content.
- Source code and config files (GitHub, S3): **fixed, 256–512, small overlap.**
- Logs, crawled web pages, flat text: **fixed, 512, overlap 20–50.**

General tuning intuition: **smaller chunks buy precision** ("find the one sentence that answers this") at the cost of more index entries; **larger chunks buy context** for broad topic questions but get weaker on pinpoint facts. Keep overlap around 10–20% of the chunk size, and below the chunk size itself (the system clamps it so chunking always advances).

## The rule people forget

**Changing chunking only affects future ingests.** Everything already indexed keeps its old shape until you **re-sync the connector**. A half-migrated source has a mix of chunk shapes — retrieval keeps working, but quality degrades until the re-sync completes. Change settings → trigger a re-sync, as one motion.

## Good to know (why this works well by default)

Whatever strategy you pick, retrieval compensates intelligently: when a chunk matches a query, the platform automatically pulls in its neighbouring chunks so the model sees surrounding context, scaled to how much room the answering model has. And hybrid search (meaning-based + keyword) applies identically to every strategy — the strategy changes *what a chunk contains*, never how it's searched.

---

*Sources: Chunking Strategies wiki page (connector framework companion, ADR-0007); appinfo §2.5, §6. Current strategies (heading-aware, fixed) shipped; sentence-window and parent-child are roadmap per the source page — present-tense rule applied.*
