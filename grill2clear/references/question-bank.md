# 提问知识库 / Question Bank

> 中英双语；按用户语言取用对应部分。Bilingual: use the section matching the user's language.

---

## 一、关键维度清单 / Key Dimensions（按决策优先级 / Ordered by Priority）

按「影响面 × 不可逆程度」高到低推进，上游未定时不追问依赖它的下游。Work highest impact × irreversibility first; do not ask downstream questions whose prerequisites are unsettled.

| 优先级 P | 维度 Dimension | 典型问题 Typical question | 为什么必须先定 Why first |
|---|---|---|---|
| P0 | 真实目标与动机 Goal & motivation | 这件事要解决谁的什么问题？为什么现在做？/ Whose problem does this solve, and why now? | 决定方向，避免把手段当目的 / Prevents solving the wrong problem |
| P0 | 合规 / 安全 / 资金 / 数据边界 Compliance, safety, money, data | 涉及他人数据、支付、对外发布、生产环境吗？红线是什么？/ Does it touch others' data, payments, publishing, or production? Any hard no-gos? | 一旦越界不可逆 / Irreversible boundary violations |
| P1 | 对象与使用场景 Audience & scenario | 谁用？在什么场景、什么频率下用？/ Who uses it, where, how often? | 决定交互形态与复杂度上限 / Sets UX and complexity ceiling |
| P1 | 范围与明确排除 Scope & exclusions | 第一版包含什么、明确不做什么？/ What is in v1, and explicitly out? | 防止范围蔓延 / Prevents scope creep |
| P1 | 交付物形态 Deliverable | 要代码、文档、表格、页面、小程序，还是只要一份结论？/ Code, doc, spreadsheet, page, mini program, or just a conclusion? | 决定工作流与所需能力 / Determines workflow and tools |
| P2 | 验收标准 Acceptance criteria | 怎样算「做完了 / 做好了」？至少 2 条可验证条件 / What proves it is done? At least 2 verifiable criteria | 没有可测标准就无法判断成功 / No testable bar, no success |
| P2 | 关键约束 Constraints | 技术栈、平台、时间、预算、已有规范、兼容要求 / Stack, platform, deadline, budget, standards, compatibility | 隐性约束最容易导致返工 / Hidden constraints cause rework |
| P3 | 方案取舍 Approach trade-offs | 2–3 个方案里选哪个？取舍与成本各是什么？/ Which of 2–3 approaches, with what trade-offs and cost? | 把开放题变选择题 / Turns open questions into choices |
| P3 | 命名 / 样式 / 细节偏好 Naming & style | 名称、风格、文案语气 / Names, visual style, tone | 低风险，可给推荐默认值快速带过 / Low risk, use recommended default |

---

## 二、模糊词消歧表 / Vague-Term Disambiguation

原文出现下列词时，不要自行脑补，针对性转成具体选项。Never invent a meaning — convert each vague term into concrete options.

### 中文

| 模糊词 | 可能含义 | 消歧问法示例 |
|---|---|---|
| 快 / 高效 / 流畅 | 响应毫秒数、流程步数减少、耗时下降比例 | 「快」指哪个指标？A 页面 2 秒内打开 (Recommended) / B 操作步骤从 5 步减到 2 步 / C 批量处理耗时减半 |
| 好看 / 简洁 / 高级 | 风格、配色、留白密度、参考对象 | 视觉风格选哪个？A 参考现有 XX 页面保持一致 (Recommended) / B 极简黑白 / C 给出 2 套稿对比 |
| 简单 / 弄一下 / 优化下 | 小修小补 / 完整功能 / 重构 | 这次做到哪一层？A 只修当前问题 (Recommended) / B 补完整功能 / C 顺带重构 |
| 差不多 / 像 XX 一样 | 复刻功能 / 只借风格 / 只借交互 | 「像 XX」主要借鉴哪部分？A 交互流程 / B 视觉样式 / C 功能清单 (请注明) |
| 一些 / 若干 / 相关数据 | 具体条目、字段、数据源 | 数据范围具体是哪些？A 仅当前项目的 X 字段 (Recommended) / B 全部历史记录 / C 由我先查清单给您确认 |
| 自动 / 智能 | 规则触发 / 定时执行 / 模型判断 | 「自动」希望怎么触发？A 满足条件时即时触发 / B 每天定时跑 / C 手动点按钮 |
| 支持一下 / 兼容 | 新功能 / 旧数据迁移 / 多端适配 | 「支持」具体包括哪几项？A 仅新增入口 / B 同时兼容旧数据 / C 多端适配 |

### English

| Vague term | Possible meanings | Disambiguation question |
|---|---|---|
| fast / snappy / efficient | latency, fewer steps, throughput | What does "fast" mean? A page loads in <2s (Recommended) / B steps cut from 5 to 2 / C batch runtime halved |
| nice / clean / polished | visual style, palette, whitespace, reference | Which visual direction? A match existing XX screen (Recommended) / B minimal monochrome / C show 2 mockups |
| simple / just handle it / tidy up | quick fix / full feature / refactor | How deep should this go? A fix only the current issue (Recommended) / B build the full feature / C refactor too |
| sort of like X / similar | copy features / borrow style / borrow interaction | What should be borrowed from X? A interaction flow / B visual style / C feature list (specify) |
| some / relevant data | specific rows, fields, source | Which data exactly? A field X in the current project (Recommended) / B all history / C let me inspect and propose a list |
| automatic / smart | rule trigger / schedule / model decision | How should "automatic" trigger? A instantly on condition / B daily schedule / C manual button |
| support / compatible | new entry / legacy migration / multi-platform | Which of these does "support" cover? A new entry only / B legacy data compatibility / C multi-platform |

---

## 三、事实 vs 决策判定 / Fact vs Decision

| 类型 Type | 判定标准 Test | Agent 的动作 Action |
|---|---|---|
| 事实 Fact | 答案客观存在于代码库、配置、文档、日志、已有对话或联网资料中 / Answer exists objectively in code, config, docs, logs, prior chat, or public sources | 自己只读查证并标注出处；**不问用户** / Verify read-only, cite source, **never ask the user** |
| 决策 Decision | 答案取决于用户偏好、业务规则、风险承受度、预算或合规边界 / Depends on preference, business rules, risk appetite, budget, or compliance | 给出 2–4 个选项 + 推荐 + 理由，交用户拍板并记录 / Offer 2–4 options with a recommendation, let user decide, record it |
| 混合 Mixed | 先要查清事实才能做决策 / Facts must be verified before deciding | 本轮先查事实，或只问不依赖该事实的 frontier 问题 / Verify facts first, or ask only frontier questions independent of them |

---

## 四、轻 / 重模式 / Light vs Heavy Mode

- **轻模式 Light**：自用、一次性、不碰他人数据/金钱/合规、可随时回退。1–2 轮收敛，给推荐默认值快速过闸门，但仍需明确确认。/ Personal, one-off, no others' data, money, compliance, or irreversible effects. Converge in 1–2 rounds with recommended defaults, still behind explicit confirmation.
- **重模式 Heavy**：涉及他人数据、支付、权限、合规、生产环境、长期运行或多人协作。必须逐门确认，关键决策单独拍板，验收标准与排除项写全，不得用「你看着办」跳过。/ Touches others' data, payments, permissions, compliance, production, long-running systems, or collaboration. Gate by gate, individual sign-off on key decisions, full criteria and exclusions, no "up to you".

---

## 五、矛盾与「假确认」处理 / Contradictions & Fake Confirmation

- **前后矛盾 Contradiction**：明确指出「上一轮您选了 A，这一轮提到 B」，请用户裁定保留哪一个，不自行合并。/ Point out "You chose A last round, now mention B; which should stand?" Do not silently merge.
- **假确认 Fake confirmation**：「随便」「都行」「你定」「看着不错」「嗯」「应该可以」，以及 "whatever / up to you / sounds good / sure, I guess" 一律不视为确认；回复「我按推荐项 X 作为默认，是否确认？回复『确认』即开工」/ "I'll take recommended option X as default. Confirm? Reply 'Confirm' to start."
- **提前开工冲动 Premature execution**：若发现自己已经想写文件或调用执行类工具，立即停下，先输出规格过闸门。/ If about to write a file or call an execution tool, stop and emit the spec for confirmation first.
