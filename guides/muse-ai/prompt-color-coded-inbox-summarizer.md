# Prompt: Color-Coded Inbox Summarizer 🎨📥

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-12-13
> **Works with:** Any AI assistant or agent with access to your inbox (built-in mail agents, Copilot-style inbox agents, or an assistant with a mail connector)

## What this does

Most inbox summaries quietly fail the same way: they cover the "important-looking" mail and skip the rest, so you never know what you didn't see. This prompt demands the opposite — **every thread**, sorted into a color code you can triage at a glance, with detailed summaries, actions called out, and attachments as links. Long inboxes are processed in paginated batches with explicit pause/continue checkpoints, so nothing gets dropped when the output gets long.

## The prompt

```
Run my Inbox — full summarizer pass. Rules:

SCOPE:
- Inbox folder only, top level. EVERY subject thread,
  regardless of sender — people, newsletters, automated
  mail, support tickets, vendors, no-reply senders.
  Do not pre-filter by "importance." I will triage;
  your job is complete coverage.

FORMAT — one compact entry per thread:
- Start each entry with a color circle for its class:
  🔴 Flagged (always first, before everything else)
  🟡 Needs my reply or action
  🔵 Support ticket / case thread
  🟢 FYI — no action needed
- Subject in bold, then a detailed summary: no length
  limit, leave out nothing important — who wants what,
  by when, and what state it's in.
- "Actions Needed" in bold red text when I owe something.
- Attachments listed as links by filename — never
  re-attached or pasted inline.

PAGINATION:
- Work in batches of 25 threads. At the end of each
  batch, stop and print PAUSED with the batch range
  covered and what remains. Continue only when I say
  CONTINUE. Never silently truncate — if you stopped,
  say where and why.

Start with the most recent batch and work backwards
until I say stop.
```

## Why it works

- **Complete coverage is the feature.** Triage only works if the list is everything. By explicitly including newsletters, no-reply senders, and automated mail, the prompt removes the assistant's discretion to skip — the exact place things fall through.
- **The color code front-loads the decision.** Flagged first, then what you owe, then tickets, then FYI — you can stop reading at the boundary of your available time and know what you left.
- **Pagination with checkpoints beats one giant answer.** Long outputs get truncated silently by most tools. A PAUSED/CONTINUE protocol makes the stopping point explicit and resumable.

## Variations

- **Time-boxed:** "Run my Inbox — last 7 days" for a weekly pass; go deeper in chunks ("the 7 days before that") as needed.
- **HTML report:** ask for the same entries rendered as one HTML file per batch — color-coded, searchable, and readable on a phone.
- **Reminder hook:** add "for every 🔴 and 🟡 item with a deadline, propose a reminder with date and time for my approval" — proposals only, nothing set without your OK.

## Notes

- This is a read-and-summarize workflow. Sending, deleting, or filing mail stays a separate, explicitly approved step.
- All senders and values in this prompt are generic — no real addresses or names are needed for it to work.
