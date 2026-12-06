# How to Prototype in a Space, Then Ship It Standalone 🚀⚡

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-12-06
> **Works with:** Muse Spaces (web artifacts) for the prototype; any plain runtime (Python, a static page, a small script) for the standalone handover

## What this does

The fastest way to design a work tool is to build it where your AI can see and iterate on it live — a prototype in a Space, refined over a few conversations until the *shape* is right. The mistake is stopping there: a tool that only runs inside your AI account helps exactly one person.

This workflow is the full arc: **prototype in a Space with sample data → freeze the design → hand over a standalone package** (a script, a small app, a zip with a README) that anyone can run without your AI, your account, or you. The Space is the workbench. The standalone package is the product.

## Prerequisites

- A tool idea with a real user who isn't you (a teammate, a community, future-you on a different machine)
- Sample data that exercises the tool — **sample data only** in the prototype, never real private data
- A target runtime for the standalone version, picked early (see Step 3)

## Steps

### 1. Prototype in a Space, against sample data

Build the tool as a Space with the real interactions — forms, tables, actions, the actual workflow — but feed it invented sample records. The point of the prototype is to discover the design: which fields matter, which button is in the wrong place, which edge case the user hits on day one. That discovery is 10× faster with a clickable thing than with a spec document.

Iterate until the *user* says the shape is right — not until it looks impressive. A prototype that demos well and works awkwardly is a failed prototype.

### 2. Freeze the design, in writing

Before porting, write down — in the prototype's own notes or a one-page spec:

- What the tool does, in 3–5 sentences
- Its inputs and outputs, exactly (file formats, fields, sample examples)
- The rules it applies (validation, calculations, what counts as an error)
- What it deliberately does **not** do

This frozen spec is the contract the standalone version is built and tested against. Without it, the port becomes a second, divergent design project.

### 3. Pick the dullest runtime that works

Standalone means *runs where the user already is*, with nothing of yours required:

| Tool shape | Good standalone runtime |
|------------|------------------------|
| Data crunching, reports | A single Python script (+ a double-click wrapper if the user isn't technical) |
| Forms / dashboards | A static HTML file or tiny local web app — no server, no account |
| Scheduled checks | A script + the OS scheduler the user already has |

Rule of thumb: if the handover requires the recipient to create an account, install a platform, or ask you for a key, it isn't standalone yet.

### 4. Port, don't redesign

Rebuild the frozen design in the standalone runtime, reusing the prototype's logic and wording wherever possible. Resist improvements during the port — every "while I'm at it" change is an untested difference between the thing the user approved and the thing they receive. Improvements go in a v2 list.

### 5. Test the standalone against the prototype

Run both on the same sample inputs. Outputs must match (or differ only in ways you wrote down and accepted). Then hand the package to the actual user and watch the first run — the environment you didn't test (their paths, their file versions, their permissions) is where standalone tools go to die.

### 6. Hand over a package, not a file

```text
example-tool/
  README.md          ← what it does, how to run it, example included
  example-tool.py    ← the tool
  sample-input.csv   ← the sample data from the prototype
  sample-output.csv  ← what a correct run produces from that input
```

The sample input/output pair is the user's self-test: if their run reproduces the sample output, their setup is right. Most "it doesn't work" reports die right there.

## Verify it worked

1. A fresh machine (or a clean folder/profile) runs the package from the README alone — no help from you.
2. The sample input produces the sample output, byte-for-byte where the format allows.
3. The recipient has run it on *their* real task once, not just the sample.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Prototype works, standalone "feels different" | An unlogged redesign crept into the port — diff behavior against the frozen spec and reconcile to the spec |
| Works on your machine, fails on theirs | Environment assumptions (paths, versions, locale). Make paths relative/configurable and print the assumed versions at startup |
| Recipient keeps coming back to your Space version | The standalone is missing the one feature they actually use — that's real requirements data; port that feature, then re-freeze |
| Prototype accidentally contains real data | Stop, rebuild the prototype with sample data, and treat the real data copy as sensitive until deleted — prototypes get shared, screenshotted, and demoed |

## Notes

- **Sample data is a hard rule, not a preference.** The prototype lives in your AI workspace, gets iterated on by agents, and may be shown to people. Real private data in a prototype is exposure with extra steps.
- **Keep the prototype after shipping.** It's your design lab for v2 — change the shape there, re-freeze, re-port. The standalone stays stable for its users in the meantime.
- **Not every prototype deserves a port.** If the only user is you and the Space version works, shipping standalone is ceremony. The port earns its keep when someone *else* needs the tool.
- All tool names, paths, and examples in this guide are generic — substitute your own.
