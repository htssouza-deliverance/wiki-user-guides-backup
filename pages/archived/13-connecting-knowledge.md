<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 13555277-271a-472d-a29f-3031344742f2
Slug: 13-connecting-knowledge-company-sources-personal-connections
Status: ARCHIVED
Version: 3 (2026-07-03T16:08:39.822Z) by Alex Smith
Backed up: BASE-470
-->

# 13 — Connecting Knowledge: Company Sources & Personal Connections

> **Who this is for:** admins setting up what the whole company can search, and everyday users linking their own accounts. **What you'll learn:** the two different ways content gets connected, how to do each, and exactly what is (and isn't) shared with colleagues.

## The one distinction that explains everything

There are two separate places where things get connected, and they answer two different questions:

- **Knowledge Sources** (managed by your admin) answer: *"what can everyone in the company search?"* — shared content like SharePoint sites, Confluence spaces, Slack channels, or a crawled website. Connected once, by an admin, using an organisation-level login; the content is indexed so anyone can find it — always subject to the source's own permissions (Guide 12).
- **Personal Connections** (managed by you, in Settings → Connections) answer: *"what can the assistant see of mine?"* — your email, your direct messages, your private channels. Connected by you, with your own sign-in, and visible to **you alone**. No colleague ever gains access through your connection.

Some sources (Slack is the shipped example) sensibly appear in both: the company indexes shared channels, and you can separately link your own DMs.

## For admins: setting up a Knowledge Source

1. Go to **Admin → Knowledge Sources** and click **Add source**.
2. Pick a connector from the wizard — they're grouped by category (Documents, Mail, Chat, Code, Web).
3. Fill in the configuration form. Each connector checks its own details as you type, so mistakes show up before you submit, not as a mysterious failure later.
4. Save — an initial sync starts automatically and you land on the source's detail page.

That detail page is mission control for the source, with five tabs: **Overview** (live status, last sync, item count, recent errors), **Configuration** (editable, re-checked on save), **Sync history** (every run with its outcome and duration), **Audit log** (who changed what, scoped to this source), and **Tools**.

**The Tools tab matters most for governance.** For sources that offer live actions (like Outlook or Slack), you choose which capabilities exist for your organisation at all — read-only search, listing folders/channels, sending messages, creating or editing documents. Switching a capability off takes effect immediately for everyone. And a key safety point: even where you allow change-making capabilities, **each individual use still requires that user's explicit approval** (Guide 12) — your allowlist sets what's possible, never what's automatic.

Two ways to step back: **Disable** pauses syncing and hides the content from search while keeping all configuration (flip it back on any time); **Remove** takes the source away entirely — bringing it back later means a fresh sync.

## For everyone: linking a Personal Connection

1. Go to **Settings → Connections**. You'll see **Connected** (what you've linked) and **Available** (what your admin has enabled but you haven't linked).
2. Click **Connect** — you're taken to the provider's own sign-in (Microsoft, Slack, etc.), you approve, and you're brought straight back.
3. That's it. When the assistant now searches your email or messages, it acts *as you*, live, and shows the results only in your own conversation — nothing from a personal connection is indexed or stored for later.

You don't have to go looking for this, either: if the assistant needs a connection you haven't linked, it offers a **Connect** button right in the conversation, and you can just as easily dismiss it and carry on without.

**Disconnecting** is instant — your stored sign-in tokens are deleted on the spot, and reconnecting later starts completely fresh; nothing from the previous session is remembered. If a connection shows a **Reauth** badge, the provider ended your session (a password change or an IT policy, typically) — one click re-links it without losing your settings.

## What the platform never sees

Your password (you always sign in at the provider, never here); your tokens in readable form (they're individually encrypted — even platform operators can't read them); and your personal data when you're not asking — there is no background crawl of personal connections; they run only at the moment a request of yours needs them.

---

*Sources: Admin And User Guide wiki page (Connectors); Security Model wiki page; Chunking Strategies wiki page (indexing behaviour); appinfo §2.5, §6. Cross-references: Guide 11 (how indexed content is chunked), Guide 12 (permissions & approvals).*
