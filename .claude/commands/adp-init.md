---
description: 初始化 ai-data-platform 工作区——检出父仓库锁定的 data-juicer 子模块版本。
---

# /adp-init — ai-data-platform 工作区初始化

在父仓库根目录（`ai-data-platform/`）执行。若 `data-juicer/` 已有独立检出，先检查 `git -C data-juicer status`，保留本地提交和未提交改动；不要删除目录或使用 `--force`。

```bash
git submodule update --init --recursive --checkout -- data-juicer
git submodule status -- data-juicer
```

状态行首应为空格；`-` 表示未初始化，`+` 表示当前检出与父仓库记录不一致，`U` 表示冲突。遇到这些状态或命令报错时先解决，不继续构建。

子模块检出固定提交后处于 detached HEAD 属正常情形。要修改子模块源码，先在子模块内切到或创建开发分支。不使用 `--remote`，不自动跟随 `dev`。
