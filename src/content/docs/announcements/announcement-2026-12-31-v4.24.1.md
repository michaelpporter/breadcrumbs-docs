---
title: "Announcement 2026-12-31 — v4.24.1"
description: Breadcrumbs 4.24.1 — trails no longer disappear when you close and reopen a note.
---
## Breadcrumbs 🍞

**4.24.1** released today. It fixes two problems that made trails go missing from open notes.

**Trails come back when you reopen a note**

If you closed a note and opened it again, its [trail](/views/trail-view/) could disappear and stay gone until you restarted Obsidian. Breadcrumbs was still running the views of notes you had closed, and they got in the way of new ones. They also logged a "Revision mismatch" error on every rebuild. Closed notes are now cleaned up properly.

**Excluded folders no longer affect other notes**

Having a note from one of your [excluded folders](/explicit-edge-builders/#excluded-folders) open could hide the trails of your other open notes. Those trails now show as normal. The excluded note shows your **No Path Message**, or nothing if you left that setting blank.

Thanks to everyone who reported the missing trails and helped track down the cause.

---

Update via the Obsidian community plugin browser or download from the [4.24.1 release](https://github.com/michaelpporter/breadcrumbs/releases/tag/4.24.1). The 4.24 line requires Obsidian 1.14 or newer.
