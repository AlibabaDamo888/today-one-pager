# today-one-pager

```yaml
skill: one-pager
repo: https://github.com/AlibabaDamo888/today-one-pager
for: Today (todayai.cn) local skill
category: visual
what: "做给同事看的一页纸：一个想法早期征求反应，或工作复盘。读者是新手、只有一分钟：图大、字少，但关键细节不少。"
use_when:
  - "想早点拿到同事反馈"
  - "一页复盘 / 进度回顾"
  - "向不懂的人讲清一个想法"
not_for:
  - "给专家看的技术文档"
  - "需要详细规格的书（用 html-plan）"
triggers:
  - "做一页纸"
  - "给同事看的介绍页"
  - "一页讲清这个想法"
  - "one-pager"
skill_path: ~/.today/skills/user/one-pager/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-one-pager.git ~/.today/skills/user/one-pager
commands:
  - "读 references/upstream-skill.md 的完整流程（plannotator/effective-html）"
input: "想法、进展或复盘材料"
output: "一页 HTML 单页"
runtime: "提示词 + 写文件"
upstream: https://github.com/plannotator/effective-html
upstream_stars: "4511"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [plannotator/effective-html](https://github.com/plannotator/effective-html)（2026-12-28：4511 ★ · MIT · 最近更新 2026-12-24）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-one-pager.git ~/.today/skills/user/one-pager
```

「把这个想法做成一页给同事看」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
agents/openai.yaml
references/upstream-skill.md
```

## 致谢

- 上游：[plannotator/effective-html](https://github.com/plannotator/effective-html)

## 许可证

MIT，见 `LICENSE`。
