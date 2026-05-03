# Design Doc Worktree v2.0.0
A Claude Code skill that prevents gitignored design documents from being deleted during git rebase or checkout operations.

## Usage
```bash
dp-save.sh <commit message>    # Sync main branch changes to worktree (additive only)
dp-save.sh --prune <message>   # Sync main branch changes to worktree (add + remove stale files)
dp-save.sh --restore           # Restore design documents from worktree to main branch after rebase
dp-save.sh --force --restore   # Restore without confirmation prompt
dp-save.sh --force <message>   # Skip uncommitted changes warning when saving
```

## Installation
Copy all project files to `~/.claude/skills/design-doc-worktree/` directory.

## Upgrade
Re-copy the latest project files to `~/.claude/skills/design-doc-worktree/` to overwrite existing files.

## Uninstall
Run `rm -rf ~/.claude/skills/design-doc-worktree/` to remove the skill completely.

---
# 设计文档工作树 v2.0.0
这是一个 Claude Code 技能，用于避免被 git 忽略的设计文档在执行 rebase 或 checkout 操作时意外丢失。

## 用法
```bash
dp-save.sh <提交信息>    # 同步 main 分支变更到工作树（仅新增文件）
dp-save.sh --prune <提交信息>   # 同步 main 分支变更到工作树（新增+清理过期文件）
dp-save.sh --restore           # rebase 操作后从工作树恢复设计文档到 main 分支
dp-save.sh --force --restore   # 无需确认直接恢复
dp-save.sh --force <提交信息>   # 保存时跳过未提交变更警告
```

## 安装
将项目所有文件复制到 `~/.claude/skills/design-doc-worktree/` 目录即可。

## 升级
重新复制最新版本的项目文件覆盖 `~/.claude/skills/design-doc-worktree/` 目录下的现有文件。

## 卸载
执行 `rm -rf ~/.claude/skills/design-doc-worktree/` 即可完全移除该技能。