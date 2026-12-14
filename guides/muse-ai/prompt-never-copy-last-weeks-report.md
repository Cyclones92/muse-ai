# Prompt: Never Copy Last Week's Report 📋🚫

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-12-13
> **Works with:** Any recurring report an AI writes on a schedule — weekly audits, status roundups, watch lists, digests

## What this does

Recurring reports have a quiet failure mode: this week's report gets assembled by editing last week's. Items that were fixed weeks ago ride along as "still open," because nobody re-checked them — the copy *looked* authoritative. Readers act on ghosts, and the report's credibility dies.

This prompt is a freshness rule you bake into the recurring job's saved instructions once. Every run after that re-verifies from the live source, treats the previous report as a checklist only, and labels anything it could not re-check as UNVERIFIED instead of repeating the old verdict.

## The prompt

```
Add this freshness rule to my recurring report job
(<report name>, running <cadence>) and follow it on every run:

FRESHNESS RULE — NO COPYING, EVER:
- Last run's report is a CHECKLIST of things to re-check,
  never a source of findings. Do not copy, paraphrase, or
  carry forward any finding, status, or verdict from it.
- For EVERY item on the checklist, re-check the live source
  (the system, page, file, or account it came from) during
  THIS run, and report only what you observe now.
- An item that no longer reproduces is CLOSED — say so in
  one line and drop it from future checklists.
- An item you could not re-check this run is labeled
  UNVERIFIED — never "still open." Say what blocked the check.
- New findings come only from this run's own checks.
- Before writing the report, run a self-check: for each
  finding, name the live source you checked and when.
  If you can't, the finding doesn't ship.

Apply this starting with the next run.
```

## Why it works

- **It attacks the actual mechanism.** Stale findings don't survive because the AI is lazy; they survive because the previous report is the easiest input to summarize. Naming it a checklist — an input to *verify*, not to *repeat* — breaks the loop.
- **UNVERIFIED is the honest middle state.** Without it, an unchecked item gets silently promoted to "still open," which is a claim nobody made on purpose.
- **The pre-write self-check makes it enforceable.** "Name the source and time for each finding" is a test the run can pass or fail, not a vibe.

## Variations

- **Stricter:** require the report to include a "closed since last run" section, so fixes get visible credit and the checklist visibly shrinks.
- **Watch lists:** apply the same rule to prices and availability — a listing seen last week is a lead to re-check, not a fact to repeat.
- **Audits:** pair with a severity rule — a finding that cannot be re-verified two runs in a row gets escalated as a coverage gap, not carried as a finding.

## Notes

- Bake the rule into the job's saved instructions, not a one-off chat message — recurring jobs don't remember chats.
- All names and values in this prompt are placeholders — substitute your own report and cadence.
