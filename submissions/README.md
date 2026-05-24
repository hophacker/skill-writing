# 学员提交区

> 这里是开放贡献区。每位学员一个子目录，里面放 Skill 原文 + 实跑产物。

---

## 目录命名规则

```
submissions/<英文小写名或拼音>/
```

例如：
- `submissions/jie-feng/` ← 示范提交
- `submissions/alice-zhang/`
- `submissions/team-northstar/` ← 团队提交也行

不要用中文目录名（跨平台兼容性 + URL 易碎）。

---

## 子目录必备内容

```
submissions/<你>/
├── SKILL.md          ← 必备：你的 Skill 原文
├── run-report.md     ← 必备：在 data/ 上的实跑产物（含 5 步过程 + 输出）
├── SKILL.html        ← 推荐：渲染版（用 pandoc 或类似工具）
└── run-report.html   ← 推荐：实跑产物的可视化版（可带图表）
```

可选添加：

```
├── README.md         ← 这份提交的特色 / 设计思路 / 已知局限
├── exploration.ipynb ← 探索数据时的 notebook
└── references/       ← 如果你做了 Progressive Disclosure，把附加资料放这里
```

---

## 提交前自检

按 [`docs/rubric.md`](../docs/rubric.md) 自评：

- 总分 ≥ 14/21
- 红线项（⚠️）全部通过
- `run-report.md` 真实跑出来过

---

## 提交方式

1. Fork 本仓库
2. 在 `submissions/<你>/` 下提交你的产物
3. 提 PR，标题格式：`submission: <你的英文名> — <Skill 名>`

PR 模板会自动填好下列字段：

- Skill 名称
- 解决什么问题
- 自评分数（rubric 各类得分）
- 实跑环境（Claude Code / Claude.ai / QClaw / 其他）
- 已知局限

---

## 示范提交：`jie-feng/`

[`jie-feng/`](jie-feng/) 是第一份示范交付，包含：

- [`SKILL.md`](jie-feng/SKILL.md) — 多源描述-诊断 Skill
- [`SKILL.html`](jie-feng/SKILL.html) — HTML 渲染版
- [`run-report.md`](jie-feng/run-report.md) — 2025-09 全市 108 单实跑产物
- [`run-report.html`](jie-feng/run-report.html) — 实跑产物可视化（含 5 张 Chart.js 图表）

把它当成"满分模板"的对照，但**不要照抄**——尽量从不同视角、不同流程切入。
