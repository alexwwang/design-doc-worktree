# Design Doc Worktree v2.0.0

A Claude Code skill that brings gitignored local files — design docs, drafts, specs — under
git version control via a local-only branch, without polluting the main repository.

## The Problem

Design documents live alongside code but don't belong in the remote repo. They're typically
gitignored: `design_plan/`, `docs/drafts/`, `specs/`. This creates a silent trap — `git rebase`,
`git checkout`, and `git reset --hard` delete untracked files. Since `git reflog` and `git fsck`
only recover tracked objects, these files are gone permanently.

Common workarounds all fail. `git stash -u` ignores gitignored files. Manual rsync to /tmp
depends on human discipline. Branch switching deletes untracked files on every `git checkout`.

## How It Works

The skill creates a **git worktree** — a second working directory on disk that permanently
checks out a local branch called `local-assets`. The two directories coexist independently:

```
project/                    # main worktree (main branch)
├── .gitignore              # ignores design_plan/
├── design_plan/            # untracked — daily editing here
└── scripts/dp-save.sh      # sync helper

<project>-local-assets/     # assets worktree (local-assets branch)
├── design_plan/            # tracked by git — permanent storage
└── scripts/dp-save.sh      # fork artifact
```

Files are gitignored on main but fully tracked on `local-assets`. Since worktrees share the
same `.git` repository, the `local-assets` branch stays local — it is **never pushed to remote**.

Sync between the two is handled by `dp-save.sh`: save from main to worktree, or restore from
worktree back to main after a rebase wipes the working directory.

## Usage

```bash
dp-save.sh "message"           # Save: main → worktree (additive only)
dp-save.sh --prune "message"   # Save: main → worktree (also removes stale files)
dp-save.sh --restore           # Restore: worktree → main (prompts for confirmation)
dp-save.sh --force --restore   # Restore without confirmation
dp-save.sh --force "message"   # Save without uncommitted-changes warning
```

## Installation

```bash
cp -r design-doc-worktree/ ~/.claude/skills/design-doc-worktree/
```

## Upgrade

Re-copy to overwrite. The skill is stateless — no configuration is lost:

```bash
cp -r design-doc-worktree/ ~/.claude/skills/design-doc-worktree/
```

## Uninstall

```bash
rm -rf ~/.claude/skills/design-doc-worktree/
```

---

# 设计文档工作树 v2.0.0

一个 Claude Code 技能，用本地专属分支将设计文档、草稿、规格说明等 gitignored 文件纳入
git 版本管理，同时不污染主仓库。

## 问题

设计文档和代码放在一起，但不应进入远程仓库。通常被 gitignore 排除：`design_plan/`、
`docs/drafts/`、`specs/`。这带来了一个隐蔽的陷阱——`git rebase`、`git checkout`、
`git reset --hard` 都会删除 untracked 文件。`git reflog` 和 `git fsck` 只能恢复被追踪
的对象，这些文件一旦丢失就彻底找不回来。

常见的变通方案都有缺陷。`git stash -u` 不管 gitignored 的文件。手动 rsync 到 /tmp 全靠
自觉。切分支时每次 `git checkout` 都会清掉 untracked 文件。

## 原理

技能创建一个 **git worktree**——磁盘上的第二个工作目录，永久 checkout 一个名为
`local-assets` 的本地分支。两个目录互不干扰，共享同一个 `.git` 仓库：

```
project/                    # 主 worktree（main 分支）
├── .gitignore              # 忽略 design_plan/
├── design_plan/            # untracked，日常在这里编辑
└── scripts/dp-save.sh      # 同步脚本

<project>-local-assets/     # 资产 worktree（local-assets 分支）
├── design_plan/            # 被 git 追踪，永久保存
└── scripts/dp-save.sh      # 副本
```

文件在 main 上被 gitignore 排除，在 `local-assets` 上被完整追踪。`local-assets` 分支
**永远不推送到远程**。

两个目录之间通过 `dp-save.sh` 同步：从 main 保存到 worktree，或 rebase 清空工作目录后
从 worktree 恢复。

## 用法

```bash
dp-save.sh "message"           # 保存：main → worktree（仅新增）
dp-save.sh --prune "message"   # 保存：main → worktree（新增 + 清理过期文件）
dp-save.sh --restore           # 恢复：worktree → main（需确认）
dp-save.sh --force --restore   # 恢复时跳过确认
dp-save.sh --force "message"   # 保存时跳过未提交变更警告
```

## 安装

```bash
cp -r design-doc-worktree/ ~/.claude/skills/design-doc-worktree/
```

## 升级

重新覆盖即可，技能无状态，不丢失配置：

```bash
cp -r design-doc-worktree/ ~/.claude/skills/design-doc-worktree/
```

## 卸载

```bash
rm -rf ~/.claude/skills/design-doc-worktree/
```
