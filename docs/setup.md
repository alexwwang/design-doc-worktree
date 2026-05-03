# Setup Guide

## Architecture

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

## Step 0: Install the sync script

```bash
mkdir -p scripts
cp ~/.claude/skills/design-doc-worktree/scripts/dp-save.sh scripts/
chmod +x scripts/dp-save.sh
```

## Step 1: One-time Setup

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
  git check-ignore design_plan/  # must exit 0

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

## Step 2: Daily Workflow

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

## Step 3: Recovery After Rebase

```bash
scripts/dp-save.sh --restore
```

`--restore` prompts for confirmation (overwrites main's `design_plan/`). Use `--force` to
skip in non-interactive contexts. If you have unsaved edits in main, run
`dp-save.sh "save first"` before restoring.

## Step 4: Archive Convention

When a design document is complete, move it into an archive subdirectory by date:

```
design_plan/
├── archive/
│   ├── 260420/          # YYMMDD
│   ├── 260425/
│   └── 260503/
└── protocol_draft/      # active drafts
```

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
