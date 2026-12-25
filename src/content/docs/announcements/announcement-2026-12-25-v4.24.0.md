---
title: "Announcement 2026-12-25 — v4.24.0"
description: Breadcrumbs 4.24.0 — list indexes hold up to 10,000 items, rebuilds are much faster with Dendron notes, and locked views stay up to date.
---
## Breadcrumbs 🍞

**4.24.0** released today. List indexes can be ten times longer, rebuilds are much faster for some large vaults, and the graph and views stay up to date in more situations.

**Longer list indexes**

[Create List Index](/commands/create-list-index/) used to stop at about 1,000 items without telling you. It now lists up to 10,000. If a list reaches that limit, the notice says it may be incomplete, and you can build separate lists from notes lower down.

If you use the [API](/api/), `max_count` now defaults to 10,000, which is also its maximum. The other views have limits too, and they're now listed under [Traversal limits](/concepts/#traversal-limits).

**Much faster rebuilds with Dendron notes**

If you use [Dendron notes](/explicit-edge-builders/dendron-notes/) and have a large folder, rebuilds are far quicker. In a test vault with 4,000 notes in one folder, a rebuild went from about 2.7 seconds to 30 milliseconds. With the default settings, speed is about the same as before.

**Locked views stay up to date**

A locked [Tree](/views/tree-view/) or [Matrix](/views/matrix-view/) view now updates when the graph changes, and keeps the rows you closed. If you rename the note it's locked to, the lock follows.

**Also fixed**

- Notes you create, rename or delete during a rebuild are no longer lost.
- Renaming a note to a name that other notes already link to keeps those links attached.
- The Tree and Matrix sidebar icons no longer show "Plugin no longer active" after Obsidian starts.
- Closing the Tree search clears its filter.
- [Codeblocks](/views/codeblocks/) recover once the cause of an error is fixed.
- If Dataview is enabled but never becomes ready, the graph is now built after 30 seconds.
- On Obsidian 1.16, settings pages work in their own window on phones, and "Copy link" on a Breadcrumbs link copies the right link.

---

Update via the Obsidian community plugin browser or download from the [4.24.0 release](https://github.com/michaelpporter/breadcrumbs/releases/tag/4.24.0). The 4.24 line requires Obsidian 1.14 or newer.
