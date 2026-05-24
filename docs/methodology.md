# 如何写一份合格的 Skill（方法论）

> 本文是 [`decks/编写Skill的方法与技巧.pptx`](../decks/编写Skill的方法与技巧.pptx) 的文字化提炼。  
> 看完这一篇，你就知道 Skill 的"骨架长啥样、必填字段有哪些、跑通的路径怎么走"。

---

## 一、Skill 是什么、不是什么

| 形态 | 像 | 不像 |
|---|---|---|
| **Skill** | 一份 SOP 文档，包含角色 / 流程 / 输出契约 / 红线 / 自检 | 一段 prompt、聊天记录、未编辑过的 jupyter notebook |
| **存储** | `~/.claude/skills/<name>/SKILL.md` 或项目内 `.claude/skills/...` | scrap 文件 / Slack 消息 / brain 里 |
| **触发** | Agent 根据 `description` frontmatter 自动匹配 | 用户每次手动复制 prompt |
| **产物** | 结构化、可复核、跨人可复制 | 一次性、不可回溯 |

一个判断标准：**"换个新人，能不能照着这份 Skill 跑出同样质量的结果？"**——如果不能，它不算合格 Skill。

---

## 二、明确目标 → 锁定交付 → 规范形态 → 验证环境

Day1 PPT 的第二张幻灯片就把整套交付观说清楚了：

1. **明确核心目标**：Skill 不空谈理念，专注"怎么写、放哪、怎么跑"。
2. **锁定交付成果**：每位学员独立完成 **1 个可运行**的专属 Skill。
3. **规范文件形态**：初始交付物**必须是一个结构清晰的 Markdown 文本文件**。
4. **验证运行环境**：写完必须在 QClaw / Claude Code / Claude.ai 等真实环境里**用真数据**跑通。

没跑通的 Skill = 没写完。

---

## 三、Skill 的最小骨架（必填项）

```markdown
---
name: <kebab-case-name>             # 全局唯一，匹配 ~/.claude/skills/<name>/
description: <一句话写清"何时调起"+"在做什么"+"覆盖哪些数据/约束">
---

# <Skill 显式标题>

## 一、何时调用本 Skill
- 触发条件 1
- 触发条件 2
**不**走本 Skill 的场景：...

## 二、角色与红线（约束）
**角色**：你是 ...
**红线（任何一条被越过 = 本次输出不合格）**：
- R1 ...
- R2 ...

## 三、固定流程
> 顺序锁定，每步结束显式打 `Step N [done] — <一句话小结>`

### Step 1 — <名字>
做什么；禁忌：...

### Step 2 — <名字>
...

## 四、强制输出模板
> 找不到数据写 N/A 并把 Confidence 置低
\`\`\`
<结构化输出 schema>
\`\`\`

## 五、自检清单
- [ ] 验收项 1
- [ ] ...
任一未过 = 回到对应步骤重写，不要先美化文字。

## 六、最小可运行样例（dry-run）
**输入**：...
**期望最小输出形态**：...

## 七、常见跑偏与纠正
| 跑偏现象 | 纠正动作 |
|---|---|
```

**Body 必须 < 500 行**——超过就要做 Progressive Disclosure（拆 `references/` 或 `examples/` 子文件，按需引用）。

---

## 四、frontmatter 写得好不好，决定 Skill 用不用得起来

```yaml
---
name: multi-source-diagnosis
description: 用于城市治理热线工单的"多源描述-诊断分析" Agent。强制走"字段理解 → 描述画像 → ..." 五步固定流程，在 01_热线工单表 / 02_网格巡查 / 03_资源排班 三表上做交叉描述与诊断 ...
---
```

**好的 description 要包含**：

1. **何时调起**：场景或触发关键词（"用户问 X 部门为什么超时率高"）。
2. **角色定位**：一句话总结这是个什么 Agent。
3. **覆盖数据/工具/边界**：让 Agent 知道这个 Skill 能不能解决眼前任务。
4. **明确的负面约束**：写出 NOT 信号（"不替代部门做 P0/P1/P2 决策"），帮 Agent 在不该用的时候**不用**它。

避免：
- ❌ `description: 治理分析 Skill` ← 信息量为 0，匹配失败率高
- ❌ description 里写流程细节 ← 流程在 body 里，frontmatter 是匹配用的

---

## 五、固定流程 > 自由发挥

> 来自 PPT 关键页："**固定顺序比自由发挥更重要**"。

这是把 Skill 跟"长 Prompt"拉开差距的核心一点。**Agent 在分析类任务上最容易跑偏的方式是"一上来就下结论"——固定顺序把"先描述再归因再人工复核"刻进流程。**

**5 步标准模板**（适合数据诊断类）：

```
01 字段理解 → 02 描述画像 → 03 异常提取 → 04 多假设诊断 → 05 复核清单
   严禁盲调用    禁谈原因         仅标定事实       必须多假设比对      不可自动决策
```

每步结束**必须显式打 `[done]`**，否则下一步不允许进入。这一招对 Claude / GPT / 各类 Agent 都有效——它让"中间状态"变成显式产物。

---

## 六、强制输出模板（写死结构 > 自然语言）

> 来自 PPT：用 Markdown 模板减少散文式输出。

**为什么**：

1. **消除冗长废话**：强制按结构化字段输出。
2. **避免风险忽略**：必须在给定 Severity 选项中选一档。
3. **强制提供对比**：必须有"当前问题"与"备选方案"。
4. **后续可链接性测试**：用 Checklist 固定交付要件，提高后续追溯性。

**示范字段集**（适合任何分析类 Skill）：

```
Severity:           P1 | P2 | P3
Category:           <Risk Type>
Issue:              <Description>
Current Migration:  <Code>
Recommended:        <Alternative>
Pre-Deployment Checklist:  [ ]
```

**适合多源诊断的"事实卡片"模板**（来自本仓库参考 Skill）：

```
Fact_ID:               FACT-001
Description:           <一句话事实，不含原因>
Sources:               <来源表名 1 | 来源表名 2>
Fields:                <字段清单>
Method:                <统计方法 + 公式>
Time_Window:           <例：2025-09-01 ~ 2025-09-30>
Baseline:              <例：全市 9 月均值>
Confidence:            高 | 中 | 低（含一句话理由）
Proceed_to_Diagnosis:  Yes | No
```

**找不到数据时**：写 `N/A` 并把 `Confidence` 置为 "低"——**不要**编一个数值进去。

---

## 七、风险分级与成功标准（Severity Guidelines + Success Criteria）

来自 PPT 关键页："**Severity Guidelines + Success Criteria**"。

```
风险等级分级（Severity Guidelines）
P1 (Critical) | P2 (Important) | P3 (Nice-to-Have)

必须在 Skill 中明确控制什么是"致命风险"（如数据丢失），
什么是"一般化"。

输出质量底线（Success Criteria）
核心约束：如果 Skill 没有定义高风险底线，模型就无法区分
普通问题与高风险问题。

前置验收检验（前置预防点）：
All data loss risks identified / Rollback plans provided.
告诉模型，只有完整给出预防方案才算真正完成。
```

**怎么用**：

- 在 Skill 第二节"角色与红线"里把"高风险 / 一般化"两档写死。
- 在 Skill 第五节"自检清单"里写明"必须给出回滚方案 / 必须给出复核入口"才算完成。

---

## 八、Human-in-the-loop（HITL）必须是输出字段，不是事后补救

来自 PPT："**人类决策点必须成为输出字段**"。

```
哪些地方必须人工确认
- 涉及缺口验证、预算趋势背书、效益副作用评估

谁需要确认
- 涉及风险事项、业务专家、政策科、指挥中心或政务公开

确认什么
- 方案合法性、社会公平性与实际可操作性

解释性机制
- 方案必须说明为什么这条决策超出机器范围，需要人来核实
```

**怎么用**：

- Skill 输出模板里必须有一个字段叫 `Human_Review_Hook` 或 `Human_Decision_Point`——里面写**具体问题**：
  - ❌ "需要人工复核" ← 假大空
  - ✅ "为什么物业维修类工单被派到街道办而非住建局/物业公司？热线分派规则问题，还是 SLA 阶段责任未明？需要 城管 / 街道办 / 住建局 三方 1 周内出书面答复。" ← 可执行
- 复核清单要**写到归口部门 + 动作 + 期限**。

---

## 九、控制 Agent 的自由度（High / Medium / Low Freedom）

来自 PPT 关键页："**要根据任务脆弱性，给 Agent 设定合适的发挥空间**"。

| 自由度 | 适用场景 | 条件 |
|---|---|---|
| **High freedom**（高） | 基于文本的创作类 | 主体不固定 / 高度依赖个人风格 / 下文场景宽容 |
| **Medium freedom**（中） | 带争议的伪代码 / 推荐 | 存在主观 / 允许在小区间内变化但仍依据规则 |
| **Low freedom**（低） | 极度脆弱、易错的分析 / 诊断 | 核心约束：在固定的 Severity 选项中选一档、可解释、可被规则严格执行 |

**判断标准**：你的 Skill **错一次代价多大**？代价大 → 用 low freedom（固定模板 + 红线 + 强制自检）。

本仓库的 `multi-source-diagnosis` 是**典型 low freedom**——因为治理决策的错误代价极大。

---

## 十、自检清单（Testing Checklist）

来自 PPT："**测试清单与冗余机制**"。

```
主文件精简约束（Body 精简）
Keep SKILL.md body under 500 lines.
直觉：超过 500 行说明规则放散或信息冗余。

资料按需加载（Progressive Disclosure）
SKILL.md body (when triggers) + Bundled resources (as needed).
直觉：把复杂的示例（如字段示例、法规）拆分，
大模型按需调取。

测试验收清单（Testing Checklist）
[ ] Keywords tested + [ ] Intent patterns tested.
直觉：必须用测试用例验证一遍。
通过 Pre-flight Checklists 固定交付，提高后续追溯性。
```

**怎么落**：

- 主文件 ≤ 500 行；超出就拆 `references/` 子文档。
- 在 Skill 最后写自检清单：6–10 项，每项是一个可勾选的"必过"指标。
- 写出几条"测试关键词" / "触发模式"，方便 Agent 自检 description 是否被正确触发。

---

## 十一、案例：真实 Skill 的角色与边界（Skill 的角色与用途）

来自 PPT："**优秀案例一：skill-creator 的角色与用途**"——好的 Skill 首先要讲清楚自己是什么，能提供什么核心资产。

```
定位（Positioning）：
- modular
- self-contained
- package

提供能力（Capabilities）：
- workflows
- tool integrations
- domain expertise
- bundled resources

不是单次性 Prompt：
重是给 Agent 提供"任务与职责指南"。

封装特定领域：定义大模型操作所需的关键内容，分析、口径与工具使用规范。

交付结构化产物：
明确告诉模型，预备读出 Skill 后必须输出的内容、工作流以及领域专长。
```

---

## 十二、案例：data-migration-expert 的角色设定

来自 PPT："**优秀案例二：data-migration-expert 角色设定**"——高风险任务需要明确的职责底线。

```
原始位定位：声明风险底线
database migration expert / safe / reversible / won't corrupt production data.

拆解：角色设定不只是给 Agent 戴上"头衔"，
本质上是声明"明确的职责底线"。

治理分析示意：明确职责底线

不要逾停业务：仅在已有平台权限工具的范围内进行分析，
不得违反业务约束。

不要逾权限：仅显示风险或基本数据的分析，
不要赋予 Skill 越权能力。

不要逾权限论：保证分析结果是安全的、可回溯的。
```

**本仓库 `multi-source-diagnosis` 的"红线"小节就是这一原则的落地：**

- R1 数据边界（哪些表能交叉、哪些只能引用）
- R2 规则引用边界（5 号文档不能当判决书）
- R3 污染隔离（7 号文件碰都不碰）
- R4 多假设强制
- R5 顺序强制
- R6 决策回避（不替部门拍板）

---

## 十三、Skill 写完之后的运行步骤

来自 PPT 关键页："**第二步：加载 Skill 并运行样例**"——先用小样例跑通，不要直接跑复杂任务。

```
先选简单问题            ← 用单一切入点测试基础连通性
  ↓
检查是否触发正确步骤    ← 对照 Skill 文本中的执行顺序进行排查
  ↓
检查是否读取正确数据    ← 验证是否提取了匹配的证据记录
  ↓
不通过时先修 Skill      ← 局部未跑通前，绝不急着扩大范围
  ↓
完整测试
```

**实践提示**：

可以先让它单独识别物业维修复投诉相关记录，并检查是否按规则输出来源 + 复核点，
而不是一上来就让它做全月度深度诊断。

---

## 十四、Skill 写作清单（写完后逐条勾选）

复制下面这份清单作为自检：

```
- [ ] frontmatter 有 name + description，描述清楚"何时调起 + 干什么 + 边界"
- [ ] body < 500 行
- [ ] §一"何时调用本 Skill"列出至少 1 个触发条件和至少 1 个"不要用"的反例
- [ ] §二"角色与红线"写出至少 3 条红线
- [ ] §三"固定流程"分成 3-7 步，每步有禁忌
- [ ] §四"强制输出模板"是结构化字段而非散文
- [ ] 模板里包含至少 1 个 Human_Review_Hook 字段
- [ ] §五"自检清单"至少 6 项可勾选指标
- [ ] §六"最小可运行样例"给出 input 和最小 output 形态
- [ ] §七"常见跑偏与纠正"是个表格
- [ ] 在 Claude Code / Claude.ai / QClaw 任一环境跑过至少 1 次
- [ ] 跑出来的产物存档为 run-report.md
```

跑通这份清单，你的 Skill 在课堂上就是合格交付。

---

## 引用

- [Anthropic — Agent Skills overview](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
- 本仓库参考 Skill：[`skills/multi-source-diagnosis/SKILL.md`](../skills/multi-source-diagnosis/SKILL.md)
- 本仓库示范跑通结果：[`submissions/jie-feng/run-report.html`](../submissions/jie-feng/run-report.html)
