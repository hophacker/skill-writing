# 贡献指南

> 欢迎贡献 —— 不管是修 typo、补数据字典、写一份新的 Skill、还是分享你在自己工作场景下的 Skill 实践，都欢迎 PR。

---

## 三种主要贡献方式

### 1. 提交你自己的 Skill 作品（最欢迎）

按 [`submissions/README.md`](submissions/README.md) 提交。

### 2. 改进文档

- 发现 [`docs/methodology.md`](docs/methodology.md) 或 [`docs/case-study.md`](docs/case-study.md) 里有理解偏差？欢迎 PR 修正。
- 数据字典 [`data/README.md`](data/README.md) 有遗漏字段或口径错误？也欢迎。
- 不要在 docs 里加 emoji 装饰；保持文档纯净。

### 3. 提示 / Issue

- 有教学盲点觉得这套材料没覆盖？开 issue。
- 想新增一个领域案例（金融 / 法务 / 制造）？开 issue 讨论后再开 PR。

---

## 开发流程

```bash
# 1. fork + clone
git clone git@github.com:<你的用户名>/skill-writing.git
cd skill-writing

# 2. 创建分支
git checkout -b submission/<你的英文名>
# 或 doc/<topic>、fix/<typo> 之类

# 3. 写 Skill / 改文档
# 4. 自评（如果是 Skill 提交）
#    对照 docs/rubric.md，跑通 data/，存档 run-report.md

# 5. 提 PR
git push origin submission/<你的英文名>
gh pr create --title "submission: <你的英文名> — <Skill 名>"
```

---

## PR 命名约定

| 前缀 | 适用 | 例子 |
|---|---|---|
| `submission:` | 提交学员作品 | `submission: alice-zhang — risk-review` |
| `docs:` | 改文档 | `docs: clarify R3 in methodology` |
| `data:` | 补数据字典 | `data: add SLA threshold note for is_overdue` |
| `skill:` | 改 `skills/` 下的参考 Skill | `skill: bump multi-source-diagnosis to v0.2` |
| `chore:` | CI / 工具 / 杂项 | `chore: add lint workflow` |

---

## 验收标准

**所有 PR**：

- 通过 [`docs/rubric.md`](docs/rubric.md)（如果是 Skill 提交）
- 中文 / 英文均可，但请保持一份文档内部风格统一
- 不要带 emoji 装饰（除非用户场景需要，例如 README 顶部的状态徽章）
- 不在 docs 里编造引用——所有"PPT 原话"必须能在 `decks/` 里对得上

**Skill 提交额外要求**：

- 必须在真实环境跑过至少 1 次
- `run-report.md` 必须包含从 Step 1 到自检的完整过程
- 不要在你的 Skill 里用 `07_*.csv`（仓库里也不存在，但你的 Skill 必须主动隔离）

---

## 代码 / 文档风格

- Markdown 用 `#` / `##` / `###` 三级以内，再深建议拆文件
- 表格首选 Markdown table；超 5 列才考虑改成代码块或 HTML
- 代码块标明语言（` ```python `、` ```bash `、` ```markdown `）
- 文件命名：英文小写 + kebab-case；除了已有的中文数据文件，新增文件请用英文名

---

## 如何把你的 Skill 升级为"仓库的 reference skill"

如果你的 Skill 自评 ≥ 18/21、跑出 3 份不同数据的 report 并且至少有 2 位其他贡献者复跑确认 —— 可以提议把它从 `submissions/` 提升到 `skills/`：

1. PR 标题：`promote: <你的 Skill 名>`
2. 附 3 份 run-report 证明跨场景跑通
3. 维护者审议（评估它的通用性与示范价值）

被 promote 后会出现在主 README 的 reference skills 列表里，并自带"由 <你> 贡献"署名。

---

## 联系方式

- GitHub issue（推荐，公开讨论）
- PR 直接讨论（针对具体改动）
