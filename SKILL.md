---
name: design-doc-worktree
description: |
  Protect gitignored design docs from rebase/checkout loss using a git worktree.
  Triggers: "untracked design docs deleted", "gitignored docs lost after rebase",
  "dp-save", "worktree for design docs", "design doc protection".
author: Claude Code
version: 2.0.0
date: 2026-05-04
---

# Design Document Worktree Protection

## Problem

Git rebase/checkout silently delete gitignored files. `git reflog`/`git fsck` cannot
recover files that were never tracked. A **git worktree** provides permanent protection.

## Detection

Check if the skill is already installed in the current project:

```bash
test -f scripts/dp-save.sh && git worktree list | grep -q local-assets
```

- **Not installed** → Read and follow `SKILL_DIR/docs/setup.md`.
- **Installed** → Use the quick reference below.

## Quick Reference

| Action | Command |
|--------|---------|
| Save docs to worktree | `scripts/dp-save.sh "message"` |
| Save + remove stale files | `scripts/dp-save.sh --prune "message"` |
| Restore after rebase | `scripts/dp-save.sh --restore` |
| Skip confirmation prompts | Add `--force` before any command |
| Edit directly in worktree | `cd ../<project>-local-assets && vim design_plan/file.md` |

## Progressive Disclosure

| Need | Read |
|------|------|
| Installation & setup | `SKILL_DIR/docs/setup.md` |
| Script source code | `SKILL_DIR/scripts/dp-save.sh` |
| Architecture, rationale, customization | `SKILL_DIR/docs/notes.md` |
