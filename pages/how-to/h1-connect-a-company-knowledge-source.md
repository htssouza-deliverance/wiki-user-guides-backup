<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 8dd36062-ec02-4f21-9767-8bb6e278f282
Slug: h1-connect-a-company-knowledge-source
Status: PUBLISHED
Version: 3 (2026-07-03T16:54:18.512Z) by Alex Smith
Backed up: BASE-470
-->

> **Mode: How-to** · **For:** admins · **Goal:** a shared source (SharePoint, Confluence, Teams, Slack channels, a website…) connected, syncing, and governed. First time doing this? The guided version is **T2**.

## Steps

1. Go to **Admin → Knowledge Sources** and click **Add source**.
2. Pick a connector from the wizard — grouped by category (Documents, Mail, Chat, Code, Web).
3. Fill in the configuration form. Each connector validates its own details inline, so mistakes surface before you submit. Use a **service account** rather than a personal login for anything organisation-wide.
4. Save — an initial sync starts automatically and you land on the source's detail page.

## Managing the source (the detail page's five tabs)

**Overview** — live status, last sync, item count, recent errors. **Configuration** — editable; every save is re-validated. **Sync history** — every run with outcome, items processed, and duration. **Audit log** — who changed what on this source. **Tools** — the capability allowlist (below).

## Govern live capabilities (Tools tab)

For sources offering live actions (Outlook, Slack, and similar), choose which capabilities exist for your organisation: read-only search, listing folders/channels, sending messages, creating or editing documents. Switching one off takes effect immediately for everyone. Even where you allow change-making capabilities, **each individual use still requires that user's explicit approval** — the allowlist sets what's possible, never what's automatic (why this matters: **E7**).

## Pausing or removing

- **Disable** pauses syncing and hides the content from search, keeping all configuration — reversible with one click.
- **Remove** takes the source away entirely; bringing it back later means a fresh sync.

## Pitfalls

- Content indexes with the permissions it has at the source — nothing to configure, but verify it once per new source type (T2, step 4).
- Indexing behaviour (chunking) is tunable per source, and changes only apply to *future* syncs — see **H3** before bulk-loading unusual content like chat logs or code.
- A source that's enabled but failing still counts as "active" on the dashboard — check *Sync history* or the queue's *Failed* tile when something looks off (**R1**).
