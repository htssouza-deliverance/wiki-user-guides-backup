<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 4744d954-4f7a-4da3-9819-5d75d897cbfe
Slug: 15-what-s-new-recent-platform-updates-june-2026
Status: ARCHIVED
Version: 2 (2026-07-03T15:57:06.910Z) by Alex Smith
Backed up: BASE-470
-->

# 15 — What's New: Recent Platform Updates (June 2026)

> **Who this is for:** everyone. **What you'll learn:** what changed across the last four platform releases (v1.3 → v1.6, all shipped in June 2026), in plain terms — limited to things you can actually see and use. Where a change has its own guide, we link the number.

## Your assistant can now act in more of your tools

- **Jira and Salesforce, end to end.** Agents can now create and update records in Jira Cloud and Salesforce directly from a conversation — raise a ticket, update an opportunity — with every change-making action still requiring your explicit approval (Guide 12).
- **Live Outlook and Slack.** Once you link a Personal Connection (Guide 13), the assistant can search your mail and messages *in the moment* — fetched live, shown only to you, never stored.
- **Tools inside agent runs.** Agents can now use connected tools mid-task, not just in chat — governed by the admin's capability allowlist and per-action approvals. And there's a new safety check: if an agent's request to a tool doesn't pass validation, it's blocked before anything reaches the outside system, rather than sent and hoped for.

## New places to connect knowledge

- **Microsoft Teams** — index your team channels so their content is searchable alongside everything else.
- **Elasticsearch** — bring an existing search index into the platform as a source (available as an optional, early-access module).
- **Organisation-level connections with service accounts** — admins can now connect sources using dedicated service credentials rather than a person's login (Guide 13).

## Quality controls grew up

- **Answers can be checked before you see them.** The judge gate shipped end to end — an AI judge can score an agent's answer against a rubric before it's delivered, and log, retry, or escalate on failure (Guide 07).
- **Automatic scoring per agent.** Admins can attach scorers that evaluate every completed run in the background — quality trends without manual effort.
- **A middle verdict.** Evaluations can now return "warn," not just pass/fail — useful for borderline answers that deserve attention but not blocking.
- **Optimisation polish.** Rubrics can be edited in place, and optimisation runs (Guide 09) now show clearer progress and carry a spending cap.

## Better documents and files

- **Branded exports.** Documents agents produce now carry your organisation's branding, polished across formats.
- **Faster bulk upload.** Large batches of files upload directly to storage — quicker and more reliable for big document sets.
- **Bulk tidy-up.** Archive or delete many items at once.
- **Scanned documents are readable.** Image-based files and scanned PDFs are now routed through text recognition, so their contents become searchable like any other document.

## Everyday improvements

- Citations link more precisely to the exact source passage.
- You can pin your favourite agents, and they stay pinned.
- A conversation with an agent now reliably uses the model that agent was configured with.
- Password-manager autofill works properly on sign-in.
- Paging through search results is now consistently ordered — no repeats or gaps between pages.

## Behind the scenes

This period also brought security hardening (including sign-in protections and more accurate audit records), stricter separation so only administrators see admin screens, a major database upgrade, high-availability database options, and full production parity on Google Cloud alongside AWS and Azure. None of these change how you use the platform day to day — they make it safer and steadier underneath.

---

*Sources: platform release notes v1.3.0, v1.4.0, v1.5.0 (June 16–17, 2026) and v1.6.0 (June 22, 2026), filtered to user-visible changes and translated to plain language. Internal-only changes (developer tooling, test infrastructure, licensing internals) deliberately omitted.*
