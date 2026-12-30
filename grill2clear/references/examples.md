# 典型对话示例 / Worked Examples

> 中英双语；按用户语言取用对应部分。Bilingual: use the matching language section.
> 问题排版遵循 `SKILL.md` Step 2：标题独占一行、选项逐行、推荐另起一行。Follow the Step 2 layout.

---

# 中文示例

## 示例 A：用词模糊、语句不通

**用户原话**：「那个啥…帮我整个表，就是之前那个站点的数据吧，弄好看点，能自己更新最好，别太麻烦」

**Step 0 语义解码（先输出，不开工）**

> 原话保留：「那个啥…帮我整个表，就是之前那个站点的数据吧，弄好看点，能自己更新最好，别太麻烦」
>
> 规范化重述：希望基于此前处理过的站点数据生成一份表格，外观整洁，并尽可能支持自动更新，同时希望方案简单。
>
> 一句话意图：把已有站点数据整理成一份可持续更新的表格。
> 置信度：约 35% — 缺口：「之前那个站点的数据」指哪份文件、「表」的用途与字段、「自己更新」的触发方式、「别太麻烦」的边界均未确定。
>
> 歧义词待确认：之前那个 / 好看点 / 自己更新 / 别太麻烦。

**Step 1 事实自查**：只读检索工作区，发现 `IE_Sites_Ireland_TPNT.kml` 与 `Smartnet_Finland_整理结果.xlsx`，据此不必问「有没有数据文件」，直接标注出处并问决策。

**Step 2 第一轮（frontier：数据源、交付形态、更新方式；3 题，均带推荐）**

> ❓ Q1 · 数据源：
> 我查到工作区有 `IE_Sites_Ireland_TPNT.kml` 和 `Smartnet_Finland_整理结果.xlsx`。「之前那个站点的数据」指哪一份？
>
> （A）以 `IE_Sites_Ireland_TPNT.kml` 为数据源，参照 `Smartnet_Finland_整理结果.xlsx` 的表头输出
> （B）以 `Smartnet_Finland_整理结果.xlsx` 为数据源
> （C）其他文件（请注明）
>
> ➡️ **推荐**：A｜理由：与当前工作区已有任务一致。
>
> ---
>
> ❓ Q2 · 「弄好看点」的标准：
>
> （A）严格沿用芬兰表头与样式
> （B）沿用表头并加筛选、冻结首行、列宽自适应
> （C）重新设计配色与版式
>
> ➡️ **推荐**：B｜理由：保持一致性同时提升可读性，不引入额外沟通成本。
>
> ---
>
> ❓ Q3 · 「自己更新」怎么实现：
>
> （A）一次性生成静态 Excel，数据变了再手动重跑
> （B）提供脚本，读取 KML 一键刷新
> （C）接定时自动任务
>
> ➡️ **推荐**：B｜理由：满足「能自己更新」且不引入定时任务与运行环境维护成本，符合「别太麻烦」。

用户答「Q1/Q2/Q3 都按推荐」→ frontier 清空 → 输出需求规格并请求确认 → 收到「确认，开始执行」后才写文件。

## 示例 B：用户自己也不确定怎么做

**用户原话**：「想给小程序加个能让人分享的东西，但又不想弄社区，感觉会麻烦，你帮我看看咋弄」

**Step 0 语义解码**

> 规范化重述：希望小程序具备分享裂变能力，但不想引入社区/UGC 带来的复杂度，希望 Agent 给出可行方案。
>
> 一句话意图：在不做社区的前提下，为小程序增加分享传播入口。
> 置信度：约 45% — 缺口：「分享的东西」形态、分享目标（拉新/留存/转化）、合规边界与小程序主体类型未提供。

**Step 2 第一轮（先给 2–3 个方案与取舍，再让用户拍板）**

> ❓ Q1 · 分享形态：
> 在不做社区的前提下，有三条路线：
>
> （A）名片/结果卡片分享（用户生成一张带个人标识的卡片，好友点开落地到工具页）
> （B）拼团/邀请助力（需后端状态与风控）
> （C）内容海报分享（生成图片，扫码进入小程序）
>
> ➡️ **推荐**：A｜理由：纯工具即可闭环、无 UGC 合规风险、开发量最小，与「不想弄社区」一致；C 可作为第二阶段补充。

用户选 A 后，frontier 推进到「分享卡片包含哪些字段」「落地页是否需登录」「是否需要统计分享次数」等下游问题，分轮收敛，最后输出规格过闸门。

## 示例 C：假确认与矛盾处理

- 用户答「随便你定」→ 不视为授权，回复：「我按推荐项 B 作为默认，是否确认？回复『确认』即开工。」
- 用户上一轮选「仅本地 Excel」，下一轮说「顺手发到群里吧」→ 指出矛盾：「上一轮确认不对外发布，这一轮提到发群，涉及对外分发，请裁定是否改为包含分享环节。」

---

# English Examples

## Example A: Vague words and broken phrasing

**User's raw request**: "uhh... make me one of them tables, like the station stuff from before, make it look nice, and it should update itself if possible, don't make it complicated"

**Step 0 · Semantic decode (output first, do not act)**

> Verbatim: "uhh... make me one of them tables, like the station stuff from before, make it look nice, and it should update itself if possible, don't make it complicated"
>
> Normalized restatement: Generate a tidy spreadsheet from previously processed station data, with automatic updates if possible, keeping the solution simple.
>
> One-sentence intent: Turn existing station data into a maintainable spreadsheet.
> Confidence: ~35% — gaps: which file "the station stuff" refers to, the table's purpose and columns, what "update itself" means, and the boundary of "don't make it complicated".
>
> Vague terms to disambiguate: "station stuff from before" / "look nice" / "update itself" / "not complicated".

**Step 1 · Fact check**: Read-only workspace scan finds `IE_Sites_Ireland_TPNT.kml` and `Smartnet_Finland_整理结果.xlsx`. Cite these sources instead of asking "do you have a data file?".

**Step 2 · Round 1 (frontier: source, polish level, update mechanism; 3 questions, each with a recommendation)**

> ❓ Q1 · Data source:
> I found `IE_Sites_Ireland_TPNT.kml` and `Smartnet_Finland_整理结果.xlsx`. Which one is "the station stuff from before"?
>
> (A) Use the KML as the source and follow the Excel headers
> (B) Use the Excel file as the only source
> (C) Another file (please specify)
>
> ➡️ **Recommendation**: A | Why: matches the existing task in this workspace.
>
> ---
>
> ❓ Q2 · "Look nice":
>
> (A) Keep exact headers and styling
> (B) Keep headers, add filters, freeze top row, auto-fit columns
> (C) Redesign colors and layout
>
> ➡️ **Recommendation**: B | Why: stays consistent while improving readability at no extra cost.
>
> ---
>
> ❓ Q3 · "Update itself":
>
> (A) One-off static Excel, re-run manually
> (B) Provide a script that refreshes from the KML in one command
> (C) Schedule a periodic job
>
> ➡️ **Recommendation**: B | Why: satisfies auto-update without scheduler maintenance, matching "not complicated".

User replies "all recommended" → frontier empty → emit spec and ask for confirmation → only write files after "Confirm, go ahead".

## Example B: User does not know how to proceed

**User's raw request**: "I want something in the mini program people can share, but I don't want a community, sounds like too much work, what should I do?"

**Step 0 · Semantic decode**

> Normalized restatement: Add a sharing/growth mechanism to the mini program without the complexity of a community/UGC, and propose viable options.
>
> One-sentence intent: Add a sharing entry point to the mini program without building a community.
> Confidence: ~45% — gaps: form of the shared item, goal (acquisition / retention / conversion), compliance boundary, and account type.

**Step 2 · Round 1 (offer 2–3 approaches with trade-offs before asking)**

> ❓ Q1 · Sharing format:
> Without a community, three routes:
>
> (A) Shareable profile/result card (user generates a card with their identifier; friend lands on the tool page)
> (B) Group-buy / invite boost (needs backend state and abuse controls)
> (C) Poster image share (generate an image with a QR code)
>
> ➡️ **Recommendation**: A | Why: closes the loop with a pure tool, no UGC compliance risk, smallest build; C can follow in phase 2.

After the user picks A, the frontier advances to card fields, whether the landing page requires login, and whether share counts are tracked; converge in rounds, then emit the spec behind the confirmation gate.

## Example C: Fake confirmation and contradictions

- User says "whatever, you decide" → not authorization; reply: "I'll take recommended option B as default. Confirm? Reply 'Confirm' to start."
- User chose "local Excel only" last round, now says "and post it in the group chat" → flag the contradiction: "Last round confirmed no external distribution; now you mention posting to a group. Should external sharing be added to scope?"
