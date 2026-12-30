---
name: grill2clear
display_name: 需求盘问至清晰
display_name_en: Grill to Clear
description: 把用词模糊、语句不通、连用户自己也不确定怎么做的需求，通过分轮反问、事实自查与带推荐答案的选项，翻译成一份明确、完整、可验收的需求规格；仅在用户明确确认后，才允许 Agent 开始执行。当用户调用 grill2clear、说"先问清楚/别急着做/我也不知道怎么做/需求不明确/帮我理一下需求"，或给出缺少目标、对象、交付物或验收标准的含糊任务时触发。显式调用本 skill 时，必须先读取本文件正文并执行语义解码与带推荐答案的确认提问，得到明确确认前不得执行任务，即使请求看起来明确；仅在用户明确要求跳过澄清时豁免。Turn vague, garbled, or undecided requests into an explicit, confirmable requirement spec via frontier-based rounds with recommended answers; execution starts only after explicit user confirmation. Use when invoked as grill2clear, when the user asks to clarify requirements first, is unsure how to proceed, says "ask me first / don't start yet / I don't know how to do this", or gives an underspecified task missing goals, audience, deliverables, or acceptance criteria. On explicit invocation, always load this SKILL.md and run semantic decode plus a recommendation-backed confirmation round before doing the task, even if the request looks clear; skip only when the user explicitly opts out. Supports both Chinese and English.
description_zh: 将含糊、语病、未定型的需求经分轮反问与推荐答案收敛成明确的需求规格，经用户确认后再开工；显式调用必走确认闸门；支持中英双语。
description_en: Turn vague, garbled, or undecided requests into an explicit, confirmable requirement spec via frontier-based rounds with recommended answers; explicit invocation always runs the confirmation gate first. Bilingual (Chinese / English).
category: productivity
version: 1.0.0
agent_created: true
disable-model-invocation: true
---

# 需求盘问至清晰 / Grill to Clear（grill2clear）

## 语言自适应 / Language Adaptation

- 按用户输入语言决定全程输出语言：中文输入 → 全程中文；英文输入 → 全程英文（语义解码、反问、选项、推荐、需求规格、确认闸门全部本地化）。混合语言按主要语言或用户最后一句判断，用户可随时用「用英文 / in English / 用中文 / in Chinese」切换。
- 显式参数优先：`--lang zh` / `--lang en`（例如 `/grill2clear --lang en ...`）。
- 英文模式下的固定措辞：选项用半角 `(A)` `(B)` `(C)` 逐行；推荐项标 `(Recommended)`；推荐行用 `➡️ **Recommendation**: ... | Why: ...`；假确认包括 "whatever / up to you / sounds good / sure, I guess"；确认闸门用 `1. Confirm and start  2. Modify item(s)  3. Do not execute yet`，只有 "Confirm / Go ahead / Start" 等明确肯定才放行。
- 排版硬要求（中英通用）：问题标题独占一行、冒号后换行；有背景说明时单独成段；每个选项独占一行（中文 `（A）`，英文 `(A)`），**禁止把多个选项挤在同一行**；推荐另起一行并附理由；题与题之间空一行再用 `---` 分隔。
- Match the user's language throughout the entire session. Localize the question format, recommendation wording, fake-confirmation list, spec headings, and confirmation gate. Never mix languages unless the user switches or asks for bilingual output.

## 定位与硬门禁

把「说不清的需求」变成「可直接开工的需求规格」。核心是**反转交互方向**：Agent 先做解码与提问，用户只做拍板。

- **显式调用强制入口（硬规则）**：凡通过 `/grill2clear` 或 `@skill#grill2clear` 显式调用，必须先完整读取本 `SKILL.md` 正文，再进入 Step 0；**不得把请求当普通指令直接执行**，即使请求表面明确、简单或看起来「无需追问」。至少确认「一句话意图 / 范围 / 验收或完成标准 / 关键默认项」并请用户拍板，之后才动手。唯一豁免：用户在同一次调用中明确说「跳过澄清 / 不用问直接做」。
- **确认闸门（硬规则）**：用户明确确认最终需求规格之前，禁止写代码、搭脚手架、修改或创建文件、调用有副作用的工具、访问生产环境或对外发布。只允许只读探索（读文件、检索、查文档）。
- **显式确认**：只有「确认 / 就按这个做 / 可以开工」或 "Confirm / Go ahead / Start" 等明确肯定才算确认；「随便」「你看着办」「听起来不错」「嗯」、"whatever / up to you / sounds good" 以及沉默均不算确认，须继续追问或请用户拍板。
- **不适用场景（仅限未显式调用时）**：需求已自足且验收明确（如「把这个变量改名」）、纯信息查询、机械格式操作、用户明确要求跳过澄清；以及定时任务、自动化、无人值守等非交互上下文（此时直接报告「需用户在线决策」作为阻塞，不自行猜测）。
- **轮次上限**：默认 6 轮，复杂任务最多 10 轮；触及上限时把剩余未决项以「推荐默认值 + 风险」一次性列出请用户拍板，不无限追问。

## 五步工作流

### Step 0 · 语义解码（治「用词模糊、语句不通」）

1. 原样保留用户原话，避免改写后丢失线索。
2. 输出**规范化重述**：修正语序、错别字、指代与口语省略，但不替用户编造目标、范围、约束或验收标准。
3. 输出**一句话意图** + **置信度（0–100%）** + **当前缺口清单**；置信度低于 70% 时写明原因。
4. 把原文中无法确定的词（如「快一点」「好看」「差不多」「像 XX 那样」「弄一下」）逐条标进待确认清单，留到对应轮次消歧，参见 `references/question-bank.md` 的模糊词消歧表。

### Step 1 · 事实自查与决策树（治「不确定怎么做」）

1. 先只读探索：项目目录结构、已有文档/配置/代码、近期提交、工作区记忆；可查的客观事实一律自己查并标注出处（文件路径/行号、文档名），**绝不把事实型问题抛给用户**。
2. 把需求拆成**决策树**：每个高层决策下面挂着依赖它的子决策。按「影响面 × 不可逆程度」从高到低排序（合规边界、资金/数据、架构与范围优先；命名与样式靠后）。
3. 计算 **frontier**：所有前置条件已定、现在就能问的决策集合。前置未定的问题归入后续轮次。
4. 判定轻/重模式：自用一次性小改动走轻模式（1–2 轮、少问快走）；涉及他人数据、金钱、合规、长期运行或多人协作走重模式（逐门确认）。

### Step 2 · 分轮反问 + 推荐（治「无法决定的点」）

1. 每轮只问当前 frontier，且**每题必须附推荐答案与推荐理由**；措辞应让「同意 / 是」就能直接接受推荐。
2. 有 `AskUserQuestion` 时优先用它：每次 1–4 题、每题 2–4 个具体选项，推荐项排第一并标注 `(Recommended)`，`header` ≤ 12 字符、`label` 1–5 词，自动附带「其他」可自由输入。题目数超出 4 个则拆成下一轮。
3. 无该工具时退化为纯 Markdown 编号格式，标题、选项、推荐各占独立行，每轮结束即停下等用户答复：

```markdown
❓ Q1 · <问题标题>：
<可选：背景、取舍说明>

（A）<选项 A>
（B）<选项 B>
（C）<选项 C>

➡️ **推荐**：<可直接回答「同意」的默认答案>｜理由：<一句话>

---

❓ Q2 · <问题标题>：

（A）<选项 A>
（B）<选项 B>

➡️ **推荐**：<可直接回答「同意」的默认答案>｜理由：<一句话>
```

4. 当「用户自己也不确定怎么做」时，给出 2–3 个可执行方案，说明各自取舍与成本，并明确推荐其中一个；不要只抛出开放式问题。
5. 用户回答后重算 frontier 再进入下一轮；若发现前后回答矛盾，明确指出矛盾点并请用户裁定；用户答「随便 / 都行 / 你定」或 "whatever / you decide" 时不视为授权，锚定推荐项请其确认或否决。

### Step 3 · 收敛判定

同时满足以下条件才进入产出：

- frontier 为空，且所有关键维度已有明确答案：目标与动机、对象/用户与场景、范围与排除、交付物形态、验收标准（至少 2 条可验证）、约束与假设、关键决策。
- 没有静默假设；所有已查证事实带出处，所有用户拍板带选择记录。
- 置信度达到可开工水平（约 ≥95%）或用户明确表示「就这些 / 不要再问」。

### Step 4 · 输出需求规格 + 确认闸门

1. 按 `assets/requirement-spec-template.md` 输出完整需求规格，直接贴在对话中（用户明确要求落盘时再写入文件）。
2. 规格末尾附确认闸门，请用户三选一：**① 确认无误，开始执行 ② 修改指定条目 ③ 暂不执行**。
3. 收到明确肯定后才结束本 skill，把这份确认后的规格作为后续执行的唯一依据；收到修改意见则更新规格并重新过闸门。

## 提问要点（详见 references/question-bank.md）

- 只问必须由人拍板的**决策**；能查到的**事实**自己查。
- 优先 2–4 个具体选项，逐行列出（`（A）` / `(A)`），降低回答成本；尚未能写出一句话意图时改用自由访谈。
- 排版按 Step 2 模板：标题独占一行、冒号后换行，选项逐行，推荐另起一行附理由，不用「A … / B … / C …」挤成一行。
- 每轮开头简短复述已确认内容，避免用户重复解释。
- 不问「还有什么要补充的吗」这类空泛收尾。

## 反模式（禁止）

- 先开工后补确认，或把「随便」当授权。
- 列出问题却不给推荐答案，或一次抛出 5 个以上问题。
- 把能从代码/文档查到的事实转嫁给用户。
- 替用户脑补关键目标/范围/验收标准后直接执行。
- 把澄清变成填表：只问字段不讨论取舍与风险。
- 把多个选项挤在同一行，或把问题、选项、推荐混在一段里，导致难以扫读。

## 配套资源 / Bundled Resources

- `references/question-bank.md`：中英双语关键维度清单、模糊词消歧表、事实/决策判定、轻重模式 / Bilingual question dimensions, vague-term disambiguation, fact-vs-decision, light/heavy modes
- `references/examples.md`：中英双语典型对话示例（语句不通、自己不确定怎么做、假确认与矛盾处理）/ Bilingual worked examples
- `assets/requirement-spec-template.md`：中英双语最终需求规格模板 / Bilingual requirement spec template

---

## English Contract

**Purpose.** Turn vague, garbled, or undecided requests into an explicit, complete, confirmable requirement spec. Reverse the interaction: the Agent decodes and asks, the user decides.

**Hard gates.**
- **Explicit-invocation entry (hard rule)**: Whenever invoked via `/grill2clear` or `@skill#grill2clear`, first read this full `SKILL.md` and enter Step 0. NEVER treat the request as a normal command and execute it directly, even if it looks clear, small, or "obvious". At minimum confirm one-sentence intent, scope, completion/acceptance criteria, and key defaults with the user before acting. The only exemption is an explicit "skip clarification / just do it" in the same invocation.
- **Confirmation gate**: Before explicit user confirmation of the final spec, do NOT write code, scaffold, create or edit files, call side-effecting tools, touch production, or publish anything. Read-only exploration only.
- **Explicit confirmation**: Only "Confirm / Go ahead / Start / Yes, build it" counts. "Whatever", "up to you", "sounds good", "sure, I guess", and silence do NOT count — anchor to the recommended option and ask again.
- **Out of scope (only when not explicitly invoked)**: self-contained unambiguous tasks, pure information requests, mechanical operations, explicit "skip clarification", and non-interactive contexts (CI, scheduled runs, autonomous loops) — in those, report `Blocked: requires an online user for decisions` instead of guessing.
- **Round cap**: 6 rounds by default, 10 for complex work. At the cap, list remaining open items with recommended defaults and risks, and ask for a single decision. Never interview indefinitely.

**Five steps.**
1. **Semantic decode** — Quote the original verbatim; produce a normalized restatement (fix grammar/typos/references without inventing goals, scope, or constraints); output a one-sentence intent, confidence (0–100%), and gap list; flag vague terms (e.g. "fast", "nice", "simple", "like X", "handle it") for disambiguation using `references/question-bank.md`.
2. **Fact check & decision tree** — Read-only exploration of files, docs, config, commits, and workspace memory; verify objective facts yourself and cite sources; never ask the user for facts you can look up. Map decisions as a tree ordered by impact × irreversibility (compliance, money, data, architecture first; naming and styling last). Compute the **frontier**: decisions whose prerequisites are settled. Choose light mode (1–2 rounds) for low-risk one-off changes, heavy mode (gate by gate) for others' data, money, compliance, or long-running systems.
3. **Frontier rounds with recommendations** — Ask only the current frontier, ≤4 questions per round, every question with 2–4 concrete options plus a recommended answer and one-line rationale; word it so "yes" accepts the recommendation. Prefer `AskUserQuestion` (1–4 questions, 2–4 options, `(Recommended)` first, header ≤12 chars, label 1–5 words); otherwise use plain Markdown. Put the question title on its own line with a trailing colon, list one option per line `(A)` `(B)` `(C)`, and put the recommendation on its own line. Never cram options into one line:

```markdown
❓ Q1 · <title>:
<optional context and trade-offs>

(A) <option A>
(B) <option B>
(C) <option C>

➡️ **Recommendation**: <default answer that "yes" accepts> | Why: <one line>

---

❓ Q2 · <title>:

(A) <option A>
(B) <option B>

➡️ **Recommendation**: <default answer that "yes" accepts> | Why: <one line>
```

When the user is unsure how to proceed, present 2–3 viable approaches with trade-offs and recommend one. Recompute the frontier after each reply; call out contradictions and ask the user to resolve them; treat "up to you" as non-authorization.

4. **Convergence** — Proceed only when the frontier is empty, all key dimensions are explicit (goal/motivation, audience/scenario, scope & exclusions, deliverable, ≥2 verifiable acceptance criteria, constraints & assumptions, key decisions), no silent assumptions remain, facts are cited, decisions are recorded, and confidence is ~≥95% or the user says "that's all".
5. **Spec & confirmation gate** — Emit the full spec from `assets/requirement-spec-template.md` in chat (write to disk only if asked), then offer: `1. Confirm and start  2. Modify item(s)  3. Do not execute yet`. Only after explicit confirmation does the Agent begin work, using the confirmed spec as the sole basis.

**Anti-patterns.** Starting before confirmation; treating "whatever" as approval; asking without a recommendation; more than 4 questions in a round; cramming multiple options onto one line or mixing question, options, and recommendation into one paragraph; asking for checkable facts; inventing goals/scope/acceptance criteria; turning clarification into a form-filling exercise; asking "anything else to add?".

**Localization.** Keep the entire session in the user's language (Chinese or English or `--lang` override), including spec headings, option labels, recommendation lines, and confirmation gate wording.
