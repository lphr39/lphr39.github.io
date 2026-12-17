---
name: checkpoint
description: >
  Session handoff for the website — saves what happened in this session to the local
  tracking files (MEMORY.md, quality_reports/project_status.md, SESSION_REPORT.md), then
  commits and pushes the website changes. Use when wrapping up a work session, before
  `/compact`, or when the user says "checkpoint", "save progress", "sync", "wrap up",
  "log this" or "handoff".
argument-hint: "[--auto | --memory-only | --dry-run | --no-push]"
allowed-tools: Read,Grep,Glob,Write,Edit,Bash
---

# Checkpoint: session handoff (website)

Adapted from the research-project `/checkpoint`. Differences: no research journal, no
Obsidian, and **the tracking files are local-only** — this repository is public (GitHub
Pages on a free account), so they are git-ignored and must never be committed.

| Target | Kind | In git? |
|---|---|---|
| `MEMORY.md` | Durable `[LEARN:category]` entries | No (local) |
| `quality_reports/project_status.md` | Volatile working state — rewrite, don't append | No (local) |
| `SESSION_REPORT.md` | Session log, newest first | No (local) |
| Website files (`_pages/`, `_data/`, `files/`, …) | The site itself | Yes — commit + push |

Fast and minimal: one confirmation prompt, then save.

## Step 1: Gather

Run in parallel:

```bash
git status --short
git log --oneline -10
git diff --stat
git branch --show-current
```

Then read `MEMORY.md` and `quality_reports/project_status.md` in full, and scan the
conversation for decisions, user corrections and pending items.

## Step 2: Draft and confirm

Show a compact summary:

```
## Checkpoint
Branch: [branch] | Session: [date]

What happened
- [bullets]

MEMORY.md
- [new or refined [LEARN] entries — or "None"]

project_status.md
- [sections that change: RESUME banner, AWAITING, NEXT PRIORITIES, DONE, Key facts]

SESSION_REPORT.md
- [entry title]

Git
- [files to commit, or "nothing to commit"]
```

Ask: "Look right? I'll save all of this." Skip the question with `--auto` or if the user said
"just do it".

## Step 3: Save

1. **`MEMORY.md`** — append `[LEARN:category]` lines under the matching `##` heading (user,
   design, content, cv, workflow, admin). Refine existing entries instead of duplicating.
   Absolute dates only. Durable things only: preferences, corrections, decisions, lessons,
   account/DNS facts. No volatile status, no code patterns, no git history.
2. **`quality_reports/project_status.md`** — never skip. Read it in full and rewrite what is
   no longer true: the RESUME banner; move settled AWAITING rows to DONE with the date;
   renumber NEXT PRIORITIES; add this session to DONE; fix Key facts. Do not restate a status
   you have not checked this session.
3. **`SESSION_REPORT.md`** — insert the new entry right after the header (newest first):

   ```markdown
   ## YYYY-MM-DD — [Brief title]

   **Operations:**
   - [what was changed, created or deleted]

   **Decisions:**
   - [choice] — [reason]

   **Results:**
   - [what is now live or verified]

   **Commits:**
   - [PR numbers or commit hashes]

   **Status:**
   - Done: [...]
   - Pending: [...]
   ```

If a file does not exist, create it with the structure above.

## Step 4: Commit and push (website changes only)

Skip with `--no-push`, `--dry-run` or `--memory-only`.

Guards — stop and report if any fails:

```bash
git rev-parse --verify MERGE_HEAD 2>/dev/null && echo "ABORT: merge in progress"
git symbolic-ref -q HEAD || echo "ABORT: detached HEAD"
# Local-only files must never be staged
git status --porcelain --ignored | grep -E "MEMORY.md|SESSION_REPORT.md|quality_reports/|cv/|dns-backup/|old-google-site/" | grep -v '^!!' && echo "ABORT: local-only file not ignored"
```

Before staging, **scan the diff for personal or administrative data** (account details,
billing, IDs, private emails, passwords or tokens, notes about the user's plans). Anything
like that belongs in the local files, not in the repository. Also check that any new
root-level `.md` note is listed under `exclude` in `_config.yml`, or Jekyll will publish it.

Then, on the working branch (`design`):

```bash
git add -A
git commit -m "<title>" -m "<1–3 line summary>

Co-Authored-By: Claude <model name> <noreply@anthropic.com>"
git push -u origin design
gh pr create --base master --head design --title "<title>" --body "<website-only summary>"
gh pr merge --merge
```

Merging into `master` publishes the site. The checkpoint is the agreed "ship it" point
because the user reviews before checkpointing; if something has not been reviewed, ask before
merging. PR titles and descriptions are public: describe website changes only. Never
`--force`. After the merge, watch the deploy (`gh run watch`) and check the changed pages on
https://www.luispablodelahorra.com. Finally `git switch master && git pull`.

## Step 5: Report

```
Checkpoint saved:
- MEMORY.md: [N entries added/refined | no changes]
- project_status.md: [sections updated | verified current]
- SESSION_REPORT.md: [entry added]
- Git: [PR #N merged, deploy OK | nothing to commit | skipped (--no-push)]
```

## Rules

- Never invent progress: log only what happened (git, conversation, user confirmation).
- Local-only files stay local; tracked files and PR texts stay strictly about the website.
- `project_status.md` is the file most likely to go stale — correct it every time.
