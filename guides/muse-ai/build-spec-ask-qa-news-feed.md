# Build Spec: Ask Q&A Over Your Own News Feed ❓⚡

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-12-06
> **Works with:** A personal news-feed Space (see [Build Spec: RSS News Feed From Your OPML](build-spec-rss-news-feed-from-opml.md)) plus a scheduled job for answer delivery

## What this does

A personal news feed answers "what happened?" This build adds the follow-up: **an Ask button on every article** — you tap it, type the question the headline raised ("what does this change actually do?", "is this the same bug from last month?"), and a researched, sourced answer is **delivered back to that article** a few minutes later, attached where you'll see it next time you open the feed.

The key design choice is **asynchronous delivery**. A real answer means fetching sources and reading them — that takes minutes, not a spinner's worth of patience. So the button doesn't block: it files the question, you keep reading, and a background job does the research and posts the answer onto the article card.

## Features

- **Ask button on every article**, opening a small question box pre-filled with the article's title and link as context.
- **Question queue as data.** Each question is a record: article, question text, asked-at, status (pending / answered / failed), and the answer when it lands.
- **Background answer job** (example cadence: every 15 minutes) that picks up pending questions, researches them against live sources, and writes the answer back. One question per run at most, so a burst of questions drains steadily instead of stampeding.
- **Answers live on the article.** The answer renders on the article card in the feed — question, answer, and source links — not in a separate inbox you'll never check.
- **Sourced or silent.** An answer must cite the pages it used. If the research can't find a solid source, the status becomes "couldn't verify" with a one-line note — never a confident guess wearing a citation costume.
- **Duplicate guard.** Asking the same question on the same article twice returns the existing answer (or its pending state) instead of queueing a twin.

## The build prompt

```
Extend my news-feed Space with an Ask Q&A feature:

ON THE FEED:
- Add an "Ask" button to every article card. It opens a small
  input pre-filled with context: the article title and its URL.
  I type my question and submit.
- Submitting creates a question record (article_id, question,
  asked_at, status=pending) and shows "Answer pending" on the card.
- When an answer exists, render it on the card: my question,
  the answer text, and its source links. Long answers collapse
  with a "show more" toggle.
- If I ask the same question on the same article again, show me
  the existing answer/status instead of creating a duplicate.

DATA: a questions table (id, article_id, question, asked_at,
status, answer, sources, answered_at, note).

THE ANSWER JOB (build the scheduled-job instructions, I'll
confirm the cadence — suggest every 15 minutes):
- Find the oldest pending question. If none, exit silently.
- Research it: open the article, then search for and read
  primary/authoritative sources for the actual question.
- Write a direct answer (verdict first, then the evidence),
  with source URLs. Save it to the question record,
  status=answered.
- If no solid source can be found: status=failed, note="couldn't
  verify", one line on why. Never fabricate an answer.
- Process at most ONE question per run.
- Silent on success — the answer appearing on the card is the
  notification. Report only if the job itself errors repeatedly.

STYLE: the Q&A block should look like part of the article card
(a quiet inset, accent border), not a chat window. Light and
dark mode.
```

## Why these details matter

- **Async is the honest architecture.** Research-grade answers take minutes. A synchronous "Ask" button either times out, or quietly degrades into a one-paragraph guess from the headline alone. Filing the question and delivering the answer to the article respects both the reader's flow and the answer's quality.
- **The answer belongs to the article.** Questions are asked *in context* — the follow-up only makes sense next to the story that prompted it. An answers inbox separates the two and guarantees you'll never re-read either.
- **One per run is a feature.** Rate-limiting the background job keeps costs predictable, keeps source sites un-hammered, and means the oldest question — usually the one you care about most — goes first.
- **"Couldn't verify" is a valid answer state.** A Q&A system that always answers teaches you to distrust it. One that visibly declines when sources are thin earns trust for the times it does answer.

## Verify it worked

1. Ask a question with a known, checkable answer on a test article. Within one job cycle it should appear on the card, with source links that actually support it.
2. Ask the same question again — you get the existing answer, and the queue count doesn't grow.
3. Ask something deliberately unverifiable (a rumor with no coverage). The card should end up "couldn't verify," not answered.
4. Ask three questions in a row: they drain one per job run, oldest first.

## Notes

- **Question quality compounds.** The job gets better raw material when your question names what you actually want to know ("does X affect Y?") versus a bare topic. The pre-filled article context does the rest.
- **Answers age.** An answer researched today can be stale next month; the `answered_at` stamp on the card is what keeps an old answer from masquerading as current.
- **Works beyond news.** The same pattern — ask in context, async research, answer delivered back to the item — fits a reading list, a research inbox, or a document library.
- All cadences, examples, and names in this guide are generic — substitute your own feed and schedule.
