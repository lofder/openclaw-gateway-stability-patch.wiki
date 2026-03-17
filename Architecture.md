# Architecture

## Why not just edit OpenClaw's files

We did, at first. Open the minified bundle in OpenClaw's `dist/`, find the line, change the value, save. Works.

Then `openclaw update` ran and the edits were gone. Then someone asked "what exactly did we change last time?" and nobody remembered. Then we needed to do the same thing on three more machines and each one was slightly different.

So we turned the edits into rules, and the rules into a tool.

## How the tool is organized

```
cli.py          — parses your command (describe / apply / check / rollback)
overlay.py      — does the actual work (backup, patch, manifest, env)
patch_set.py    — defines what to change and where
```

That's the whole thing. Three files.

`cli.py` calls `overlay.py`. `overlay.py` reads rules from `patch_set.py`. Nothing reads from the network. Nothing writes outside the directories you specify.

## How a rule works

A rule says: "In files matching this glob, find this string, replace it with that string."

Each rule also has two safety fields:

**`already_applied_hint`** — A string that only appears in patched code. If the engine finds it in a file, it skips the rule. This makes `apply` safe to run repeatedly.

**`detection_anchor`** — A string the file must contain to be a valid target. One glob might match 5 files, but only 3 of them have the code we need to patch. Files without the anchor get skipped silently.

## What apply actually does

1. Reads `package.json` from the install root to get the runtime version
2. Compares it against the expected version — refuses if it doesn't match
3. For each rule, finds matching files via glob
4. For each file:
   - Checks if it's already patched (skip if yes)
   - Checks if it contains the target code (skip if no)
   - Backs up the original to `backups/apply-<timestamp>/`
   - Applies the replacement
   - Saves the patched version to `patched/`
5. Writes `manifest.json` with SHA-256 hashes of all patched files
6. Appends managed env lines to the `.env` file

## What check does

Reads the manifest. For each file, computes the current SHA-256 hash and compares it to the expected hash. Also verifies the env lines exist. Reports any mismatches.

## What rollback does

Finds the most recent backup (or the one you specify with `--backup-tag`). Copies every backed-up file back to its original location. Optionally removes the managed env lines.

## File layout after apply

```
overlay-root/
├── backups/
│   └── apply-20260314T171121Z/     — originals
├── patched/                         — post-patch snapshots
├── manifest.json                    — hash table
└── README.md                        — auto-generated summary
```
