# grill2clear

**先把模糊需求问清楚，再让 Agent 开工。 / Turn vague requests into a clear spec before any agent starts work.**

[简体中文](#简体中文) · [English](#english)

> 一条 `/grill2clear` 命令，把用词模糊、语句不通、连自己都不确定怎么做的需求，翻译成一份**明确、完整、可确认的需求规格**；用户明确点头后，Agent 才开始执行。
>
> **它的意义不只是「需求更明确」，更是把成本前移：不让 Agent 在错误方向上烧掉几千 token 和几十分钟，再推倒重来。**
>
> **中英双语支持**：Skill 与本文档均支持中文与英文，输出语言自动跟随用户输入（也可 `--lang zh` / `--lang en` 显式指定）。

> One `/grill2clear` command turns vague, garbled, or undecided requests into an **explicit, complete, confirmable requirement spec**. The Agent starts work only after explicit user confirmation.
>
> **It is not just about clearer requirements — it is about moving cost upstream: preventing an agent from burning thousands of tokens and tens of minutes in the wrong direction, then throwing the work away.**
>
> **Bilingual**: both the skill and this README support Chinese and English. Output language follows the user's input automatically, or can be pinned with `--lang zh` / `--lang en`.

---

<a id="简体中文"></a>

# 简体中文

## 为什么需要它

大多数 Agent 的失败不是「写不出来」，而是「写错了方向」：

| 常见场景 | 不澄清的后果 |
|---|---|
| 需求用词模糊、语句不通（「那个啥…帮我整个表，弄好看点」） | Agent 自行脑补目标与范围，产出与预期相去甚远 |
| 用户自己也不确定怎么做 | Agent 默认选了最贵/最复杂的方案，或者反复试探 |
| 关键约束没说（合规、用户对象、验收标准） | 写到一半发现方向错了，前面全部作废 |
| 来回拉扯好几轮才对齐 | 上下文越滚越长，token 与耐心一起消耗 |

「直接开干」省了第一分钟，却常常赔上后面几十分钟；「无限追问」又会把人烦死。`grill2clear` 用一套结构化机制把这两头都收住：**该查的自己查、该问的按依赖分轮问、每题给推荐、对齐后签字再开工。**

## 省 token、省时间的具体机制

节省不是口号，来自 7 条硬约束：

| 浪费来源 | grill2clear 的做法 | 实际效果 |
|---|---|---|
| 方向错了全量返工 | **确认闸门**：未明确确认前禁止写代码、改文件、调用有副作用的工具 | 错误方向不产生一行产出，最贵的返工被拦在起点 |
| 把能查的事实反问用户 | **事实自查**：只读检索代码、配置、文档、记忆并标注出处；只把「决策」交给用户 | 省掉 1–2 轮无效往返，也不让用户替 Agent 干活 |
| 一次塞十几个问题 / 没完没了 | **frontier 分轮**：只问前置已定的决策，每轮 ≤4 题，默认 6 轮上限（复杂最多 10 轮） | 上下文长度可控，追问不会失控 |
| 开放式问答反复澄清 | **每题必带推荐答案 + 理由**，措辞让「同意」就能接受 | 把问答题变成确认题，用户一键拍板 |
| 简单改动也要盘问半天 | **轻 / 重模式**：自用一次性小改动 1–2 轮快走；涉及他人数据、金钱、合规才逐门确认 | 小事不折腾，大事不遗漏 |
| 需求散落在聊天记录里 | **结构化需求规格 + 已定决策记录**，可作为后续执行的唯一依据 | 执行阶段不再重复对齐，上下文可随时交接 |
| 用户说「随便 / 你看着办」 | **假确认拦截**：不视为授权或确认，锚定推荐项请其明确拍板 | 避免「以为同意了」导致的大规模返工 |

> 说明：以上是流程机制带来的节省，不是实测基准数字。省下的量取决于任务复杂度——越是容易跑偏的任务，收益越明显。

## 工作流程

```mermaid
flowchart TD
    A["/grill2clear + 原始需求"] --> B["Step 0 语义解码<br/>原话照录 · 规范化重述 · 一句话意图 · 置信度 · 歧义词"]
    B --> C["Step 1 事实自查 + 决策树<br/>只读查证并标出处 · 按影响面排序 · 计算 frontier"]
    C --> D["Step 2 分轮反问 + 推荐<br/>每轮 ≤4 题 · 2–4 选项 · 推荐排第一"]
    D --> E{"用户答复<br/>frontier 是否清空?"}
    E -- "仍有未定决策" --> D
    E -- "已清空 / 达轮次上限" --> F["Step 3 收敛判定<br/>关键维度齐全 · 无静默假设 · 置信度 ≥95%"]
    F --> G["Step 4 输出需求规格 + 确认闸门"]
    G --> H{"用户明确确认?"}
    H -- "修改条目" --> D
    H -- "否 / 暂不执行" --> I["不采取任何执行动作"]
    H -- "是：确认开工" --> J["Agent 仅依据确认后的规格开始工作"]
```

### 五个步骤做什么

1. **语义解码（治「用词模糊、语句不通」）**：原话照录，修正语序/错别字/指代，但**绝不替用户编造目标、范围或验收标准**；输出一句话意图、置信度与当前缺口，歧义词进入待确认清单。
2. **事实自查与决策树（治「不确定怎么做」）**：先只读查证项目事实并标注出处；把需求拆成决策树，按「影响面 × 不可逆程度」排序，算出当前可问的 frontier；判定轻/重模式。
3. **分轮反问 + 推荐（治「无法决定的点」）**：只问当前 frontier，每题附 2–4 个具体选项与推荐理由；用户不确定怎么做时，先给 2–3 个方案及取舍。优先使用 `AskUserQuestion`，无该工具时退化为「标题独占一行、选项逐行 `(A)` / `（A）`、推荐另起一行」的 Markdown 格式。
4. **收敛判定**：frontier 为空，目标、对象与场景、范围与排除、交付物、≥2 条可验收标准、约束与决策全部明确，没有静默假设。
5. **输出需求规格 + 确认闸门**：给出完整规格，请用户三选一（确认开工 / 修改条目 / 暂不执行）；**只有明确肯定才放行执行**。

## 与同类 Skill 的区别

| 项目 | 侧重 | 产出 | 轮次控制 | 中文语病/模糊词处理 | 双语支持 |
|---|---|---|---|---|---|
| `grill-me` / `grilling` | 压测已有计划与设计 | 会话内共识 | 无硬上限 | 无专门处理 | 英文为主 |
| `interview-me` | 挖掘真实意图，置信度驱动 | 复述确认 | 一问一答 | 无专门处理 | 英文为主 |
| `brainstorming` | 设计探索与方案对比 | 设计文档 + 实施计划 | 一节一确认 | 无专门处理 | 英文为主 |
| **grill2clear** | **从「说不清」到「可开工」的全链路** | **可验收的需求规格 + 决策记录** | **frontier 分轮 + 6/10 轮上限 + 假确认拦截** | **语义解码 + 模糊词消歧表** | **中英双语** |

`grill2clear` 吸收了上述项目的核心方法论，但针对「用户表达本身就含糊、甚至语句不通」的中文场景做了加强，并把「省 token / 防返工」做成显式硬约束。单文件主流程 + 两份双语参考 + 一份双语模板，无脚本、无外部依赖。

## 安装

适用于 WorkBuddy（兼容 SKILL.md 规范的 Agent 也可直接使用）。

**方式一：用户级安装（推荐，所有项目可用）**

```bash
cp -r grill2clear ~/.workbuddy/skills/grill2clear
```

Windows PowerShell：

```powershell
Copy-Item -Recurse .\grill2clear "$env:USERPROFILE\.workbuddy\skills\grill2clear"
```

**方式二：项目级安装（随仓库共享）**

```bash
cp -r grill2clear <你的项目>/.workbuddy/skills/grill2clear
```

**方式三：解压分发包**

解压 `dist/grill2clear.zip` 到上述任一 `skills` 目录即可（zip 内已含 `grill2clear/` 顶层目录）。

### 调用

```
/grill2clear 那个啥…帮我整个表，就是之前那个站点的数据吧，弄好看点，能自己更新最好
/grill2clear --lang en make me a dashboard for our sales numbers, something clean
```

也可以先输入 `/grill2clear`，再补充需求。输出语言默认跟随输入语言，可随时说「用英文 / in English」切换。

**显式调用必走闸门**：只要通过 `/grill2clear` 或 `@skill#grill2clear` 调用，Agent 必须先完整读取 `SKILL.md` 正文并输出语义解码 + 带推荐答案的确认问题，得到明确肯定才动手——即使请求看起来明确、简单。只有在同一句话里明确写「跳过澄清 / 不用问直接做」才豁免。若某些宿主只注入技能的元数据（name/description/path）而未注入正文，description 中也已写入这条强制入口规则。

> 默认在 frontmatter 中设置了 `disable-model-invocation: true`：**只在显式调用时触发**，不打断日常对话。如果你希望 Agent 一遇到含糊需求就自动启用，删掉这一行即可。

## 示例

**用户原话**

> 「那个啥…帮我整个表，就是之前那个站点的数据吧，弄好看点，能自己更新最好，别太麻烦」

**Step 0 语义解码**

> 规范化重述：希望基于此前处理过的站点数据生成一份表格，外观整洁，并尽可能支持自动更新，同时希望方案简单。
> 一句话意图：把已有站点数据整理成一份可持续更新的表格。
> 置信度：约 35% — 缺口：「之前那个站点的数据」指哪份文件、「表」的用途与字段、「自己更新」的触发方式、「别太麻烦」的边界均未确定。

**Step 1 事实自查**：只读检索工作区，查到 `IE_Sites_Ireland_TPNT.kml` 与 `Smartnet_Finland_整理结果.xlsx`，标注出处，因此**不反问「有没有数据文件」**。

**Step 2 第一轮（3 个 frontier 问题，均带推荐）**

> ❓ Q1 · 数据源：
> 工作区有 `IE_Sites_Ireland_TPNT.kml` 与 `Smartnet_Finland_整理结果.xlsx`，「之前那个」指哪一份？
>
> （A）以 `IE_Sites_Ireland_TPNT.kml` 为数据源，参照 B 的表头输出
> （B）以 `Smartnet_Finland_整理结果.xlsx` 为数据源
> （C）其他文件（请注明）
>
> ➡️ **推荐**：A｜理由：与工作区已有任务一致。
>
> ---
>
> ❓ Q2 · 「弄好看点」的标准：
>
> （A）严格沿用原表头样式
> （B）沿用表头并加筛选、冻结首行、列宽自适应
> （C）重新设计配色版式
>
> ➡️ **推荐**：B｜理由：保持一致且提升可读性，不增加沟通成本。
>
> ---
>
> ❓ Q3 · 「自己更新」怎么实现：
>
> （A）一次性静态 Excel
> （B）提供一键刷新脚本
> （C）接入定时任务
>
> ➡️ **推荐**：B｜理由：满足自动更新且不引入定时任务维护成本，符合「别太麻烦」。

用户答「都按推荐」→ frontier 清空 → 输出需求规格 → 收到「确认，开始执行」后才写文件。更多示例（含「自己不确定怎么做」「假确认与前后矛盾处理」以及完整英文示例）见 `grill2clear/references/examples.md`。

## 最终产出：一份可验收的需求规格

收敛后按 `assets/requirement-spec-template.md` 输出，包含：

0. 原始需求与语义修复（原话照录、规范化重述、歧义词处理）
1. 一句话目标
2. 背景、动机与用户场景
3. 范围（In Scope / Out of Scope）
4. 功能与行为明细（输入、规则、异常与边界）
5. 交付物与形态
6. **验收标准（至少 2 条可验证条件）**
7. 约束与已查证事实（附出处）
8. 已定决策记录（候选方案 / 用户选择 / 是否与推荐一致）
9. 未决项与风险
10. 下一步与确认闸门

默认直接贴在对话中；用户明确要求时再落盘为文件。模板为中英双语，输出时只保留所选语言。

## 目录结构

```
grill2clear/
├── README.md                              # 中英双语说明
├── LICENSE                                # MIT
├── grill2clear/                           # Skill 本体（安装时复制此目录）
│   ├── SKILL.md                           # 主流程、语言自适应与硬门禁（含 English Contract）
│   ├── references/
│   │   ├── question-bank.md               # 中英双语提问维度、模糊词消歧、事实/决策判定、轻重模式
│   │   └── examples.md                    # 中英双语典型对话示例
│   └── assets/
│       └── requirement-spec-template.md   # 中英双语需求规格模板
└── dist/
    └── grill2clear.zip                    # 可直接解压安装的分发包
```

## 适用与不适用

**适用**：需求含糊、有语病、口语化，或混着「差不多 / 好看点 / 弄一下」这类词；用户只有一个模糊念头，不确定技术或产品方案怎么选；高成本任务开工前想先对齐；需要把确认后的需求沉淀成可交接的规格。

**不适用**：需求已自足、验收明确（如「把这个变量改名」）；纯信息查询、机械格式操作；用户明确要求跳过澄清、快速直接执行；定时任务、自动化、无人值守等非交互上下文（此时报告「需用户在线决策」作为阻塞，不自行猜测）。

## 自定义

| 想调整什么 | 改哪里 |
|---|---|
| 自动触发而非仅 `/grill2clear` | 删除 `SKILL.md` frontmatter 中的 `disable-model-invocation: true` |
| 追问轮次上限 | `SKILL.md`「定位与硬门禁」中的 6 / 10 轮 |
| 提问粒度与措辞 | `references/question-bank.md` |
| 需求规格字段 | `assets/requirement-spec-template.md` |
| 交互方式 | `SKILL.md` Step 2：优先 `AskUserQuestion`，无该工具时自动退化为 Markdown 编号 |

## 设计参考与许可证

方法论参考：[mattpocock/skills — `grilling`](https://github.com/mattpocock/skills)、[addyosmani/agent-skills — `interview-me`](https://github.com/addyosmani/agent-skills)、[obra/superpowers — `brainstorming`](https://github.com/obra/superpowers)，感谢社区沉淀。

[MIT](LICENSE) 开源 — 欢迎自由使用、修改与分享，也欢迎提 Issue 和 PR 一起打磨「少烧 token、少返工」的澄清流程。

## 作者与联系方式

- 作者：OscarYL（GitHub：[github.com/OscarYL](https://github.com/OscarYL)）
- QQ：721875680
- 邮箱：lyayjm123@163.com

---

<a id="english"></a>

# English

## Why this exists

Most agent failures are not "can't build it" — they are "built the wrong thing":

| Common situation | Cost without clarification |
|---|---|
| Vague words or broken phrasing ("make me one of them tables, nice looking") | The agent invents goals and scope; output misses the mark |
| The user is unsure how to proceed | The agent defaults to the heaviest/most expensive option, or keeps guessing |
| Key constraints unstated (compliance, audience, acceptance criteria) | Direction changes halfway; everything built so far is thrown away |
| Many rounds of back-and-forth to align | Context grows longer, burning tokens and patience |

"Just start" saves the first minute and often costs the next thirty; "interrogate forever" exhausts the user. `grill2clear` closes both ends with one structure: **look up facts yourself, ask decisions in dependency-ordered rounds, attach a recommendation to every question, and get sign-off before acting.**

## How it saves tokens and time

The savings come from 7 hard constraints, not slogans:

| Source of waste | What grill2clear does | Effect |
|---|---|---|
| Full rework after building the wrong thing | **Confirmation gate**: no code, no file edits, no side-effecting tools before explicit confirmation | Zero output in the wrong direction; the most expensive rework is prevented at the start |
| Asking the user for checkable facts | **Fact self-check**: read-only search of code, config, docs, memory with citations; only *decisions* go to the user | Saves 1–2 pointless round trips and doesn't make the user do the agent's job |
| Dumping 10 questions at once / endless interviewing | **Frontier rounds**: only ask settled-prerequisite decisions, ≤4 questions/round, 6-round default cap (10 for complex) | Bounded context; questioning cannot spiral |
| Open-ended Q&A that keeps missing the point | **Every question carries a recommendation + rationale**, worded so "yes" accepts it | Turns questions into approvals; one-word decisions |
| Interrogating even for trivial edits | **Light / heavy mode**: 1–2 rounds for low-risk one-offs; gate-by-gate for others' data, money, or compliance | Small tasks stay fast, big tasks stay safe |
| Requirements scattered across chat history | **Structured spec + settled decision log**, the sole basis for execution | No re-alignment during execution; easy handoff |
| "Whatever / up to you" taken as approval | **Fake-confirmation block**: not treated as authorization; anchor to the recommended option and ask explicitly | Avoids large rework caused by assumed agreement |

> These are mechanisms, not measured benchmarks. Savings scale with task complexity — the more a task could drift, the more this pays off.

## Workflow

```mermaid
flowchart TD
    A["/grill2clear + raw request"] --> B["Step 0 Semantic decode<br/>verbatim · normalized restatement · intent · confidence · vague terms"]
    B --> C["Step 1 Fact check & decision tree<br/>read-only with citations · impact ordering · compute frontier"]
    C --> D["Step 2 Frontier rounds + recommendations<br/>≤4 questions · 2–4 options · Recommended first"]
    D --> E{"Frontier empty?"}
    E -- "Open decisions remain" --> D
    E -- "Empty / cap reached" --> F["Step 3 Convergence<br/>all key dimensions explicit · no silent assumptions · ~≥95%"]
    F --> G["Step 4 Emit spec + confirmation gate"]
    G --> H{"Explicit confirmation?"}
    H -- "Modify item(s)" --> D
    H -- "No / not yet" --> I["Take no execution action"]
    H -- "Confirm and start" --> J["Agent works solely from the confirmed spec"]
```

### The five steps

1. **Semantic decode** — Quote the original verbatim; normalize grammar/typos/references **without inventing goals, scope, or acceptance criteria**; output a one-sentence intent, confidence (0–100%), and gap list; flag vague terms for disambiguation.
2. **Fact check & decision tree** — Read-only verify project facts with citations; split the request into a decision tree ordered by impact × irreversibility; compute the current frontier; pick light or heavy mode.
3. **Frontier rounds with recommendations** — Ask only the current frontier, 2–4 concrete options per question with a recommendation and rationale; when the user is unsure, present 2–3 viable approaches and recommend one. Prefer `AskUserQuestion`; fall back to Markdown with the title on its own line, one option per line `(A)` / `（A）`, and the recommendation on a separate line.
4. **Convergence** — Frontier empty; goal, audience/scenario, scope & exclusions, deliverable, ≥2 verifiable acceptance criteria, constraints, and decisions all explicit; no silent assumptions.
5. **Spec & confirmation gate** — Emit the complete spec and offer: confirm and start / modify item(s) / do not execute yet. **Only explicit confirmation releases execution.**

## How it compares

| Project | Focus | Output | Rounds | Vague / broken phrasing | Bilingual |
|---|---|---|---|---|---|
| `grill-me` / `grilling` | Stress-testing an existing plan | Shared understanding in chat | No hard cap | No dedicated handling | English-first |
| `interview-me` | Extracting real intent via confidence | Restated intent | One question at a time | No dedicated handling | English-first |
| `brainstorming` | Design exploration & options | Design doc + plan | Section-by-section approval | No dedicated handling | English-first |
| **grill2clear** | **End-to-end: from "can't explain it" to "ready to build"** | **Verifiable spec + decision log** | **Frontier rounds + 6/10 cap + fake-confirmation gate** | **Semantic decode + vague-term table** | **Chinese & English** |

`grill2clear` builds on the above methodology, adds explicit handling for vague/garbled Chinese and English phrasing, and turns "save tokens, avoid rework" into enforceable gates. One lean main file + two bilingual references + one bilingual template, no scripts or external dependencies.

## Installation

Built for WorkBuddy (any agent supporting the SKILL.md format can use it directly).

**User scope (recommended — available in every project)**

```bash
cp -r grill2clear ~/.workbuddy/skills/grill2clear
```

Windows PowerShell:

```powershell
Copy-Item -Recurse .\grill2clear "$env:USERPROFILE\.workbuddy\skills\grill2clear"
```

**Project scope (share with a repo)**

```bash
cp -r grill2clear <your-project>/.workbuddy/skills/grill2clear
```

**Or unzip the release package**: extract `dist/grill2clear.zip` into either `skills` directory (it already contains the `grill2clear/` top-level folder).

### Usage

```
/grill2clear make me a dashboard for our sales numbers, something clean, updates itself if possible
/grill2clear --lang en I want to add sharing to our mini program but no community stuff
```

You can also type `/grill2clear` first and add the request afterward. Output language follows the user's input automatically; say `in English` / `用中文` to switch mid-session.

**Explicit invocation always runs the gate**: via `/grill2clear` or `@skill#grill2clear`, the agent must first read the full `SKILL.md` and emit semantic decode plus a recommendation-backed confirmation round before acting — even when the request looks clear or small. The only exemption is an explicit "skip clarification / just do it" in the same invocation. Because some hosts inject only skill metadata (name/description/path) and not the body, the mandatory entry rule is also written into `description`.

> `disable-model-invocation: true` is set by default: **explicit invocation only**, so everyday conversations are never interrupted. Remove that line if you want the model to auto-invoke on underspecified requests.

## Example

**Raw request**

> "uhh... make me one of them tables, like the station stuff from before, make it look nice, and it should update itself if possible, don't make it complicated"

**Step 0 · Semantic decode**

> Normalized: Generate a tidy spreadsheet from previously processed station data, with automatic updates if possible, keeping it simple.
> Intent: Turn existing station data into a maintainable spreadsheet.
> Confidence: ~35% — gaps: which file, purpose and columns, what "update itself" means, and the boundary of "not complicated".

**Step 1 · Fact check**: read-only workspace scan finds `IE_Sites_Ireland_TPNT.kml` and `Smartnet_Finland_整理结果.xlsx`; cite them instead of asking "do you have a data file?".

**Step 2 · Round 1 (3 frontier questions, all with recommendations)**

> ❓ Q1 · Data source:
> Which one is "the station stuff from before"?
>
> (A) Use `IE_Sites_Ireland_TPNT.kml` as source, follow B's headers
> (B) Use `Smartnet_Finland_整理结果.xlsx` as the only source
> (C) Another file (please specify)
>
> ➡️ **Recommendation**: A | Why: matches the existing task in this workspace.
>
> ---
>
> ❓ Q2 · "Look nice":
>
> (A) Keep exact existing styling
> (B) Keep headers, add filters, freeze top row, auto-fit columns
> (C) Redesign colors and layout
>
> ➡️ **Recommendation**: B | Why: consistent and more readable at no extra cost.
>
> ---
>
> ❓ Q3 · "Update itself":
>
> (A) Static Excel
> (B) One-command refresh script
> (C) Scheduled job
>
> ➡️ **Recommendation**: B | Why: auto-update without scheduler maintenance, matching "not complicated".

"All recommended" → frontier empty → emit spec → write files only after "Confirm, go ahead". More examples (undecided requests, fake confirmation, contradictions, and full Chinese examples) live in `grill2clear/references/examples.md`.

## Output: a verifiable requirement spec

Generated from `assets/requirement-spec-template.md`, containing:

0. Original request & semantic repair (verbatim, normalized, vague-term resolutions)
1. One-sentence goal
2. Context, motivation & user scenario
3. Scope (In Scope / Out of Scope)
4. Functional & behavioral details (input, rules, errors, edge cases)
5. Deliverables & format
6. **Acceptance criteria (at least 2 verifiable conditions)**
7. Constraints & verified facts (with sources)
8. Settled decisions (options / user choice / matched recommendation)
9. Open items & risks
10. Next step & confirmation gate

Printed in chat by default; written to disk only if requested. The template is bilingual and emits only the selected language.

## Repository layout

```
grill2clear/
├── README.md                              # Bilingual README
├── LICENSE                                # MIT
├── grill2clear/                           # Skill folder (copy this to install)
│   ├── SKILL.md                           # Main workflow, language adaptation, hard gates + English Contract
│   ├── references/
│   │   ├── question-bank.md               # Bilingual dimensions, vague-term table, fact vs decision, modes
│   │   └── examples.md                    # Bilingual worked examples
│   └── assets/
│       └── requirement-spec-template.md   # Bilingual requirement spec template
└── dist/
    └── grill2clear.zip                    # Ready-to-unzip distribution package
```

## When to use / not use

**Use**: vague, colloquial, or garbled requests; vague terms like "sort of", "nice", "just handle it"; an idea with no clear implementation path; high-cost work worth aligning first; preserving a confirmed spec for handoff.

**Skip**: self-contained unambiguous tasks ("rename this variable"), pure information requests, mechanical formatting, explicit "skip clarification", and non-interactive contexts (CI, scheduled runs, autonomous loops) — report `Blocked: requires an online user for decisions` rather than guessing.

## Customization

| To change | Edit |
|---|---|
| Auto-invoke instead of `/grill2clear` only | Remove `disable-model-invocation: true` in `SKILL.md` frontmatter |
| Round cap | `SKILL.md` → Hard gates (6 / 10 rounds) |
| Question dimensions and wording | `references/question-bank.md` |
| Spec fields | `assets/requirement-spec-template.md` |
| Interaction mechanism | `SKILL.md` Step 2: `AskUserQuestion` first, numbered Markdown fallback |

## Credits & License

Methodology inspired by [mattpocock/skills — `grilling`](https://github.com/mattpocock/skills), [addyosmani/agent-skills — `interview-me`](https://github.com/addyosmani/agent-skills), and [obra/superpowers — `brainstorming`](https://github.com/obra/superpowers). Thanks to the community.

Released under [MIT](LICENSE). Issues and PRs welcome — especially ideas for burning fewer tokens and avoiding rework.

## Author & Contact

- Author: OscarYL (GitHub: [github.com/OscarYL](https://github.com/OscarYL))
- QQ: 721875680
- Email: lyayjm123@163.com
