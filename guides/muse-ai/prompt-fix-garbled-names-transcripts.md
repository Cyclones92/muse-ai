# Prompt: Fix Garbled Names in Transcript Summaries 🗣️🔍

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-12-13
> **Works with:** Any AI summary of a meeting, call, podcast, or voice-note transcript

## What this does

Speech-to-text is worst at exactly the details summaries depend on most: names. It will confidently render an unfamiliar product name as a common word, turn one person's name into another's, and misattribute who built or said what. A summary then repeats the garbled version with total confidence — and anything forwarded or acted on inherits the error.

This prompt adds a verification pass: names and attributions in a transcript summary get checked against the transcript itself, and anything uncertain gets flagged instead of trusted.

## The prompt

```
Before you finalize that summary, run a name-and-attribution
verification pass:

1. Extract every proper name in your summary — people,
   products, companies, projects, tools.
2. For each one, find it in the transcript. Speech-to-text
   garbles names in predictable ways: unfamiliar names get
   swapped for common words, and similar-sounding names get
   merged. If the transcript's spelling looks like a garble
   of a name that appears elsewhere (a speaker label, an
   earlier clear mention, the meeting invite), use the
   verified spelling and note the correction.
3. Check every attribution: "X built Y", "X said Z",
   "X owns that task." Confirm the transcript actually
   supports who did and said what. Minor segments get
   demoted in summaries — don't let a side comment become
   the headline, and don't credit the loudest speaker with
   someone else's point.
4. Anything you cannot verify from the transcript goes in
   a "Flagged — unverified" list at the end of the summary
   with your best guess and why it's uncertain. Never
   silently promote a guess into the summary body.
5. Known failure pattern to watch for: the summarizer
   hedges on unfamiliar product names but trusts garbled
   person names. Reverse that instinct — person names are
   the highest-risk tokens in the transcript.

Return the corrected summary with the flagged list.
```

## Why it works

- **Names are load-bearing.** A summary with a wrong date is annoying; a summary that credits the wrong person or names the wrong product gets forwarded, filed, and acted on.
- **The transcript is the source of truth, not the summary.** The pass forces a second look at the raw text specifically hunting for the tokens most likely to be wrong.
- **Flagging beats guessing.** An explicit "unverified" list keeps uncertainty visible instead of laundering it into confident prose.

## Variations

- **Standing rule:** add "run the name pass on every transcript summary" to your assistant's standing instructions so you don't have to ask each time.
- **Known-names list:** keep a short glossary of the names your transcripts garble most (your team, your tools) and paste it with the prompt — recognition improves dramatically.
- **Forwarding check:** run the pass again on any summary you're about to send to someone else; the cost of a wrong name is highest outside your own notes.

## Notes

- This catches garbles the transcript itself contains clues for. If a name appears once and nowhere else, flagging — not fixing — is the correct outcome.
- All names in this prompt are generic placeholders.
