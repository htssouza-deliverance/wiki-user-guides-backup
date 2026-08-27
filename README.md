# wiki-user-guides-backup

A point-in-time backup of the `User Guides` subtree in Base's **OS-Platform**
Docs collection, taken for [BASE-470](https://base.deliverance.ai) (see
`BACKUP-MANIFEST.md` for the full ticket analysis).

This is a **backup only** — it is not the fix. BASE-470 asks for these 30
pages to be either committed into `os-platform-wiki` and re-imported, or
moved to a collection that permits manual authoring. This repo exists so the
content isn't lost while that decision is made, and so it has *some*
version-controlled home in the meantime.

## Layout

```
pages/                  the User Guides subtree, mirrored by Diátaxis category
  README.md              folder page (root of the subtree, slug platform-explained-overview)
  tutorials/              T1, T2 + folder page
  how-to/                 H1–H6 + folder page
  explanations/           E1–E9 + folder page
  reference/               R1, R2, R2.1, R3, R4 + folder page
  archived/               the 3 ARCHIVED predecessor pages (08, 13, 15)
root/                    the 2 Base-only pages at the collection root (ticket's GWT #2)
  roadmap-h2-2026.md
  open-questions-log.md
duplicates/              hand-made pages that duplicate a repo file (ticket's GWT #3)
  running-local-with-licensing.md      vs local-development/local-licence-setup.md
  adding-a-licence-gated-feature.md    vs reference/adding-a-licence-gated-feature.md
```

Each file carries an HTML comment header with the source page's Base page ID,
slug, status, and last-edit version/author, so it can be traced back to the
live page.

## Provenance and caveats

- Pulled via the Base MCP `wiki2` connector on 2026-08-27, not the database —
  see the caveat below and in `BACKUP-MANIFEST.md`.
- HTML inline formatting (`<strong>`, `<em>`, `<code>`, `<a href>`) has been
  converted to Markdown; tables, code blocks, checklists, and block quotes are
  reproduced structurally. Nothing has been rewritten or summarized.
- The two `duplicates/` pages are **not** hand-authored User Guides content —
  their own version history (authors Karl King and Jess Waving, not Alex
  Smith) and content (engineering runbooks referencing real file paths) point
  to them being legitimate pages that happen to shadow files already in the
  repo. They're backed up here only because the ticket names them as
  duplicates needing resolution.
