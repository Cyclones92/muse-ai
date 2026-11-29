# Prompt: Recurring Briefing Liveness Pass + Episode Memory 🔁⚡

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-11-29
> **Works with:** Any scheduled AI briefing, digest, or recurring narrated episode (podcast, audio briefing, morning summary)

## What this does

Recurring briefings rot quietly. The daily summary keeps announcing a deadline that was met last week, a trip that already happened, a task that was closed yesterday — because the briefing was assembled from a list that nobody re-checked. Listeners stop trusting it, then stop listening.

This prompt adds two defenses to any recurring briefing job:

1. **A liveness pass** — immediately before each episode is written, every candidate item is re-verified against its live source of truth. Closed, completed, cancelled, or past items are dropped, no matter how loudly they were flagged yesterday.
2. **Episode memory** — a persistent record of what past episodes actually covered, so the briefing doesn't re-announce the same item as "new" every day, and never resurrects a topic that was already closed on air.

Bake both into the briefing job's saved instructions once; every run after that inherits them.

## The prompt

```
Add these two standing rules to my recurring briefing job
(<briefing name>, running <cadence, e.g. daily>) and follow them
on every run from now on:

RULE 1 — LIVENESS PASS (run before writing each episode):
- Take the candidate item list for this episode.
- For EVERY item, check its live source of truth right now
  (the tracker, calendar, inbox, or system it came from) —
  not the copy in yesterday's notes.
- Drop any item that is completed, closed, cancelled, resolved,
  or whose date has passed, even if it was urgent yesterday.
- If an item's status changed materially (delayed, moved, new reply),
  brief the NEW status, not the old one.
- If you cannot verify an item, either say "unverified" out loud
  in the briefing or drop it — never present it as confirmed.

RULE 2 — EPISODE MEMORY (persistent, append-only):
- Keep an episode log file: one entry per episode with its date,
  the items covered, and how each item was framed
  (new / update / closing mention).
- Before writing, read the recent entries. An item already covered
  only returns if its status changed — framed as an update,
  never as a fresh announcement.
- Once an item has been covered as closed/completed, it never
  returns unless it genuinely reopens in the source of truth.
- After the episode is produced, append its entry to the log
  in the same run. No entry = the episode didn't happen,
  for memory purposes.

Start applying both rules on the next run, and show me the first
episode's liveness results (kept / dropped / changed) so I can
see the pass working.
```

## Why it works

- **Stale is the default failure mode.** Any item list decays the moment it's written. The liveness pass accepts that and re-checks at the last responsible moment — right before the briefing is produced, not when the item was first noticed.
- **"Check the source, not the notes" is the enforceable part.** Assistants love summarizing their own previous summaries, which is how a closed item gets briefed for a week. Naming the live source of truth per item breaks that loop.
- **Episode memory stops the other classic bug:** the same item announced as breaking news three days running. A simple append-only log turns "have I said this?" from a guess into a lookup.
- **The first-run report proves the mechanism.** Asking to see kept/dropped/changed once, up front, verifies the pass actually runs — after that it can work silently. (See also [Prompt: Verify Before You Claim It's Done](prompt-verify-before-you-claim-done.md).)

## Wiring it into a real job

- **Name each item's source of truth in the job itself.** Example: "deadlines → the task tracker; events → the calendar; alerts → the status page." The pass is only as good as these pointers.
- **Keep the log boring.** Date, items, framing — one short entry per episode, appended, never edited. If an entry was wrong, the next entry corrects it.
- **Let dropped items stay silent.** The liveness pass output is for the first-run check and for debugging. A normal episode shouldn't narrate everything it *didn't* include.
- **Failed verification is information.** If the source of truth is unreachable, that's worth one line in the briefing ("couldn't verify X today") — silently briefing the stale copy is the only wrong move.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Closed items still appear | The job is reading a cached list or its own notes — re-point it at the live source and make the pass a numbered step *before* scripting, not a note at the end |
| Same item announced as new daily | Episode memory isn't being read (or isn't being written) — check the log file exists and the run appends to it; both halves are required |
| Briefing got much shorter | Probably correct — a stale-heavy list shrinks a lot the first week. Check the dropped list once to confirm nothing live was cut |
| Liveness pass makes runs slow/fail | Scope the checks: verify only items that will actually be briefed, and treat an unreachable source as "unverified," not as a run failure |

## Notes

- Works for text digests and email briefings too — anywhere a recurring summary is assembled from a standing list.
- Pairs well with [Prompt: Daily Honest Notes](prompt-daily-honest-notes.md): honest notes catch what the *briefing* missed, the liveness pass keeps the briefing honest.
- All names, cadences, and examples in this guide are generic — substitute your own briefing and sources of truth.
