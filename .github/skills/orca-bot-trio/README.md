# Orca Bot Trio · Orca 三人组

**v1.0.0** · 用于为同一个 Orca 项目补齐三个协作 Bot。总调度分派任务和跟进原窗口，规划师梳理需求与架构，代码优化师直接精简已有代码并自测。

[SKILL.md](SKILL.md) 内含三对 `SOUL.md` 和 `MEMORY.md` 模板，[agents/openai.yaml](agents/openai.yaml) 提供界面文案。模型沿用本机设置。规划师可选用 [Project Workflow](https://github.com/marvellouspizza/momo-skills/tree/main/.github/skills/project-workflow)，单独安装本项也能使用全部角色模板。

## 环境

实际创建需要 Orca、可用的 Bot 对话和支持 `bot create --offer` 的 Orca CLI。先在目标机器上查看 `orca bot create --help`。也可以直接把 SKILL.md 附到 Orca Bot 对话中预览分工。

## 单独安装

以下命令适用于安装了 Git 2.25+ 的 macOS 或 Linux，使用 Bash 或 Zsh。默认安装到 Codex 的技能目录。其他助手可将 `root` 改为其技能目录。已有同名目录时命令会停止，保留原文件。

```bash
(
  set -eu
  name=orca-bot-trio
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
请用 $orca-bot-trio 预览一个待办清单项目的三个角色，说明“增加筛选功能”和“精简已有代码”分别交给谁。只在对话中回答，不调用工具，不发卡，不写文件。
```

预期总调度派发新功能，代码优化师亲自精简已有代码，规划师负责梳理需求。需要实际创建时，在目标项目的 Bot 对话中明确提出“请为当前项目补齐三个角色，保留已有配置，完成后核对项目绑定”。每张创建卡片都要由用户本人确认。

[MIT 许可证](LICENSE) 适用于本目录。
