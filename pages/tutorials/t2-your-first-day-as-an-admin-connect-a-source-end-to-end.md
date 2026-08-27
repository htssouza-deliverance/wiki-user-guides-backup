<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 8fe82e18-c0c3-4b17-b751-bfd0c532bfe7
Slug: t2-your-first-day-as-an-admin-connect-a-source-end-to-end
Status: PUBLISHED
Version: 2 (2026-07-03T16:53:23.976Z) by Alex Smith
Backed up: BASE-470
-->

# T2 — Your First Day as an Admin: Connect a Source End to End

> **Mode: Tutorial** — a follow-along walkthrough, thirty to forty minutes including one sync. **For:** a new administrator. By the end you'll have connected one real knowledge source, watched it index, verified it's searchable and permission-safe, and know which screen answers "is everything okay?"

## Before you start

You need an admin account on the platform, and credentials for one source to connect — a SharePoint site or Confluence space is the ideal first choice because their document structure shows the platform at its best. Start small: one site or space, not the whole estate.

## Step 1 — Add the source

Go to **Admin → Knowledge Sources** and click **Add source**. The wizard groups connectors by category (Documents, Mail, Chat, Code, Web). Pick your source and fill in the form — each connector validates its own details as you type, so a wrong site ID or an expired credential shows up as an inline error now rather than a mysterious failure later. Prefer a **service account** over a personal login for anything organisation-wide, so the connection doesn't break when a person leaves.

Save. An initial sync starts automatically and you land on the source's **detail page** — your mission control for this connector.

## Step 2 — Watch the first sync

On the detail page, the **Overview** tab shows live status and item count, and the **Sync history** tab shows the run in progress. A first sync of a modest site takes minutes, not hours. When it finishes you'll see the outcome (success, partial, or failed), how many items were processed, and any per-item errors. Don't worry about a handful of skipped items on a first run — unsupported file types are normal; investigate only patterns, not one-offs.

## Step 3 — Verify it's searchable

Open **Search** and look for a document you *know* is in the source you just connected. It should appear, cited by name. Then ask a question about it in **Chat** and click the citation to confirm it points at the right passage. This is the moment the platform becomes real for your organisation.

## Step 4 — Verify it's permission-safe (the most important five minutes today)

Pick a document in your source that's restricted to a group you're *not* in — or temporarily restrict a test document. Search for it. **It should not appear for you.** The platform mirrors each document's own access rules from the source system, and enforces them before anything reaches a screen or an AI model. Two things worth knowing as you test: permission changes at the source take up to a day to propagate on the standard refresh (faster where the source pushes notifications), and content shared by "anyone with the link" is deliberately excluded from what others can find.

## Step 5 — Set the guardrails on live actions

Open the detail page's **Tools** tab. If your source offers live capabilities (searching live, sending messages, creating documents), this is where you decide which of them exist for your organisation at all. Leave read-only capabilities on; think before enabling anything change-making — and remember that even enabled change-making capabilities require the individual user's explicit approval on every single use. Your allowlist decides what's *possible*, never what's automatic.

## Step 6 — Learn your morning screen

Finish on **Admin → Dashboard**. Four numbers up top (items indexed, active connectors, active agents, week's queries), your newest sources, agent activity, a health light per subsystem, and the indexing queue. Two readings mislead newcomers, so learn them now: the queue's *Queued/Processing* tiles always show zero (the real signals are *Completed* and *Failed*), and a grey health light means "didn't respond" while red means "responded unhealthy" — different problems. The full decoding lives in **R1 (Dashboard Widget Reference)**.

## You're done — where to go next

You've now done, once, the loop you'll repeat for every source: add → sync → verify searchable → verify permission-safe → set tool guardrails → watch the dashboard. The task recipes for everything you just did (and the tuning you'll want later, like indexing strategy per content type) live in the How-To Guides — **H1** is the recipe version of today, **H3** is the tuning. For the *why* behind permissions and safety, read **E7**.
