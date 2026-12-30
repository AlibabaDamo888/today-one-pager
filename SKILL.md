---
name: one-pager
description: "做给同事看的一页纸：一个想法早期征求反应，或工作复盘。读者是新手、只有一分钟：图大、字少，但关键细节不少。用户说「做一页纸」时用。"
metadata:
  version: "today.1"
  today:
    category: visual
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# one-pager（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：想早点拿到同事反馈
- **用**：一页复盘 / 进度回顾
- **用**：向不懂的人讲清一个想法
- **不用**：给专家看的技术文档
- **不用**：需要详细规格的书（用 html-plan）

## 怎么做

1. 先写一句话：读者该得到什么、看完做什么。
2. 挑 3–5 个必须讲清的点，每点配一个大视觉（图、图标、对比、数字）。
3. 正文极致精简：新手能懂、不用怪比喻、关键细节不省。
4. 单文件 HTML，核对渲染与窄屏。

## 规则

- 图大、字少、细节在。
- 不堆术语、不写空洞标语。
- 自包含单文件。
