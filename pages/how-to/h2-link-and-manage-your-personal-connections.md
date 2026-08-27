<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 6f8b2f7f-2f78-44db-b837-87e59f2d0a3e
Slug: h2-link-and-manage-your-personal-connections
Status: PUBLISHED
Version: 3 (2026-07-03T16:54:12.102Z) by Alex Smith
Backed up: BASE-470
-->

> **Mode: How-to** · **For:** everyone · **Goal:** your own accounts (email, messages) linked so the assistant can search them live — visible to you alone.

## What this is (one paragraph)

Company sources are connected by admins for everyone; **Personal Connections are yours**. Link your Outlook or Slack and the assistant can search your mail, DMs, and private channels *live*, showing results only in your own conversation. Nothing from a personal connection is indexed or stored; no colleague gains any access through your link.

## Link an account

1. Go to **Settings → Connections**. You'll see **Connected** (already linked) and **Available** (enabled by your admin, not yet linked).
2. Click **Connect** on an Available item — you sign in on the provider's own page (Microsoft, Slack…), approve, and land straight back.
3. Done. Ask the assistant something only your mailbox knows to see it work.

You'll also meet this flow inline: if the assistant needs a connection you haven't linked, it offers a **Connect** button right in the conversation — connect on the spot, or dismiss and carry on without.

## Disconnect an account

Click **Disconnect** on any connection. Your stored sign-in tokens are deleted immediately and the item returns to Available. Reconnecting later starts completely fresh — nothing from the previous session is remembered.

## Fix a "Reauth" badge

A **Reauth** badge means the provider ended your session — a password change, MFA re-enrolment, or an IT policy, typically. Click **Reauth** to re-link; your settings are kept.

## Worth knowing

- Your password never touches the platform — sign-in always happens at the provider.
- Stored tokens are individually encrypted; even platform operators can't read them (**E7**).
- Personal connections only run at the moment your request needs them — there is no background crawl of your accounts.
- Any change-making action through your connection (sending a message, creating a document) asks for your explicit approval, every time.
