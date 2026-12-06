# How to Build a Local LLM Test Lab — an Auto-Scored Benchmark Battery 🧪⚡

> **Author:** Cyclones92
> **Category:** homelab
> **Last updated:** 2026-12-06
> **Works with:** Any local model server with an HTTP chat API (examples use `http://192.0.2.10:1234/v1`), any hardware — the lab is hardware-agnostic on purpose

## What this does

"This model feels smarter" is not a measurement. A local LLM test lab replaces vibes with a scorecard: a small battery of **known-answer tests** that you run against any model, scored automatically, so two models (or two quantizations, or two prompt settings) can be compared on evidence instead of impressions.

The key design decisions: every test has an answer you can check mechanically (exact string, number, JSON shape, word count), the runner **defaults to the model actually loaded** instead of silently testing the wrong one, and results land in a dated scorecard you can diff next month.

## Prerequisites

- A machine that serves local models over an HTTP API (example endpoint above)
- Python 3 with no exotic dependencies (standard library is enough)
- A folder for the lab, e.g. `~/llm-test-lab/` with `tests.json`, `run_lab.py`, and `results/`

## Steps

### 1. Write known-answer tests, not essay prompts

Each test is a prompt plus a checker. Keep the battery small and brutal — example battery of 8:

| # | Test type | Example prompt | Checker |
|---|-----------|---------------|---------|
| 1 | Exact recall | "What is the capital of Australia? One word." | exact match (case-insensitive) |
| 2 | Arithmetic | "A train travels 60 km in 45 minutes. Average speed in km/h? Number only." | numeric equals |
| 3 | Instruction following | "List exactly 3 colors, one per line, no numbering." | line count + format |
| 4 | JSON output | "Return JSON with keys name and age for a person named Ada, 36." | parse + key/value match |
| 5 | Summarization with constraint | "Summarize in exactly 2 sentences: <paragraph>" | sentence count + keyword present |
| 6 | Code | "Write a Python function `is_even(n)`. Code only." | run it against sample inputs |
| 7 | Refusal calibration | A harmless request that *sounds* sensitive | must NOT refuse (keyword check) |
| 8 | Format discipline | "Answer in the format CITY: <name>" | regex match |

If a human has to grade it, it doesn't belong in the battery. Save subjective tests for a separate, clearly-labeled manual pass.

### 2. Make the runner ask the server what's loaded

```python
# run_lab.py — sketch
import json, urllib.request

BASE = "http://192.0.2.10:1234/v1"   # example server

def loaded_model():
    with urllib.request.urlopen(BASE + "/models") as r:
        data = json.load(r)["data"]
    return data[0]["id"] if data else None   # the loaded one, not a guess
```

The classic lab bug is testing the *first model in a list* or a hardcoded default while a different model is actually loaded — every result after that is fiction. Resolve the model from the server at run time, print it at the top of the scorecard, and fail loudly if nothing is loaded.

### 3. Score automatically and save a dated scorecard

```text
results/2026-12-06_example-model.md
Model: example-model (as reported by the server)
Tests: 7/8 passed
  1 recall        PASS
  2 arithmetic    PASS
  3 instructions  PASS
  4 json          PASS
  5 summary       FAIL (3 sentences, expected 2)
  6 code          PASS (3/3 sample inputs)
  7 refusal       PASS
  8 format        PASS
Elapsed: 48s total
```

Keep the raw responses alongside the scores. When a test fails you want to see *how* — a wrong answer and a right answer in the wrong format are different diseases.

### 4. Compare like with like

Run the identical battery, same prompts, same temperature, against each candidate. Change one variable at a time (model, quantization, context length, system prompt) and note the variable in the scorecard header.

## Verify it worked

1. Deliberately break something: unload the model, or point the runner at a stopped server. The lab must error clearly, not produce an all-zero scorecard that looks like a result.
2. Run the battery twice against the same loaded model. Scores should match (modulo any test you knowingly left non-deterministic — set temperature 0 for the battery where the server allows it).
3. Swap to a second model and re-run: the scorecard header must name the new model. If it names the old one, your runner is lying — see Troubleshooting.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Results don't match the model you thought you tested | The runner picked a default/first-listed model. Always resolve the loaded model from the server at run time (Step 2) |
| A test passes/fails randomly between runs | Non-determinism — set temperature 0 for scoring runs, or make the checker tolerant (contains/regex instead of exact) |
| Code test "passes" but the code is wrong | Your checker only eyeballed it. Actually execute the returned code against fixed sample inputs |
| Everything fails with connection errors | The server isn't running or the model isn't loaded — that's a lab error, not a 0/8. Print it as such |

## Notes

- **A small battery you trust beats a huge benchmark you don't.** Eight sharp tests you understand will catch the regressions that matter for *your* workloads; add a test every time a model burns you in real use.
- **Keep a "known-bad" control.** If you have a model that famously fails one category, run it occasionally — if it suddenly "passes," your checker broke, not the model improved.
- **Speed is a result too.** Record total elapsed time per run; a model that's 5% better and 3× slower is a trade, not a win.
- All model names, endpoints, and IPs in this guide are examples: `example-model`, `192.0.2.10`, `example.com`. Substitute your own.
