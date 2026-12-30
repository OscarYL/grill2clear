# 需求规格 / Requirement Spec：<一句话标题 / One-line Title>

> 状态 Status：待用户确认 / Pending confirmation（未确认前不得执行 / Do not execute until confirmed）
> 生成日期 Date：YYYY-MM-DD｜置信度 Confidence：XX%｜语言 Language：中文 / English
> 输出时只保留所选语言，删除另一语言与括号内的说明。Emit only the chosen language; drop the other and these notes.

## 0. 原始需求与语义修复 / Original Request & Semantic Repair

- **用户原话 / Verbatim request**：「<逐字保留 / quote verbatim>」
- **规范化重述 / Normalized restatement**：<修正语序、错别字、指代，不补造关键意图 / fix grammar and references without inventing intent>
- **语义修复说明 / Repair notes**：<改了哪些词/指代；哪些模糊词已转入待确认项 / what was fixed and which vague terms moved to open items>
- **原话歧义词处理 / Vague-term resolutions**：<模糊词 → 最终确认的具体含义 / vague term → confirmed meaning>

## 1. 一句话目标 / One-Sentence Goal

<把真实目标写清楚，区分「用户想要的目的」与「用户最初提到的手段」/ State the real goal, separating the desired outcome from the initially mentioned means>

## 2. 背景、动机与用户场景 / Context, Motivation & Scenario

- **为什么要做 / Why now**：<解决的痛点、触发时机 / pain point and trigger>
- **目标用户 / 使用对象 / Audience**：<谁 / who>
- **使用场景与频率 / Scenario & frequency**：<何时、何地、怎么触发 / when, where, how often>

## 3. 范围 / Scope

- **包含 / In Scope**：逐条列出 / list item by item
- **明确排除 / Out of Scope**：逐条列出，并注明用户是否同意排除 / list explicitly, noting user agreement

## 4. 功能与行为明细 / Functional & Behavioral Details

| 编号 ID | 功能 / 行为 Feature / Behavior | 输入与触发 Input / Trigger | 预期输出 / 规则 Expected Output / Rules | 异常与边界 Errors / Edge Cases |
|---|---|---|---|---|
| F1 | | | | |

## 5. 交付物与形态 / Deliverables & Format

- **交付物 / Deliverable**：<代码 / 文档 / 表格 / 页面 / 小程序 / 仅结论 | code / doc / spreadsheet / page / mini program / conclusion only>
- **存放位置与格式 / Location & format**：<具体路径、格式、命名规范（如已确认）/ path, format, naming if confirmed>
- **不在本次交付内 / Not included**：<明确列出 / list explicitly>

## 6. 验收标准 / Acceptance Criteria（至少 2 条可验证 / at least 2 verifiable）

1. <可观察、可测的条件 / observable, testable condition>
2. <可观察、可测的条件 / observable, testable condition>
3. <可选：负面用例 / 边界条件 / optional: negative or edge case>

## 7. 约束与已查证事实 / Constraints & Verified Facts

- **约束 / Constraints**：技术栈、平台、时间、预算、合规、权限、兼容性 / stack, platform, deadline, budget, compliance, permissions, compatibility
- **已查证事实（Agent 自查）/ Verified facts (Agent-checked)**：<事实 + 出处（文件路径/行号、文档名、链接）/ fact + source (path/line, doc name, URL)>
- **显式假设 / Explicit assumptions**：<若存在未拍板的默认值，逐条标注「假设：…；风险：…」/ list any defaulted values as "Assumption: ...; Risk: ...">

## 8. 已定决策记录 / Settled Decisions

| 编号 ID | 决策点 Decision | 候选方案 Options | 用户选择 User choice | 推荐是否一致 Matches recommendation |
|---|---|---|---|---|
| D1 | | A / B / C | | 是 / 否 · Yes / No |

## 9. 未决项与风险 / Open Items & Risks

- **未决项 / Open items**：<若触及轮次上限仍有未定项，逐条列出并附推荐默认值 / list remaining items with recommended defaults>
- **主要风险 / Key risks**：<返工、合规、依赖、不可逆操作 / rework, compliance, dependency, irreversible actions>

## 10. 下一步与确认闸门 / Next Step & Confirmation Gate

**请确认以上需求规格，三选一 / Confirm this spec, choose one:**

1. **确认无误，开始执行 / Confirm and start**（Agent 将仅依据本规格开工 / Agent works solely from this spec）
2. **修改指定条目 / Modify item(s)**（请注明编号与改法，将更新规格后再次确认 / specify IDs and changes; spec will be updated and re-confirmed）
3. **暂不执行 / Do not execute yet**（保留规格，不采取任何执行动作 / keep spec, take no action）
