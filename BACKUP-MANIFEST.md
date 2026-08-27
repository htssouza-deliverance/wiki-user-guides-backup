# BASE-470 — ticket analysis and backup manifest

## The ticket

**BASE-470** — *OS-Platform Docs: 31 hand-authored `User Guides` pages sit
inside a GitHub-synced collection.*

The `User Guides` subtree in the `OS-Platform` Docs collection (Base
collection id `b6946e62-bd7c-41d3-a1ff-12ecee2ead93`, type `GITHUB_REPO`) is
native Base content organised by the Diátaxis framework. It has no
counterpart in `Deliverance-AI/os-platform-wiki` — it was hand-authored
(believed to be largely Alex Smith's work) inside a collection meant to be a
synced mirror of that repo. That's a problem because the content sits outside
code review, outside version history, and is unprotected if a future resync
is ever allowed to delete unmatched pages.

Acceptance criteria, condensed:

1. All 30 pages (see count discrepancy below) are either committed to
   `os-platform-wiki` and re-imported, or moved to a collection that permits
   manual authoring.
2. The same decision applies to two Base-only pages at the collection root:
   *Roadmap: Modules, Verticals & What's Coming (H2 2026)* (DRAFT) and *Open
   Questions Log — Platform Documentation*.
3. Two subjects that exist as both a hand-made Base page and a repo file
   resolve to exactly one copy: *Running Local with Licensing* (slug
   `untitled`) vs `local-development/local-licence-setup.md`, and *Adding a
   licence-gated feature* (slug `untitled-2`) vs
   `reference/adding-a-licence-gated-feature.md`.
4. The page list is re-verified against the database (`DocGithubSync`) before
   any page is moved, and any page carrying a `filePath` is treated as an
   orphan rather than Base-authored.
5. `deployment/dgx-spark.md`'s orphan page is explicitly **out of scope** —
   a separate finding.

## What this backup does and does not do

This repo backs up the content named in the ticket so nothing is lost while
the destination decision (commit-and-resync vs. move-to-manual-collection) is
made. **It does not resolve the ticket** — no pages have been moved, deleted,
or committed to `os-platform-wiki`, and no destination decision has been
made. That's a product/ownership call for Alex Smith and whoever owns
BASE-469 (the blocking ticket: *"should a GitHub-synced Docs collection block
manual page creates and edits?"*).

## Verification caveat (important — matches the ticket's own warning)

BASE-470 explicitly warns that the original audit read Base through the MCP
connector, whose **environment is unconfirmed** — a BASE-446 comment
describes the same root page id as being "on dev" — and instructs whoever
acts on the ticket to re-verify the page list against the `DocGithubSync`
database table first, checking for a `filePath` on any page (which would
make it an orphan, not Base-authored).

This backup was pulled through the same MCP `wiki2` connector — I do not have
direct database access, so **the `DocGithubSync` / `filePath` check named in
the ticket has not been performed**. The pages backed up here should still be
treated as "believed Base-authored, pending that confirmation," not as
settled fact. Whoever proceeds on the destination decision should run that
DB check before deleting anything.

## Page-count discrepancy found during this backup

The ticket title says "31 hand-authored pages" but its own itemized list
sums to **30**:

| Category | Ticket count |
|---|---|
| Folder pages (User Guides, Tutorials, How-To, Explanations, Reference) | 5 |
| Tutorials (T1–T2) | 2 |
| How-to (H1–H6) | 6 |
| Explanations (E1–E9) | 9 |
| Reference (R1, R2, R2.1, R3, R4) | 5 |
| Archived predecessors (08, 13, 15) | 3 |
| **Total** | **30** |

Walking the live collection's `parentPageId` tree from the `User Guides`
folder page (`49a6fc09-ed9a-4879-90b7-98eda78ab1d8`) independently confirms
**30** pages matching exactly this breakdown — no 31st page was found under
that subtree. All 30 are backed up under `pages/`.

This is exactly the kind of drift the ticket's own acceptance criteria #4
anticipates (re-verify before acting) — flagging it here rather than
silently "fixing" the ticket's count.

## What's backed up (34 files total)

- **30 pages** — the User Guides subtree itself (`pages/`), matching the
  ticket's itemized breakdown above.
- **2 pages** — the Base-only root pages named in acceptance criterion 2
  (`root/`).
- **2 pages** — the hand-made duplicate pages named in acceptance criterion 3
  (`duplicates/`). Their authorship (Karl King, Jess Waving — not Alex Smith)
  and content (engineering runbooks citing real file paths like
  `packages/licence-validator/src/hwid.ts`) suggest these are *not* part of
  the same hand-authoring problem as the other 30 — they read as legitimate
  pages that happen to shadow a repo file. Backed up here only because the
  ticket names them.

**Explicitly excluded**, per acceptance criterion 5: the `deployment/dgx-spark.md`
orphan page. Not backed up — it's a separate finding, out of scope for this
ticket.

## Next steps (not performed by this backup)

- [ ] Confirm authorship with Alex Smith.
- [ ] Run the `DocGithubSync` / `filePath` check against the database before
      treating any of these pages as safe to delete from Base.
- [ ] Resolve BASE-469 (does a GitHub-synced collection block manual
      edits?) — it blocks this ticket.
- [ ] Decide: commit these pages into `os-platform-wiki` and re-import, or
      move the whole subtree to a collection that permits manual authoring.
- [ ] Apply the same decision to the two root pages.
- [ ] Resolve the two duplicate pages to one copy each.
