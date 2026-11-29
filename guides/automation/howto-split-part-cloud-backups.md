# How to Back Up Large Files to the Cloud in Split Parts 💾⚡

> **Author:** Cyclones92
> **Category:** automation
> **Last updated:** 2026-11-29
> **Works with:** Any large archive (example: a ~1 GB backup zip) and any cloud drive that accepts regular file uploads

## What this does

Cloud uploads of very large single files fail in an annoying way: the transfer runs for minutes, dies near the end (a server timeout, a stream reset), and leaves you with **no new backup at all** — while the drive still shows the old copy, so everything *looks* backed up. Repeat that a few days in a row and your "daily backup" is quietly days stale.

The fix is structural, not retry-shaped: **split the archive into fixed-size parts (example: 400 MB), upload each part as its own file, update the parts in place on later runs, and verify every part's size on the server before calling the backup current.** Each part finishes fast enough to stay well inside upload timeouts, and a failed part can be re-sent without redoing the whole file.

## Prerequisites

- A backup archive worth protecting (examples use `backup-latest.zip`, ~1 GB)
- A cloud drive folder for the backup, reachable by your upload tool
- A small state file recording the server-side file IDs of the current parts, in order (example: `drive-state.json`)
- `split`, `cat`, and `sha256sum` (standard on Linux/macOS)

## Steps

### 1. Split the archive into parts

```bash
mkdir -p split-parts/
split -b 400M backup-latest.zip split-parts/backup-latest.zip.part
# produces: backup-latest.zip.partaa, .partab, .partac, ...
# rename/number them in order if your tooling prefers: .part0, .part1, .part2
ls -l split-parts/   # part sizes must sum to the original file's size
```

Every part except the last is exactly the split size — that's your first sanity check.

### 2. Upload each part as its own file

- Upload parts in order. Keep each part's server file ID, in order, in your state file:

```json
{ "part_ids": ["<id-part0>", "<id-part1>", "<id-part2>"] }
```

- On the **first** run these are new files. On **later** runs, update each part file *in place* using its recorded ID — don't create duplicates with the same name.

### 3. Verify every part before calling it done

```bash
# For each part: compare the server-reported size with the local part size.
# ALL parts must match. One unverified part = the backup is NOT current.
```

This is the step that makes the whole scheme trustworthy. An upload tool saying "done" is not verification; the server reporting the exact byte size for every part is.

### 4. Handle the part count changing

Archives grow and shrink. If today's backup splits into fewer parts than yesterday's:

- Update the parts that still exist, in place.
- **Delete the leftover higher-numbered parts** from the server, and trim their IDs from the state file.
- If it splits into *more* parts, upload the new ones and append their IDs.

A stale extra part left behind will corrupt a future restore (it would be joined onto the end of a newer archive).

### 5. Document the restore, right in the backup

Ship a restore note alongside the parts (or inside the archive) that says exactly how to rebuild the file:

```bash
cat backup-latest.zip.part* > backup-latest.zip
sha256sum backup-latest.zip   # compare with the checksum recorded at backup time
```

Whoever restores this — possibly you, tired, on a bad day — should never have to reverse-engineer the scheme.

## Verify it worked

1. Server side: list the backup folder — the part files are present, count matches your split, and every part's server size equals its local size.
2. Round-trip test (do this once, before you trust the system): download the parts to a scratch folder, `cat` them back together, and check the checksum matches the original archive's. If the joined file verifies, the scheme works end to end.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Single-file upload keeps timing out | That's the problem this guide solves — don't keep retrying the whole file; split smaller (e.g. 200 MB parts) |
| Restore produces a corrupt zip | A part is stale, missing, or out of order — re-verify every part's size, check for a leftover part from an older, larger backup (Step 4) |
| Duplicate part files with the same name | The run created new files instead of updating in place — always upload against the recorded part IDs from the state file |
| One part verifies, others weren't checked | Not a completed backup. Verify **every** part, every run, before reporting success |

## Notes

- **Retire the old single file deliberately.** Once parts are your system, the old monolithic file on the server is frozen in time and will mislead future-you into thinking it's current. Delete it or rename it clearly as retired — and say which one is real in the restore note.
- **A failed run must fail loudly.** If any part fails to upload or verify, report the backup as stale with the date of the last *verified* copy. A backup system that fails silently is worse than none.
- **Automating it:** bake the whole sequence — split → update parts in place → clean up leftovers → verify all sizes → report only on failure — into the scheduled backup job itself, so no run can skip the verification step. See [How to Log Every Job](howto-log-every-job-usage-snapshots.md) for wrapping jobs like this so every run is accounted for.
- All file names, sizes, and IDs in this guide are examples: `backup-latest.zip`, `400M`, `<id-part0>`. Substitute your own.
