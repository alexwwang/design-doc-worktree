---
name: design-doc-worktree
description: |
  Protect gitignored design docs from rebase/checkout loss using a git worktree.
  Use when: project has untracked docs that must survive history rewriting, or
  gitignored files disappeared after rebase/checkout. Triggers: "untracked design docs
  deleted", "gitignored docs lost after rebase", "dp-save", "worktree for design docs".
author: Claude Code
version: 1.5.1
date: 2026-05-03
---

# Design Document Worktree Protection

## Problem

Git rebase and branch switching silently delete untracked files. Since `git reflog` and
`git fsck` cannot recover files that were never tracked, gitignored design docs (e.g.
`design_plan/`, `docs/drafts/`, `specs/`) are **irrecoverable** once deleted. This affects
any project where untracked files coexist with history-rewriting workflows (rebase,
cherry-pick, `git reset --hard`).

## Solution

### Architecture

Use a **git worktree** — a second working directory that permanently checks out a local-only
branch. The main worktree and the assets worktree coexist on disk, completely independent.

```
project/                    # main worktree (main branch)
├── .gitignore              # ignores design_plan/
├── design_plan/            # untracked, daily editing here
├── src/
└── scripts/dp-save.sh      # sync helper (run from here only)

<project>-local-assets/     # assets worktree (local-assets branch)
├── design_plan/            # tracked by git, permanent storage
└── scripts/dp-save.sh      # fork artifact — do not run from here
```

**Key invariant**: The `local-assets` branch is NEVER pushed to remote.

### Step 0: Install the sync script

```bash
mkdir -p scripts
cp ~/.claude/skills/design-doc-worktree/scripts/dp-save.sh scripts/
chmod +x scripts/dp-save.sh
```

### Step 1: One-time Setup

**Existing project with docs:**

```bash
cd /path/to/project

# 1. Create local-assets branch and track the docs directory
git checkout -b local-assets  # use -B to force on re-run
git add -f design_plan/
git commit -m "local: track non-pushable files in local-assets branch"

# 2. Create the worktree
git checkout -    # return to previous branch (works with main, master, etc.)
git worktree add ../"$(basename "$(git rev-parse --show-toplevel)")"-local-assets local-assets

# 3. Verify .gitignore still ignores design_plan/ (unchanged — we used git add -f above):
  git check-ignore design_plan/  # must exit 0 (confirms design_plan/ is ignored)

# 4. Copy files back to main as untracked
git checkout local-assets -- design_plan/  # copies files from local-assets branch (staged)
git reset HEAD design_plan/                # unstage — leaves files as untracked
```

**Greenfield project (no docs yet):**

```bash
mkdir -p design_plan && touch design_plan/.gitkeep
echo "design_plan/" >> .gitignore
# Note: if this is a fresh git init with no commits, make an initial commit first.
# Then follow steps 1–4 above
```

### Step 2: Daily Workflow

**Preferred: edit directly in the worktree** (files always tracked):

```bash
vim ../<project>-local-assets/design_plan/new-design.md
cd ../<project>-local-assets && git add design_plan/ && git commit -m "add: new design"
```

**Alternative: edit in main, then sync:**

```bash
vim design_plan/new-design.md
scripts/dp-save.sh "add: new design"
```

### Step 3: Recovery After Rebase

```bash
scripts/dp-save.sh --restore    # copies from worktree back to main
```

Warning: `--restore` overwrites main's `design_plan/` with worktree contents. If you have
unsaved edits in main, run `dp-save.sh "save first"` before restoring.

### Step 4: Archive Convention

When a design document is complete, move it into an archive subdirectory by date:

```
design_plan/
├── archive/
│   ├── 260420/          # YYMMDD
│   ├── 260425/
│   └── 260503/
└── protocol_draft/      # active drafts
```

## dp-save.sh Script

```bash
#!/usr/bin/env bash
# dp-save.sh — Sync design docs between main worktree and local-assets worktree
# Usage:
#   dp-save.sh <commit message>    # main → local-assets (save, additive only)
#   dp-save.sh --prune <message>   # main → local-assets (save + remove stale files)
#   dp-save.sh --restore           # local-assets → main (restore after rebase)
#   dp-save.sh --force --restore   # local-assets → main (skip confirmation)
#   dp-save.sh --force <message>   # main → local-assets (skip uncommitted-changes warning)
#
# Customize via environment: DOCS_DIR, WORKTREE

set -euo pipefail

command -v rsync >/dev/null || { echo "Error: rsync is required but not found" >&2; exit 1; }

REPO_ROOT="$(git rev-parse --show-toplevel)"
DOCS_DIR="${DOCS_DIR:-design_plan}"
WORKTREE="${WORKTREE:-$REPO_ROOT/../$(basename "$REPO_ROOT")-local-assets}"

# Guard: must run from main worktree, not from inside the worktree
BRANCH=$(git -C "$REPO_ROOT" rev-parse --abbrev-ref HEAD 2>/dev/null || echo "")
if [ "$BRANCH" = "local-assets" ]; then
  echo "Error: run dp-save.sh from the main worktree, not from the worktree" >&2
  exit 1
fi

if [ ! -d "$WORKTREE/.git" ] && [ ! -f "$WORKTREE/.git" ]; then
  echo "Error: worktree not found at $WORKTREE" >&2
  echo "Run: git worktree add $(basename "$REPO_ROOT")-local-assets local-assets" >&2
  exit 1
fi

# Parse --force flag
FORCE=""
if [ "${1:-}" = "--force" ]; then
  FORCE=1
  shift
fi

# --- Restore mode: local-assets → main ---
if [ "${1:-}" = "--restore" ]; then
  if [ $# -gt 0 ]; then
    echo "Error: unexpected argument '$1' after --restore" >&2
    exit 1
  fi
  if [ ! -d "$WORKTREE/$DOCS_DIR" ]; then
    echo "Error: $DOCS_DIR/ not found in worktree" >&2
    exit 1
  fi
  if [ -z "$FORCE" ]; then
    if [ ! -t 0 ]; then
      echo "Error: --restore requires confirmation; use --force for non-interactive runs" >&2
      exit 1
    fi
    read -p "Restore will overwrite $DOCS_DIR/ in main. Continue? [y/N] " confirm
    [[ "$confirm" =~ ^[Yy]$ ]] || { echo "Aborted."; exit 1; }
  fi
  rsync -a "$WORKTREE/$DOCS_DIR/" "$REPO_ROOT/$DOCS_DIR/"
  count=$(find "$REPO_ROOT/$DOCS_DIR" -type f -not -name '.DS_Store' | wc -l | tr -d ' ')
  echo "Restored $count files from local-assets."
  exit 0
fi

# --- Save mode: main → local-assets ---
RSYNC_FLAGS=(-a)
if [ "${1:-}" = "--prune" ]; then
  RSYNC_FLAGS=(-a --delete)
  shift
fi

# --prune and --restore are mutually exclusive
if [ "${1:-}" = "--restore" ]; then
  echo "Error: --prune and --restore are mutually exclusive" >&2
  exit 1
fi

MSG="${1:-update $DOCS_DIR $(date +%Y-%m-%d\ %H:%M)}"

if [[ "${MSG:-}" == --* ]]; then
  echo "Error: unknown flag $MSG" >&2
  exit 1
fi

if [ ! -d "$REPO_ROOT/$DOCS_DIR" ]; then
  echo "Error: $DOCS_DIR/ not found" >&2
  exit 1
fi

# Warn if worktree has uncommitted changes (would be overwritten by save)
if [ -z "$FORCE" ] && ! git -C "$WORKTREE" diff --quiet HEAD -- "$DOCS_DIR/" 2>/dev/null; then
  echo "Warning: worktree has uncommitted changes in $DOCS_DIR/ that may be overwritten." >&2
  echo "Use --force to proceed, or commit in the worktree first." >&2
  exit 1
fi

rsync "${RSYNC_FLAGS[@]}" "$REPO_ROOT/$DOCS_DIR/" "$WORKTREE/$DOCS_DIR/"
git -C "$WORKTREE" add -f "$DOCS_DIR/"

if git -C "$WORKTREE" diff --cached --quiet; then
  echo "No changes to commit."
  exit 0
fi

git -C "$WORKTREE" commit -m "$MSG"
echo "Saved to local-assets: $MSG"
```

Customize `DOCS_DIR` and `WORKTREE` via environment variables or edit the defaults.

## Verification

```bash
# 1. Confirm worktree and gitignore
git worktree list           # should show two entries
git check-ignore design_plan/  # must exit 0

# 2. Smoke test: save → destroy → restore
echo "test" >> design_plan/test-verify.md
scripts/dp-save.sh "test: verify setup"
rm -rf design_plan/
scripts/dp-save.sh --restore
cat design_plan/test-verify.md   # should contain "test"

# 3. Clean up (replace <project> with your repo name)
cd ../<project>-local-assets && git reset --hard HEAD~1  # ⚠️ destroys test commit; skip if first commit
cd ../<project> && scripts/dp-save.sh --restore
rm design_plan/test-verify.md
```

## Notes

### Why worktree > branch switching

| Approach | Risk | Complexity |
|----------|------|-----------|
| Branch switching | Untracked files deleted on every `git checkout` | High (stash/trap/rsync dance) |
| rsync to /tmp | Forgets to run = data loss | Human-dependent |
| **Worktree** | **Files never leave their branch** | **One-time setup, zero daily risk** |

### Why not git stash?

`git stash -u` does NOT stash files ignored by `.gitignore`. Since design docs are
typically gitignored, stash provides zero protection.

### Save mode is additive by default

`dp-save.sh` without `--prune` adds and updates files in the worktree — it never deletes
worktree-only files. This protects the "edit in worktree" workflow: files created in the
worktree won't be accidentally destroyed by a save from main. **However**, if a file exists
in both main and worktree, the main version overwrites the worktree version. The script
warns and exits if the worktree has uncommitted changes in `$DOCS_DIR/` — use `--force` to
proceed, or commit your worktree edits first. Use `--prune` explicitly when you want to
mirror the main worktree exactly (e.g., after renaming or restructuring docs).

### Repo relocation

If you move your project directory, the worktree's `.git` pointer becomes stale. Fix with:
`git worktree repair` (run from the main repo).
