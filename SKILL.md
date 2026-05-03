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

Git rebase/checkout silently deletes gitignored files (e.g. `design_plan/`, `docs/drafts/`).
Since `git reflog`/`git fsck` cannot recover untracked files, the loss is permanent.
A git worktree stores them on a local-only branch, immune to history rewriting.

```bash
# Detection: is this skill already installed?
test -f scripts/dp-save.sh && git worktree list | grep -q local-assets
```

If not installed (detection above fails), read `SKILL_DIR/docs/setup.md` and guide setup.

| Intent | Command |
|--------|---------|
| save docs | `scripts/dp-save.sh "message"` |
| prune stale files | `scripts/dp-save.sh --prune "message"` |
| restore after rebase | `scripts/dp-save.sh --restore` |
| skip confirmation | add `--force` before any command |
| edit in worktree | `cd ../<project>-local-assets/design_plan/` |
| read rationale | `cat SKILL_DIR/docs/notes.md` |
| read script | `cat SKILL_DIR/scripts/dp-save.sh` |
