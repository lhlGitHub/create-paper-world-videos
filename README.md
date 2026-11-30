# create-paper-world-videos

An agent skill for collaboratively creating interactive short films that blend live-action photographic texture with vintage European 2D paper-cut animation.

一套用于多轮协作创作互动短片的 Agent Skill：把真人实拍质感与复古欧洲二维剪纸动画融合在一起，参考《偷太阳的女孩》《画笔那边的小女孩》。

## What it is / 这是什么

Work with the user turn by turn: introduce the style, choose a theme, refine the script and storyboards, then deliver production-ready image/video prompts and final storyboard boards in 15-second segments.

通过多轮对话引导创作：先介绍风格与实现效果，再一起选主题、打磨剧本和分镜图，最后按每 15 秒分段交付制作提示词与最终分镜图。

## Versions / 版本

- [SKILL.md](./SKILL.md) — Chinese original / 中文原版
- [SKILL.en.md](./SKILL.en.md) — English translation / 英文译本

The skill `name` is `create-paper-world-videos` in both files. The English version keeps the same structure and rules; where the Chinese skill asks for Chinese prompts, the English version asks for prompts in English or the user's language.

两个文件的技能名称均为 `create-paper-world-videos`。英文版保留相同结构与规则；中文版要求交付中文提示词的地方，英文版改为交付英文或用户所用语言的提示词。

## How to install and use / 如何安装与使用

1. Copy this folder into your agent's skills directory, for example:
   - Cursor: `.cursor/skills/create-paper-world-videos/`
   - Claude Code or similar: `~/.claude/skills/create-paper-world-videos/` or your tool's skills folder
2. Agents typically load `SKILL.md` automatically. To run the English instructions, either replace `SKILL.md` with the contents of `SKILL.en.md`, or point the agent at `SKILL.en.md`.
3. Start a chat and ask the agent to use the `create-paper-world-videos` skill (or describe a live-action × paper-cut short). On first use, the skill introduces the style, then offers theme options or follows your idea.

1. 把本文件夹复制到 Agent 的 skills 目录，例如：
   - Cursor：`.cursor/skills/create-paper-world-videos/`
   - Claude Code 或同类工具：`~/.claude/skills/create-paper-world-videos/`，或该工具对应的 skills 目录
2. Agent 通常会自动加载 `SKILL.md`。若要使用英文说明，可用 `SKILL.en.md` 的内容替换 `SKILL.md`，或让 Agent 读取 `SKILL.en.md`。
3. 开始对话，让 Agent 使用 `create-paper-world-videos` 技能（或直接提出真人 × 剪纸短片需求）。首次启用时，技能会介绍风格，然后提供主题选择或沿着你的想法展开。
