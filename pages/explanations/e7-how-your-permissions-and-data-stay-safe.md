<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 4ffa2e81-8175-4e17-8b63-1e841e77416c
Slug: 12-how-your-permissions-and-data-stay-safe
Status: PUBLISHED
Version: 7 (2026-07-03T16:56:15.508Z) by Alex Smith
Backed up: BASE-470
-->

> **Who this is for:** everyone using the platform, and anyone who needs to explain its data protection in plain terms. **What you'll learn:** how the platform decides what you're allowed to see, what happens when an AI agent wants to act on your behalf, and how your login credentials are protected.

## Your permissions follow your documents

When the platform indexes your company's content, every piece of every document is stored together with a record of *who is allowed to see it* — taken from the source system itself. If a SharePoint file is restricted to the Finance group, that restriction travels with the content into the platform. When you search or chat, the check happens in the database itself, before anything reaches the AI or the screen: content you can't see in the source system doesn't appear in your results, your chat answers, or your citations.

Two honest details worth knowing:

- **Permission changes take a little time to catch up.** If someone's access is revoked in the source system, the platform picks that up on its regular permission refresh — by default within a day, or within minutes for sources that can push change notifications. It is not instantaneous.
- **"Anyone with the link" sharing doesn't count.** Content shared via anonymous links is deliberately *excluded* from what others can find through the platform — treating a public link as company-visible would be a leak, so the platform errs on the side of exclusion (and records that it did, for admins).

And if the permission lookup itself ever has a hiccup — say, the identity system is briefly unreachable — the platform fails in the safe direction: you might temporarily see *fewer* results than you're entitled to, never more.

## When an AI agent wants to act, you stay in charge

Reading is one thing; *doing* is another. Any action that changes something in the outside world — sending an email, posting a message, creating or editing a document — requires **your explicit approval, every single time**. Approving one send does not pre-approve the next one. This holds even when your admin has enabled that capability for the organisation: the admin decides what's *possible*, you approve each *use*. If an agent tries a change-making action without approval, it's blocked and the attempt is recorded.

## Your logins are never ours

When you connect a personal account (your email, your Slack), you sign in on *that provider's* page — your password never touches the platform. What the platform stores is an access token, and those are encrypted individually (each one with its own key, wrapped by a managed key service) and tamper-evident — a modified record fails to decrypt rather than yielding anything. Platform operators cannot read your tokens. Disconnect at any time and the tokens are deleted immediately.

## Everything leaves a trail

Every connection made or revoked, every live tool call an agent performs, every blocked action, and every configuration change an admin makes is logged in an audit trail designed around recognised audit-control standards. If something ever looks wrong, there's a record to check — and importantly, a temporary logging failure never blocks your actual work.

---

*Sources: Security Model wiki page (connector v2); Admin And User Guide wiki page; appinfo §6, §2.12. Written for a client audience: internal mechanism names and schema details deliberately omitted.*
