# Versions, Backups, and Sharing

Revision changes files, and changed files need history. This file covers how to version a presentation, how to back it up, and how to share it without leaking work, personal data, or control.

## Why Versioning Matters

Every revision round can make the deck better or worse. Without version history, a bad edit cannot be undone, a good version cannot be found, and a team cannot tell who changed what. Versioning is not bureaucracy; it is the safety net that makes bold editing possible.

## Versioning Methods for Presentations

Choose a method that matches the team and the tool:

| Method | Works well for | Notes |
|---|---|---|
| Numbered files (v01, v02, final) | Small projects, learners | Cheap and clear; decide who owns the naming |
| Cloud version history | Browser editors and teams | Automatic, but check retention settings and export before the session ends |
| Versioned text source | Text-based decks (Markdown, reveal.js) | Use a version control system such as Git; each slide change is recorded and reversible |
| Named milestones | Long projects | Name versions by milestone ("structure-done", "audit-passed"), not only by date |

Whatever the method, the master copy and the delivery copy must be distinguishable, and the version in use should be recorded in the project notes.

## A Simple Deck Backup Rule

For a deck worth losing sleep over, keep at least:

- one working copy on the machine where editing happens;
- one copy in a different location (cloud, USB drive, or another computer);
- one export (PDF or PPTX) that represents the last verified version.

Update the backup after each completed revision round, not only at the end. A backup of the deck before the round is what makes the round reversible.

## Sharing Links: The Privacy Gap

Browser-based editors make sharing effortless and risk invisible. Teach these distinctions:

- a link is not a file; the file lives on a server that may retain it;
- "anyone with the link" means exactly that, and links are copied, pasted, and forwarded;
- unlisted is not private; unlisted is "hidden from search but visible to anyone with the link";
- editing permissions and viewing permissions are different; check which one the link grants;
- download control matters when the audience could forward the file;
- links expire only if the tool is configured to expire them.

Before sharing a draft, ask: who should see this version, who should edit it, and what happens to the link after the course ends?

## Personal Data in Shared Decks

A presentation can contain student work, grades, medical information, contact details, or unpublished research. Before any share, export, or link:

- remove identifiable people unless consent and policy permit their appearance;
- strip file metadata that reveals authors, locations, or device details;
- check that embedded notes and comments do not leak private remarks;
- treat draft comments from reviewers as internal, not audience material;
- follow the institution's data-protection rules (for example, student-privacy rules in the United States; see the [references](../references/standards-and-reading.md)).

## Sharing for Delivery

When the deck is final, choose the share method for the audience:

- **Editable file to a known collaborator:** send the master file directly, with version and date in the name.
- **Fixed file to a wide audience:** send a PDF and keep the PPTX private.
- **Web link for a live session:** set the least privilege that works, and plan for the link to expire or be revoked.
- **Public archive:** treat it like publication: verify rights, sources, accessibility, and personal data first.

## Version Log Template

Keep a one-line log beside the files:

```text
v03 2026-08-21 content audit complete; claim inventory stored
v04 2026-08-22 structure round; titles rewritten as claims
v05 2026-08-23 peer review round 1; notes triaged, 12 adopted
v06 2026-08-24 accessibility pass; alt text added; contrast fixed
v07 2026-08-25 export checked on classroom projector; delivery PDF generated
```

## Common Failure Modes

- **Editing the only copy.** One file, no history, and the undo buffer is the version control.
- **"Final_v2_really_final.pptx".** Naming drift hides which file is current.
- **Link sharing by default.** A draft shared with edit rights is a draft others can change or delete.
- **Backup of the wrong version.** Cloud autosave is not a backup of a deliberate milestone.
- **Metadata leftovers.** A public PDF still carrying the author's location and device details.

## When Versioning and Sharing Are in Place

Versioning is in place when the current file is identifiable, the previous milestone is recoverable, and the backup rule is followed. Sharing is in place when every share has a purpose, a permission level, an audience, and a planned end. The revision can then proceed without fear of losing work.
