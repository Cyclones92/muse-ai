# Build Spec: Tabbed Start Page 🧭⚡

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-11-29
> **Works with:** Muse Spaces (web artifacts) — static page, no server needed

## What this does

Everyone has a start page somewhere — a links page, a bookmarks folder tree, a "new tab" page — that grew organically into several pages of links nobody can find anything in. This build spec turns that pile into **one Space with all your link pages as tabs**: click a tab, see that page's link blocks, click a link, done. It's the page you actually open every day, rebuilt where your assistant can maintain it for you.

The spec includes the two details that make it trustworthy: the tab counts are **verified against the source** (the page tells you exactly how many links it holds, and that number is checked, not estimated), and links are grouped in movable blocks so you can re-order your own page without editing code.

## Features

- **One tab per original page.** Example pages: `Daily`, `Work`, `Reading`, `Projects`, `Tools`, `Fun` — use your own page names. The first tab is the one you open most.
- **Link blocks inside each tab.** Each original page's sections become blocks (a heading + its links). Blocks can shift left/right (or up/down) with small arrow buttons, so the layout is yours to rearrange — the order is saved as part of the page's state.
- **Verified link counts.** Header shows the total link count and each tab shows its own count. At build time these are checked against the source export — if the source says a page has 120 links, the tab holds 120 links, and any mismatch is a build failure, not a rounding error.
- **Search across all tabs** (nice-to-have): one search box that filters links by title and URL across every page, so the tab structure never becomes a hiding place.
- **Static and instant.** No database, no refresh job — the links are baked into the page. It loads fast and works offline-ish; updating it means asking your assistant to edit the page.
- **Light/dark aware**, readable at a glance, big enough tap targets for a phone — a start page gets opened on every device you own.

## The build prompt

```
Build me a static Space (single page, no database, no server actions)
called "Start Me" — a tabbed start page holding all my link pages
in one place.

SOURCE: I will give you my current start-page export (or the pages
themselves). Import EVERY link from it — do not sample, summarize,
or drop "duplicates" that live on different pages.

STRUCTURE:
- One tab per source page, in the source's order, labeled with the
  page's name and its link count: "Daily (120)".
- Inside each tab, keep the source page's sections as blocks:
  a block heading plus its links, in the source's order.
- Every block gets small ← → buttons that swap it with the
  neighboring block; persist the block order in the Space's
  saved state so my arrangement survives reloads.
- A header with the total link count across all tabs.

VERIFY BEFORE YOU CALL IT DONE:
- Count the links in the source, per page and in total.
- Count the links you built, per tab and in total.
- The numbers must match exactly. Show me both sets of numbers.
  A mismatch means links were lost in the import — fix it,
  don't explain it away.

LINKS: every link opens in a new tab (target="_blank",
rel="noopener noreferrer") — clicking through must never
navigate away from my start page.

STYLE: clean and fast. Sans-serif, generous spacing, blocks as
cards with a subtle border, tabs as a clear segmented control.
Light and dark mode via prefers-color-scheme. No hero section,
no marketing copy — this is a tool I open 20 times a day.
```

## Why these details matter

- **Counts verified against the source** is the difference between a migration and a hope. Link collections are exactly the kind of data that loses 10% in a copy-paste without anyone noticing — until the day you need the one that vanished. Demanding both numbers, per tab and total, makes loss impossible to hide. (Same principle as [Prompt: Verify Before You Claim It's Done](prompt-verify-before-you-claim-done.md).)
- **Tabs, not one long page.** Your source pages were separate for a reason — they're different modes (work vs. home vs. reading). Keeping them as tabs preserves that mental model while removing the "which page was that on?" hunt.
- **Movable blocks** mean the page adapts to you over time without a rebuild. The block you promote to the front is the block you use most *now*, not the block that mattered the day the page was built.
- **Static is a feature.** A start page must never be "down for refresh." Baked-in links + saved block order is the entire state — there's nothing to break.

## Verify it worked

1. Open each tab: its count matches the source page's count, and the header total equals the source total.
2. Spot-check a few links per tab, including the first and last in a block — the ends are where imports usually drop items.
3. Move a block with its arrow buttons, reload the page: the new order persisted.
4. Click any link: it opens in a new tab and the start page is still there when you come back.

## Notes

- **Adding links later:** just ask your assistant to add the link to a named tab/block and re-verify that tab's count (+1) in the same edit.
- **Pruning is a feature too.** A start page you trust gets pruned — when a tab's count only ever grows, schedule yourself a pass to delete dead links and re-verify.
- If you also keep a hub of your assistant's own Spaces, that's a different page with different link rules — see [Build Specs: All My Spaces + Daily Posts](build-specs-all-my-spaces-and-daily-posts.md).
- All page names, counts, and examples in this guide are generic — substitute your own pages and links.
