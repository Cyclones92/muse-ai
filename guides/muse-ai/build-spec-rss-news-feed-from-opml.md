# Build Spec: RSS News Feed From Your OPML 📰⚡

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-11-29
> **Works with:** Muse Spaces (web artifacts) with server actions and a scheduled refresh; any OPML export from an RSS reader

## What this does

Almost everyone who ever used an RSS reader has an OPML file — the export of every feed they ever subscribed to — sitting in a downloads folder, representing years of curation and doing absolutely nothing. This build spec turns that file into a **daily news Space**: it imports your feeds and their folders, fetches them on a schedule, and shows you only the last 24 hours, grouped the way you already organized them, with the junk filtered out and read items hidden.

No feed discovery, no algorithm, no "for you." Just your feeds, your groups, today's items.

## Features

- **OPML import as the source of truth.** Feeds arrive with their folder/group structure intact (example groups: `Must Read`, `Tech`, `Business`, `Food`). Duplicate feeds that appear in two groups are deduped to one subscription. Example scale: a dozen feeds or fifty — the design is the same.
- **Last 24 hours only.** The page is a daily briefing, not an archive. Older items roll off automatically; there is no unread-count guilt pile.
- **Grouped and collapsed by default.** Groups render as collapsible sections, collapsed on open — you expand the group you want, not scroll past the ones you don't.
- **Per-article summaries with the important part bolded.** Each item shows a 1–2 sentence summary; the key fact (a version number, a date, a name, a number) is bolded so a skim actually informs.
- **Junk filtering.** Promos, sponsored posts, "deal roundups," and near-duplicate items about the same story are filtered or folded before they reach the page — configurable per feed if one source is noisy.
- **Read state that gets out of the way.** Mark items read/favorite; read items hide automatically, with a "Show read articles" toggle (off by default) for when you need to find one again.
- **Dead feeds stay visible, labeled.** A feed that fails (blocked, moved, gone) is listed with its error state, not silently dropped — you decide whether to fix its URL, swap it, or remove it. The refresh reports how many feeds succeeded vs. failed.
- **Feed headers show the feed URL with a copy button** — so fixing or sharing a feed never means digging through settings.
- **Add-feed form** for new subscriptions, added to a group you pick.
- **Daily scheduled refresh** (example: early morning, before you wake up), plus a manual refresh button.

## The build prompt

```
Build me a fullstack Space called "News Feed" — a daily RSS reader
built from my own OPML export, which I'll provide.

IMPORT:
- Parse the OPML: every feed (title, feed URL, site URL) and its
  folder as its group. Dedupe feeds that appear in more than
  one group. Show me the import result: number of feeds,
  number of groups, feeds per group — before you build further.

PAGE:
- Show only items from the last 24 hours.
- Group items by my OPML groups. Groups are collapsible sections,
  collapsed by default, with the group name and item count
  in the header.
- Each article: source feed name, headline (link to the original,
  opens in a new tab), time published, and a 1–2 sentence summary
  with the single most important fact in bold.
- Filter out junk before display: sponsored/promo posts and
  duplicate coverage of the same story.
- Each article gets Read and Favorite buttons. Read articles are
  hidden automatically; a "Show read articles" toggle (default
  off) brings them back.
- Each feed's header shows its feed URL with a copy button.
- A feed that fails to fetch stays listed, labeled with its
  failure — never silently removed.
- An add-feed form: title, feed URL, group picker.

REFRESH:
- A server action that fetches all feeds, stores new items,
  and prunes items older than 24 hours (read/favorite state
  for pruned items can go with them, except favorites —
  keep favorites until I un-favorite them).
- Schedule it daily (I'll confirm the time) and add a manual
  Refresh button. After each refresh, record how many feeds
  succeeded and how many failed, and show that on the page.

DATA: tables for feeds (title, feed_url, site_url, group,
status, last_error) and items (feed_id, title, url, published_at,
summary, is_read, is_favorite).

STYLE: newspaper-clean. Serif headlines or strong sans, red or
accent-colored feed titles, comfortable reading width, light and
dark mode. This is a reading surface, not a dashboard.
```

## Why these details matter

- **Your OPML is the curation.** Feed discovery is the hard part of RSS and you already did it, possibly over years. Importing it wholesale — groups included — means the Space is *yours* on day one instead of another generic tech-news page.
- **24 hours only is the discipline.** An RSS reader that accumulates unread items becomes a guilt machine you eventually abandon. A page that is only ever "today" gets read daily and forgives a missed day completely.
- **Dead feeds labeled, not hidden** keeps the subscription list honest. Feeds die and move constantly; a refresh that reports "9 of 12 feeds OK, 3 failing" lets you fix URLs in one pass, while a silent drop means you quietly stop seeing a source you care about.
- **Read = hidden** makes the page shrink as you use it — the rare interface that rewards you for finishing.

## Verify it worked

1. Import numbers match the OPML: feed count, group count, per-group counts.
2. After a refresh: item timestamps are all within 24 hours; the success/failure feed counts are shown and add up to the total feed count.
3. Mark an article read: it disappears; toggle "Show read articles": it reappears, marked.
4. Check a deliberately bad feed URL (add a nonsense feed): it shows as failed/labeled after refresh, and the rest of the page is unaffected.

## Notes

- **Per-article extras compose well:** a "deep dive" action that saves a longer brief on one article, or a print-friendly card view for certain categories (like recipes), can be added per group without changing the core design.
- **Respect the sources:** fetch on a polite schedule (daily is plenty for most feeds), send a real user-agent, and cache — a reader that hammers small sites gets blocked, and blocked feeds are how you end up with a page of failures.
- All group names, feed counts, and examples in this guide are generic — substitute your own OPML.
