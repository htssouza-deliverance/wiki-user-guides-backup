<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 2924dc6e-a9ae-4cad-86bd-30a600100e54
Slug: 02-chat-search-knowledge
Status: PUBLISHED
Version: 4 (2026-07-03T16:56:59.140Z) by Alex Smith
Backed up: BASE-470
-->

## Chat: grounded answers with citations

The core experience is a chat window — but unlike a public chatbot, answers can be grounded in the company's own data. When a user sends a message, the platform:

1. **Finds relevant evidence.** It searches the indexed content from every connected source and pulls back the most relevant "chunks" (small slices of documents, stored with their permissions). Crucially, this retrieval is **permission-trimmed**: it only considers content this specific user is allowed to see.
2. **Picks the right model.** The smart routing layer (Doc 04) selects which AI model should handle this request based on its complexity and cost settings.
3. **Applies safety filters.** Input and output pass through the guardrail pipeline (Doc 05) if enabled — PII detection, policy rules, moderation.
4. **Streams the answer back with citations.** The response cites the source documents it drew on, and users can open or download the original file behind each citation (with the same permission check applied again at download time).

Users can pin a specific model for a conversation if they have the permission to do so; conversations can be renamed, deleted, bulk-archived **[Post-1.2]**, and a "generate handover/summary" action lets someone package up a conversation before passing it on **[Post-1.2]**. Chats can also run "as" a pinned agent — see Doc 03.

## Search: one box across everything, permissions respected

Search is a separate, faster surface for finding things rather than conversing. It's **hybrid**: it combines semantic search (meaning-based, using vector embeddings) with classic keyword search (BM25), so it finds both "documents about this concept" and "documents containing this exact term." Results carry facets — filter by connector type, content type, and date **[Post-1.2: filters wired per OSA-345]** — and autocomplete gives sub-200ms suggestions for titles and people as you type.

On top of raw results, the Search page can generate an **AI answer**: it takes the top-scoring chunks, fits as many as possible into a fixed context budget (~6,000 characters by default, best first), and asks a model for a grounded answer with numbered citations mapping back to each source. To avoid paying twice for the same question, answers are cached keyed on the exact query + chunk combination; if a document is re-indexed, its chunks change and stale cached answers naturally fall out of use — no manual cache expiry needed.

The same permission model applies everywhere: a user searching "salary review" sees only the documents their identity is allowed to see, because every indexed chunk carries an access control list and the user's group memberships are resolved (and cached for 10 minutes) at query time.

## Connectors: how company knowledge gets in

A **connector** is a pre-built integration that ingests a data source. Supported for ingestion: **SharePoint, Google Drive, Notion, Confluence, S3, Slack (channels), Jira, GitHub, Outlook, a web crawler, direct file upload**, and **Microsoft Teams (channel ingestion) [Post-1.2]**. A bulk direct-to-storage upload surface also shipped recently **[Post-1.2]**.

The ingestion pipeline: a scheduled sync pulls content from the source → a document processor parses it (Office formats, PDFs including OCR for scanned ones, HTML) → splits it into chunks → generates vector embeddings → stores each chunk **with its source permissions attached** (e.g. "visible to this Azure AD group," "this Slack channel," or "everyone in the company"). That per-chunk ACL is the heart of the permission story: security isn't a filter applied at the UI, it's a property of the indexed data itself.

Some connectors also work at **runtime** — live actions at the moment of the request rather than pre-indexed content: Outlook (search/send as the user), Slack DMs, Microsoft Teams chat **[Post-1.2]**, and Elasticsearch **[Post-1.2, deployment-flagged]**. Runtime connectors traditionally required each user to connect their own account via OAuth; **service-auth runtime connectors [Post-1.2]** now allow an org-level credential so agents can use a connector without per-user sign-in, and these are managed in the admin UI rather than personal settings. Secrets (OAuth tokens, API keys) are encrypted at rest with AES-256-GCM.

Runtime connector tools are also available **to agents mid-run [Post-1.2]** — an agent can live-query a connected system as one of its tool calls, with the tool's arguments scanned through the input guardrail layer first (Doc 05).

## What to check before promising

- Real-time sync: ingestion is scheduled sync; Feature Comparison V4 rates the platform's connector sync as "manual/scheduled" vs competitors' real-time. Don't promise live mirroring of a source.
- Connector breadth: ~12 first-party connectors vs competitors' claimed 20–100+. Custom sources are addressable via the web crawler, S3, file upload, or REST/OpenAPI actions — but that's a build conversation, not a checkbox.
- SharePoint permission fidelity: respecting full SharePoint ACLs in the knowledge base is an active work area (OSA-323, spike) — the core ACL model works today, but complex SharePoint permission edge cases should be scoped per customer. **[Confirm]**

---

*Sources: appinfo §2.1–2.2, §2.5, §6 (v1.2.0); Search Answer wiki page; v1.6.0 release notes; OSA-345, OSA-309, OSA-311, OSA-314, OSA-353, OSA-323.*
