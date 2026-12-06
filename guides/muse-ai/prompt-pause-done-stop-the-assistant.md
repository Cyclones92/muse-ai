# Prompt: Make Pause / Done Actually Stop the Assistant ⏸️⚡

> **Author:** Cyclones92
> **Category:** muse-ai
> **Last updated:** 2026-12-06
> **Works with:** Any AI assistant that runs scheduled jobs, reminders, or recurring check-ins on your behalf

## What this does

Every heavy AI user eventually hits it: you tell the assistant a project is **paused** — or **done** — and the pings keep coming. The 9 AM reminder for the paused project. The weekly check-in for the finished one. Not malice: the assistant updated its *notes* but never touched the *machinery* — the scheduled jobs, reminders, and watches that actually produce the pings.

This prompt installs real semantics: **Pause** and **Done** are not moods, they are operations. Each one must find and change every piece of running machinery tied to the project, verify the change took, and report the evidence — not just agree that the project is paused now.

## The prompt

```
Adopt these standing rules for my projects, starting now:

WHEN I SAY "PAUSE <project>":
1. Find EVERY scheduled job, reminder, watch, and recurring check
   tied to that project — search by the project name and its
   known aliases/topics. List what you find before changing anything.
2. Disable (do not delete) each one, so Resume can bring them back.
3. Note the paused state, the date, and the list of disabled jobs
   in the project's record.
4. Report back with the actual list: job names + their new
   disabled state, confirmed by re-reading the schedule —
   not "done!" with no evidence.

WHEN I SAY "RESUME <project>":
1. Re-enable exactly the jobs that Pause disabled for it
   (use the list stored in the project record — do not guess,
   and do not enable unrelated jobs that happen to be off).
2. Confirm each one's next run time and report the list.

WHEN I SAY "DONE <project>" (or "close it", "we're finished with it"):
1. Same machinery hunt as Pause — every job, reminder, and watch.
2. Remove or permanently disable them (Done does not need a
   resume path; if I reopen the project later I'll say so).
3. Mark the project closed in its record, with the date.
4. Report the list of what was stopped, verified the same way.

GENERAL RULES:
- A status word from me is an instruction to change machinery,
  not just to update a note. If you find NO machinery for a
  project, say so explicitly — that's a valid result.
- Never claim Pause/Done worked until you've re-read the
  schedule and seen the new state with your own eyes.
- If a job is shared between projects, don't kill it for one
  project's Pause — tell me it's shared and ask how to handle it.
```

## Why it works

- **It names the failure mode.** Assistants default to updating memory because memory is what's in front of them. The prompt redefines the words: Pause *means* "disable the jobs," so there's nothing left to interpret.
- **Disable ≠ delete for Pause** preserves the whole setup. Resuming a project should be one command, not a rebuild — and Done keeping a different, permanent semantic keeps the two from blurring.
- **The stored disabled-list makes Resume exact.** Without it, "resume" becomes a guessing game about which jobs used to run. With it, it's a lookup.
- **Verified, not asserted.** Requiring a re-read of the schedule after the change catches the classic "I disabled it" that never actually saved. (See also [Prompt: Verify Before You Claim It's Done](prompt-verify-before-you-claim-done.md).)

## Setting it up well

- **Test it on a throwaway project first.** Create a dummy project with one harmless reminder, then run Pause → verify silence → Resume → verify it's back → Done. Watching the full cycle work once, on something that doesn't matter, is how you know the semantics are real before a project you care about depends on them.
- **Give projects one canonical name.** The machinery hunt is a search; a project known by three nicknames across six jobs will leak a ping somewhere. When you start a project, pick its name and use it in every job title.
- **Expect the first Pause to be archaeology.** Long-running projects accumulate jobs you forgot you created. The list Pause reports back is often the first complete inventory you've ever seen — keep it.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| A ping arrives for a paused project | A job was missed — its title doesn't contain the project name. Hunt by topic/alias too, disable it, and add the miss to the project record so the next Pause is complete |
| Resume brought back a job you'd retired on purpose | The stored disabled-list was stale. When you retire a job manually, strike it from the project's stored list in the same breath |
| Assistant says "paused" but the schedule shows the job still enabled | The change didn't save — require the re-read step; a status claim without schedule evidence doesn't count |
| Pausing killed a digest other projects feed into | Shared machinery — restore it, and split the jobs so each project owns its own, or mark the shared job clearly in every project's record |

## Notes

- Pairs with [Prompt: The Weekly System Audit](prompt-weekly-system-audit.md): the audit is where orphaned jobs for long-paused projects get caught if a Pause ever misses one.
- The same pattern generalizes beyond projects — "stop reminding me about X" should always mean *find and change the thing that produces the reminder*, never just "noted."
- All project names and examples in this guide are generic — substitute your own.
