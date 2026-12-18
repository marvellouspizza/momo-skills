# Project Workflow · 项目规划与开发规范

**v1.0.0** · 用于新项目立项和已有项目的需求变更。[SKILL.md](SKILL.md) 指导助手把已确认的方案写成三份文档。

| 文档 | 需要回答的问题 |
| --- | --- |
| `AGENTS.md` | 如何分支、测试、审核、合并和同步进度？ |
| 项目契约 | 做什么、有哪些边界和架构约束、如何确认变更？ |
| 实施计划 | 每一步的编号、前置依赖和验收标准是什么？ |

## 环境

支持读取 `SKILL.md` 的编程助手即可预览，无需 Orca 或额外运行库。实际采用这套开发流程需要 Git 仓库和支持拉取请求（PR）的协作平台。

## 单独安装

以下命令适用于安装了 Git 2.25+ 的 macOS 或 Linux，使用 Bash 或 Zsh。默认安装到 Codex 的技能目录。其他助手可将 `root` 改为其技能目录。已有同名目录时命令会停止，保留原文件。

```bash
(
  set -eu
  name=project-workflow
  root="${CODEX_HOME:-$HOME/.codex}/skills"
  tmp=$(mktemp -d)
  trap 'rm -rf "$tmp"' EXIT
  git clone --depth 1 --filter=blob:none --sparse https://github.com/marvellouspizza/momo-skills.git "$tmp/repo"
  git -C "$tmp/repo" sparse-checkout init --cone
  git -C "$tmp/repo" sparse-checkout set ".github/skills/$name"
  src="$tmp/repo/.github/skills/$name"
  test -s "$src/SKILL.md"
  mkdir -p "$root"
  mkdir "$root/$name"
  cp -R "$src/." "$root/$name/"
  printf '已安装到 %s\n' "$root/$name"
)
```

重新加载技能或打开新会话，将下面的提示词交给助手。

```text
请用 $project-workflow 为已确认的待办清单项目拟三份文档提纲。只做本地新增、完成和删除，不做账号同步。实施计划写明编号、依赖和验收标准。仅在对话中预览，不写文件，不提交 PR。
```

预期得到三份独立提纲。正式执行时，先确认项目契约并通过文档 PR，再逐步开发。后续修改契约须经用户本人确认。

[MIT 许可证](LICENSE) 适用于本目录。
