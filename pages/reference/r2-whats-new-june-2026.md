<!--
Source: Base Docs (wiki2) — OS-Platform collection
Page ID: 13c9ae40-e159-4997-8c54-85a04549722b
Slug: 15-what-s-new-june-2026-releases-at-a-glance
Status: PUBLISHED
Version: 6 (2026-07-03T16:12:32.566Z) by Alex Smith
Backed up: BASE-470
-->

> **Who this is for:** anyone who wants to know what changed recently without reading engineering release notes. **What this covers:** the user-visible improvements shipped across four platform releases between 16 and 22 June 2026 (v1.3 → v1.6), grouped by theme rather than by version.

## Quality control grew teeth

The biggest story of June. The platform's quality evaluation system went from concept to fully working: you can define **scoring rubrics** (multiple dimensions, a numeric scale, a pass mark), have an AI judge score any agent's output against them — automatically on every run if you choose, per agent — and open a detail drawer to see exactly why something scored the way it did. You can also evaluate ad-hoc text or an uploaded document on demand. Verdicts now include a middle **"warn"** level, so borderline output is flagged rather than forced into pass/fail. On top of that sit the **judge gate** (Guide 07) — checking an agent's answer *before* you see it, with the verdict shown right in chat — and the **optimise loop** (Guide 09), which improves an agent's instructions automatically and now runs with a spend cap. Rubrics can be edited in place as your standards evolve.

## Agents learned to act — carefully

Agents can now **do things in your other systems, not just read them**: creating a Jira ticket or updating Salesforce works end-to-end, and agents can use live connector tools mid-task (searching a mailbox, posting a message) — always inside the approval rules described in Guide 12, with inputs checked before anything runs and a block-by-default stance if a check can't complete. Quality-of-life improvements landed alongside: you can **pin your favourite agents** so they stay put, and an agent conversation now **keeps the model it started with** rather than silently switching.

## More of your knowledge can come in

**Microsoft Teams** joined the connector family, so Teams conversations can be indexed and searched like everything else. Organisations with an existing **Elasticsearch** index can connect it as an optional module. Admin sources can authenticate with **service accounts** (no personal login tied to an org-wide source), scanned documents are routed through **OCR** so image-based PDFs become searchable, and search itself got a quality pass — better ranking, stable paging, and **citation accuracy fixes** so references point exactly where they should. Managing content at scale got easier too: **bulk upload** goes straight to storage (faster and more reliable for big batches), and documents can be **archived or deleted in bulk**.

## Personal connections became real

Linking your own Outlook or Slack (Guide 13) went from preview to genuinely working: live search of your mail and messages, sign-ins that refresh themselves quietly instead of nagging you, and DM search that stays scoped to DMs.

## Sharper for admins; safer for everyone

Guardrail controls became **per-control**: each detector or category can be set to redact, block, or just log, individually (Guide 05). Governance, Monitoring, and Audit areas are now visible to admins only. A wave of security hardening shipped — stricter browser security headers, the app is blocked from search-engine indexing, audit logs record the true client address, and login forms now play properly with password managers. Your organisation's **branding is applied consistently across every device** from the server. Deployment-side, Google Cloud reached full parity with AWS (including customer-managed encryption keys and optional budget alerts), and every new deployment forces a password change on the very first admin login.

## The cadence itself

Four releases in seven days is the operating rhythm, not a one-off push: improvements arrive continuously in small, tested increments rather than big-bang upgrades. Guides 01–14 describe the platform *including* everything above — this page is just the changelog view.

---

*Sources: release notes v1.3.0 (2026-06-16), v1.4.0 (2026-06-17), v1.5.0 (2026-06-17), v1.6.0 (2026-06-22), read in full; cross-checked against the OSA board. Only user-visible changes are listed; internal refactors, test work, and CI changes are deliberately omitted.*
