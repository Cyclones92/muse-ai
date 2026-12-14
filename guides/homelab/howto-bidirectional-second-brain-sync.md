# How to Sync a Second-Brain Notes Vault Both Ways 🔄🧠

> **Author:** Cyclones92
> **Category:** homelab
> **Last updated:** 2026-12-13
> **Works with:** Any Markdown notes vault (Obsidian-style folders of `.md` files), a home server, and one or more PCs that edit the same vault

## What this does

Most "second brain" setups sync one way, or they let a cloud folder fight itself. This design syncs a Markdown vault **bidirectionally** between your PC and a home server on a schedule, so you and your AI assistant can both edit the same notes without overwriting each other:

- **Three-way merge** against a saved state file, so the sync knows which side changed what
- **Deletions propagate** both ways — a deleted note stays deleted
- **Conflicts are preserved, never silently resolved** — if both sides changed the same file, one version becomes the main file and the other is kept as a `.conflict-<datetime>` copy on both sides
- **A change watcher** logs what changed since the last check and waits for a human (or assistant) review-and-ack before clearing the list

## Prerequisites

- A folder of Markdown notes on your PC (example: `~/notes/my-brain/`)
- A home server reachable over SSH (example: `server1.example.com`, `192.0.2.10`)
- A sync script on the server (Python 3 standard library is enough) plus a state file stored **outside** the vault
- Cron or an equivalent scheduler on the server

## Steps

### 1. Pick a canonical home and a state file

The server holds the canonical copy (example: `/srv/brain/`). Next to it — not inside the vault — keep:

- `sync-state.json` — the hash of every file as of the last successful sync (the "third way" in the three-way merge)
- `manifest.json` — the hash of every file as of the last watcher check
- `changes.log` and `pending.md` — what changed, waiting for review

Editor config folders (for example `.obsidian/`) are excluded from the merge — your notes app manages its own live config; the sync only seeds config files that are missing.

### 2. Merge by comparing three hashes

For each file, compare the PC hash, the server hash, and the state hash:

| PC | Server | State | Action |
|----|--------|-------|--------|
| same | same | same | nothing |
| changed | same | — | copy PC → server |
| same | changed | — | copy server → PC |
| deleted | same | present | delete on server |
| same | deleted | present | delete on PC |
| changed | changed | — | **conflict:** PC version becomes the main file on both sides; server version saved as `<name>.conflict-<datetime>.md` on both sides |
| — | — | — | PC unreachable: **skip the whole run**, change nothing |

The last row matters: if the PC is off or unreachable, the sync exits cleanly and touches nothing. A one-sided run is how vaults get half-deleted.

### 3. Add the watcher

A second, separate job runs after the sync (offset by a few minutes so they never overlap). It hashes the vault, diffs against `manifest.json`, and appends any changes to `changes.log` and a human-readable `pending.md`. Nothing auto-clears the pending list.

### 4. Review and ack

At the start of any work session that uses the vault:

1. Read `pending.md`
2. Read each changed file and integrate anything durable into your own notes or memory
3. Only then run the ack step, which clears `pending.md` and updates the manifest

Edits made by the vault's owner are authoritative — integrate them, never revert them.

## Verify it worked

Run four live tests before trusting it:

1. Edit a note on the PC → after one sync cycle it appears on the server
2. Edit a note on the server → it appears on the PC
3. Edit the **same** note on both sides → main file plus a `.conflict-` copy on both sides, nothing lost
4. Delete a note on one side → gone on both after the next cycle

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Duplicate files with garbled names appear | An encoding mismatch in an early copy — delete the duplicates on one side and let deletion propagate |
| Sync runs but nothing changes | Check the PC-reachability guard first; a skipped run should log `SKIP-PC-OFFLINE` |
| Conflict copies pile up | Review them during the ack step; they are the receipt that nothing was overwritten |

## Notes

- Sync on a schedule (hourly works well), not on every save — batching makes conflicts rarer and easier to read.
- All IPs, domains, and usernames in this guide are examples: `example.com`, `192.0.2.10`, `Cyclones92`.
