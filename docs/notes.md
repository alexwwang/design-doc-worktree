# Notes

## Why worktree > branch switching

| Approach | Risk | Complexity |
|----------|------|-----------|
| Branch switching | Untracked files deleted on every `git checkout` | High (stash/trap/rsync dance) |
| rsync to /tmp | Forgets to run = data loss | Human-dependent |
| **Worktree** | **Files never leave their branch** | **One-time setup, zero daily risk** |

## Why not git stash?

`git stash -u` does NOT stash files ignored by `.gitignore`. Since design docs are
typically gitignored, stash provides zero protection.

## Save mode is additive by default

`dp-save.sh` without `--prune` adds and updates files in the worktree — it never deletes
worktree-only files. This protects the "edit in worktree" workflow: files created in the
worktree won't be accidentally destroyed by a save from main. **However**, if a file exists
in both main and worktree, the main version overwrites the worktree version. The script
warns and exits if the worktree has uncommitted changes in `$DOCS_DIR/` — use `--force` to
proceed, or commit your worktree edits first. Use `--prune` explicitly when you want to
mirror the main worktree exactly (e.g., after renaming or restructuring docs).

## Customization

`DOCS_DIR` and `WORKTREE` can be set via environment variables:

```bash
DOCS_DIR=docs/drafts WORKTREE=../my-project-assets scripts/dp-save.sh "message"
```

Or edit the defaults at the top of `dp-save.sh`.

## Repo relocation

If you move your project directory, the worktree's `.git` pointer becomes stale. Fix with:
`git worktree repair` (run from the main repo).
