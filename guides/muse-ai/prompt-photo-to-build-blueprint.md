# Prompt: Photo to Printable Build Blueprint 📸🪵

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-12-13
> **Works with:** Any AI assistant that accepts photo uploads (furniture, shelving, garden builds, shop projects)

## What this does

You see a stepped plant stand, a bench, a storage rack in a shop or a photo online and think "I could make that." The gap between the photo and the project is the plan: dimensions, a cut list, what to buy, in what order. This prompt turns one photo into a printable build sheet an AI can generate in one pass — diagram, cut list, tools, steps, and scaling notes — so the project starts at the saw, not at a blank page.

## The prompt

```
Here is a photo of a wooden build I want to make.
Turn it into a printable build blueprint:

1. DIAGRAM: a simple labeled diagram (ASCII or a described
   drawing) showing the overall shape, with the key
   dimensions marked — overall width, height, depth, and
   the dimensions of each distinct part.
2. ESTIMATED DIMENSIONS: infer real-world dimensions from
   proportions and any reference objects in the photo.
   State your assumed overall size clearly, and flag every
   dimension that is a guess.
3. CUT LIST: every piece — quantity, length, width,
   thickness, and material (e.g. "2×4 pine", "3/4 in
   plywood"). Group cuts so I can work from the list at
   the saw without re-reading the plan.
4. MATERIALS & HARDWARE: boards to buy (with the standard
   lumber sizes that cover the cut list with least waste),
   screws/fasteners, and finish.
5. TOOLS: what the build actually needs — flag anything
   beyond a basic home shop (circular saw, drill, sander,
   clamps, square, tape).
6. STEPS: numbered assembly order, with the step where a
   mistake is hardest to undo called out.
7. SCALING NOTES: how to make it bigger or smaller —
   which dimensions scale freely and which are fixed by
   lumber sizes, joinery, or stability.

Format it as a one-to-two-page build sheet I can print
and take to the shop. Where the photo hides a detail
(the back, the joinery), say so and give the simplest
standard solution instead of inventing a fancy one.
```

## Why it works

- **The cut list is the deliverable.** Inspiration photos fail as projects because nobody converts proportions into boards. Asking for the cut list — grouped for the saw — forces the conversion.
- **Flagged guesses keep it honest.** Dimensions inferred from a photo are estimates; making the AI label them means you measure twice on the guessed ones and trust the structural ones.
- **Scaling notes protect stability.** Not every dimension scales — shelf spans sag and tall pieces tip. Naming which dimensions are fixed by physics vs. free by taste prevents the classic "I doubled it and it wobbles."

## Variations

- **With a target size:** add "Scale it to fit a space 48 in wide × 36 in tall" — the blueprint works to your wall instead of the photo's.
- **From multiple photos:** send front, side, and back shots; the hidden-detail guesses mostly disappear.
- **Budget pass:** follow up with "Rework the cut list to use only 2×4s and one sheet of plywood" for a cheapest-possible version.

## Notes

- Print the cut list, not the whole chat — the sheet is designed to get sawdust on it.
- Verify any load-bearing design (seating, shelving for heavy items) against standard span tables before building; a photo-derived plan is a starting point, not engineering.
