# Prompt: Build a Per-Channel Writing-Voice Profile ✍️⚡

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-11-29
> **Works with:** Any AI assistant that drafts messages for you and can read examples of your own sent writing

## What this does

AI drafts have a tell: they sound the same everywhere. The email to your boss, the text to a friend, and the reply on a professional network all come out in the same flat, polite, slightly-too-long voice — a voice nobody actually writes in.

This prompt fixes that at the root. Instead of asking for "my tone," you have your assistant **study your real sent messages, per channel**, and build a written voice profile: one section per channel, with the actual rules your writing follows — how you open, how long your sentences run, what punctuation and shorthand you really use, what you never do. From then on, every draft is written against the profile for *that* channel, not a generic average of all of them.

## Before you start

- Gather examples of your own sent writing, per channel. Example channels: **Texts**, **Email**, **Professional network**. A few dozen sent messages per channel is plenty; more helps, screenshots and exports both work.
- Decide the approval rule up front (recommended): the profile powers **drafts only** — nothing sends without your exact approval of the final wording. See [Prompt: Draft-Only Messages](prompt-draft-only-messages.md).

## The prompt

```
Build me a per-channel writing-voice profile from my own sent messages,
and save it as a file I can reuse: writing-style/PROFILE.md

CHANNELS: Texts, Email, Professional network.
For each channel I will give you a sample of messages I actually sent.
Study ONLY the samples for that channel when writing that channel's section —
do not blend channels together.

For EACH channel, document:
- Openers: how I actually start messages (greeting, straight to the point, etc.)
- Length and shape: typical message length, sentence length, paragraph habits,
  whether I use lists for multi-part asks
- Tone markers: punctuation habits, capitalization, shorthand, humor —
  what I use, how often (roughly, e.g. "about 1 in 5"), and what it signals
- Sign-offs: how I end, or that I don't use a formal sign-off at all
- Never-do list: things that would instantly sound "not me" on this channel
- Decision style: where the main point goes (first line vs. built up to)

RULES:
- Describe what the samples actually show, not what "good writing" says.
  If I write in fragments in texts, the profile says so — it does not correct me.
- Where channels differ, say so explicitly ("Email: no shorthand.
  Texts: shorthand is normal."). The differences are the point.
- Quote short real examples from my samples to anchor each rule.
- Flag anything you are unsure about as UNSURE instead of guessing.

After you save the profile, use it for EVERY draft you write for me:
pick the section that matches the channel, draft against it, draft-only —
I approve the exact wording before anything sends.
When I correct a draft, update the profile in the same turn so the
correction sticks.
```

## Why it works

- **Per-channel is the whole trick.** Most people don't have one voice; they have three or four, and the wrong one in the wrong place is what reads as "AI wrote this." A single blended profile averages away exactly the differences that make a draft sound like you.
- **It's built from evidence, not vibes.** "Friendly and concise" produces generic output. "Opens with 'Hey [Name],', main point in the first line, numbered list for multi-part asks, no formal sign-off" produces *your* email.
- **The never-do list does heavy lifting.** Knowing what you'd never write catches more bad drafts than knowing what you would — it's a fast filter the assistant can check every draft against.
- **Corrections compound.** Because the profile is a file that gets updated when you fix a draft, you stop making the same correction twice. The profile gets more "you" every week.

## Using the profile day to day

- **Name the channel when you ask:** "Draft a text to Alex about Saturday" beats "draft a message" — the channel picks the profile section.
- **Keep the samples fresh.** Every few months, hand over a new batch of sent messages and ask for a refresh; voices drift, especially on fast channels like texts.
- **One profile, many assistants.** The file is plain Markdown — paste it into any AI tool you draft with and they all write in the same voice.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Drafts still sound generic | The profile is describing adjectives instead of behaviors — ask for a pass that replaces every adjective with an observable rule + a quoted example |
| One channel keeps borrowing another's habits | Your samples were probably mixed — re-supply clean per-channel samples and ask for that section to be rebuilt from scratch |
| Profile invents rules you don't follow | Point at the rule and ask it to show the sample messages that support it; delete any rule it can't anchor |
| It strips out your personality markers as "unprofessional" | Name them as intentional in the prompt ("these markers carry tone on purpose — keep them") and add them to that channel's rules |

## Notes

- Your sent messages are personal data. Build the profile with a tool you trust, keep the profile file where you keep your other private notes, and share a redacted version if you share it at all — see [Prompt: Sanitize Before You Share](prompt-sanitize-before-you-share.md).
- Pairs well with [Template: Standing Instructions](template-standing-instructions.md): the standing instructions say *how your assistant works*; the voice profile says *how you sound*.
- All channel names, counts, and examples in this guide are generic — substitute your own channels and samples.
