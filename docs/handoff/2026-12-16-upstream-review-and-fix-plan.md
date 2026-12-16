# 上游 Issue / PR 调研结论与开发交接

> **文档状态**：`现行 📌`
> **文档编号**：`docs/handoff/2026-12-16-upstream-review-and-fix-plan.md`
> **所属系统**：Draw to Learn
> **起草**：MainAgent（只做调研与交接，不改业务代码）
> **日期**：2026-12-16
> **交接对象**：开发工程师（开发 Agent）

---

## 0. 交接说明

- 本文件是上游 `Tasihi89/vibe-learning` 全部 4 个 Issue、19 个 PR（截至 2026-12-16）的调研结论，供开发工程师在本仓库 `D:\Develop\Vibe-Learning` 落地修改。
- 本轮范围：只改本仓库自己的功能；**不要改** `aidrivelab/draw-to-learn` 的 `feat/windows-ai-engines` 分支，也**不要**向上游提交新 PR 或改动 PR #24（除非用户另行确认）。
- 开工流程按本仓库治理规矩（`AGENTS.md` 与 `docs/handoff/ACTIVE_TASKS.md`）：
  1. 在项目根目录（Git Bash）执行 `bash scripts/new-agent-worktree.sh --task-name "upstream-fixes" --agent-name "<你的名字>"`，拿到独立 worktree 路径；
  2. 只在 worktree 里改文件，先读 `docs/decisions/` 下已有 ADR；
  3. 收工用 `bash scripts/finish-agent-worktree.sh --commit-message "..."` 整体提交，再用 `bash scripts/verify-committed.sh --verification-command "..."` 在干净提交里验收；
  4. 在 `docs/handoff/ACTIVE_TASKS.md` 追加交接记录。

---

## 1. 上游反馈的问题（Issue）

| 编号 | 状态 | 内容摘要 | 对我们的意义 |
|---|---|---|---|
| #20 | open | 浏览器正文部分无法正常显示数学公式，对理工科大学生不友好，建议改进 | 我们同样只在「公式图卡」里用 KaTeX，正文不渲染；可吸收 PR #11 的方案（仓库已有 KaTeX） |
| #21 | open | Opus 5.5 为默认时部分内容（如生物类）会被拦截，此时界面只显示「重新连接」，不会像 Opus 5 那样换模型/降级 | 我们可在识别这类错误后给出明确提示，并利用多引擎优势提供一键换引擎重试 |
| #9 | open | 建议支持 Windows，附一套已跑通的适配方案与五处硬伤：`.cmd` 启动抛 EINVAL、没有 `open`/`xdg-open`、只杀父进程留孤儿、`.app/.icns/.lnk`、`install.sh` 命令不可用；另有 `install.ps1`、`rundll32` 打开浏览器（URL 带 `&` 不丢）等细节 | 我们 PR #24 已经支持 Windows，但还缺 `install.ps1` 自动下载 Node、浏览器打开回退等细节，可按需补 |
| #23 | open | 用户分享自己基于本项目做的 Windows 版：低/中/高三档回答强度（Haiku/Sonnet/Opus）、系统课程模式（先问水平定大纲、逐课讲带练习、后台继续生成、和「随心问」切换）、接 DeepSeek 的网页版「灯宝」 | 产品创意参考：强度分档、课程化学习；暂不排期 |

---

## 2. 上游 PR 盘点（19 个：17 open，2 closed）

| 编号 | 状态 | 作者 | 主题 | 对我们的价值 |
|---|---|---|---|---|
| #1 | open | phoenixyun | Windows 支持（install.ps1 + setup-win.mjs）；template 两处健壮性：半截 SVG 先不画、未转义 `&` 用 HTML 解析；可选 OpenAI 兼容接口 | template 健壮性值得抄 |
| #2 | open | xenomoprph | `answer-spec.md` 补 SVG 文字排版硬规矩（按列排、小标题独占一行、给图形让路、落笔前检查） | 直接吸收，成本极低 |
| #3 | open | xenomoprph | 修复 SVG 内被追问文字看不出高亮（`tspan.cm` 只有下划线，改为垫不透明 `rect.cm-bg`） | 我们同样有此问题，建议吸收 |
| #4 | open | xenomoprph | 文案「问 Claude」改成「问 AI」 | 我们多引擎了文案还写死 Claude，建议改 |
| #5 | open | xenomoprph | 回答多版本重做：版本条、切回、上一版 SVG 反馈、追问按题归组、锚点四级匹配（可选字段 `revOf`） | 大功能，后续差异化可做 |
| #6 | open | xenomoprph | 话题标签：每问自动起 6~14 字章节名，地图/目录/侧栏可读，可自定 | 大功能，后续可做 |
| #7 | open | xenomoprph | Windows 平台层 `platform.mjs`、`install.ps1`、图标内容指纹防缓存、MCP 桥接；杀毒拦截时退回最小化窗口 | 细节可参考 |
| #10 | open | 3125022941 | Windows 适配 + 三处修复：① 开题排到首答之后（20 秒空闲自动开，`VIBE_LEARNING_PREPARE_IDLE_MS`）；② `stop` 杀整棵进程树；③ Windows 删项目 EBUSY：先把 `topic.json` 改名 `.deleted.json` 立即从首页消失，后台每 500ms 重试挪进 `_deleted/` 最多 60 秒，完成后改名回 `topic.json` | 我们代码同样存在 ① 和 ③，建议吸收 |
| #11 | open | Pu-Yuchen-2025 | 用仓库自带 KaTeX 渲染正文/问题/引用的行内和独立公式，宽公式横向滚动，选中公式追问保存 LaTeX，含 check.mjs 回归 | 解决 Issue #20，建议吸收 |
| #12 | open | Pu-Yuchen-2025 | 可选 Codex CLI 答题后端（`VIBE_LEARNING_PROVIDER=codex` 或 settings.json），只读 sandbox，关闭命令执行与用户配置继承 | 可作第五个引擎接入我们的适配层 |
| #13 | open | ogugugugugua | 修复边讲边画翻页时同位置 `data-say` 文字重叠：`setStep()` 用 `getBoundingClientRect()` 检测包围盒，重叠的前页隐藏 `.st-off`，不重叠保持 `.st-said`，兼容 `data-say="2-3"`；answer-spec 加提示；check.mjs 加回归样例「边讲边画同位」 | 我们代码同样存在，建议吸收 |
| #14 | open | Vanpine | Claude Code 2.1.156 起不认 `claude -p --safe-mode`（Unknown option），改为 `--setting-sources ''`；顺手从 `SESSION_ENV` 移除 `CLAUDE_EFFORT` | **必修**：我们 `serve.mjs` 仍在用 `--safe-mode` 且 `SESSION_ENV` 含 `CLAUDE_EFFORT` |
| #15 | open | A-DG-L | Codex 版 Windows 支持、分步图收紧长画布高度、三平台单元测试与浏览器 CI | 分步图留白与 CI 思路可参考 |
| #16 | open | natricknye | Codex 版可选 `codex exec --json` 纯问答模式 | 备选引擎模式参考 |
| #17 | closed | y992730588 | 生成/保存期间离页确认；开题中断显示「准备未完成」而不是一直「正在准备」 | 可对照补：避免离开丢问答、开题中断状态显示 |
| #18 | closed | Linexox | Windows/Linux 平台与脚本改动 | 已关闭，仅留档 |
| #19 | open | Xingkai98 | 三平台（macOS/Windows/Linux）安装与运行：`platform.mjs` 平台层、`install.ps1` 自动下载 Node、`setup.mjs` 三分支、`check.mjs`/`e2e.mjs` 跨平台找 Chrome、GitHub Actions 三平台用假 claude 跑安装/开题/提问 | 我们 `check.mjs`/`e2e.mjs` 写死 Mac Chrome 路径，跨平台化与 CI 建议吸收 |
| #22 | open | LILEOO | agy 后端 + 页面内模型/思考强度浮层 + 中英切换；agy 用 `--sandbox` 且对 `topic.json/data/sources` 加 `write_file` deny、只放开 `files/`；默认装了 claude 就优先 claude、仅装 agy 自动选；回答落盘增加 `agent: { backend, model, effort, resolvedModel }`；`node --test` 11 项、check.mjs 四视口 | 安全沙箱、引擎元数据、默认策略值得借鉴；浮层/设置页功能与我们重叠，注意别冲突 |
| #24 | open | aidrivelab（我们） | Windows 移植 + 可切换引擎（AtomCode 默认 / agy / 豆包 / Claude）+ 设置页 | 已在评审中；本轮不动它 |

---

## 3. 开发任务清单

### 第一批：必修 + 低风险体验修复（本轮要完成）

#### 3.1 Claude Code 启动参数兼容（来源 PR #14，必改）

- **现状**：
  - `serve.mjs` 的 `SESSION_ENV`（约第 574 行）包含 `'CLAUDE_EFFORT'`。
  - `serve.mjs` 的 `startClaude()`（约第 1072~1096 行）调用 `claude -p --safe-mode ...`；Claude Code 2.1.156 已移除 `--safe-mode`，会报 Unknown option，开题和回答直接失败。
- **改成什么**：
  - 把参数中的 `'--safe-mode'` 改为 `'--setting-sources', ''`（两个独立参数元素），保留现有 `--tools`、`--allowedTools`、`--strict-mcp-config`、`--permission-mode dontAsk` 等隔离参数；其余引擎（atomcode / agy / doubao）不受影响。
  - 从 `SESSION_ENV` 数组里删掉 `'CLAUDE_EFFORT'`，其余环境变量清理项不变（避免误删子进程该继承的 effort 变量）。
  - 同步更新 `docs/decisions/01-adr-windows-port.md` 中涉及 `--safe-mode` 的说明及 `docs/design.md` 相关段落。
- **怎么验收**：
  - `node --check serve.mjs` 通过；
  - 用假 `claude` 脚本或抓参数的方式确认实际参数含 `--setting-sources` 和空字符串、不再出现 `--safe-mode`；
  - 环境里 `CLAUDE_EFFORT` 不会被清掉。

#### 3.2 Windows 删项目 EBUSY 修复（来源 PR #10）

- **现状**：`serve.mjs` 的 `deleteTopic()`（约第 305~322 行）直接 `fs.renameSync(dir, to)` 把整个项目目录挪走；Windows 上目录/文件被刚停掉的 AI 进程占用会抛 `EBUSY`，接口返回 500。
- **改成什么**：
  - 删除请求先把 `<项目>/topic.json` 改名为 `<项目>/.deleted.json`（首页靠 `topic.json` 判断项目在不在，立即不再列出），立刻返回 `{ok:true}`；
  - 后台把整个目录挪到 `ROOT/_deleted/<时间戳>-<slug>`；遇到占用（EBUSY/EPERM）每 500ms 重试、最多 60 秒；
  - 挪好后把 `.deleted.json` 改名回 `topic.json`，保留原来「挪回数据目录即可恢复」的撤销办法；
  - 删除时先停掉该项目的 run，与现有逻辑保持一致；失败时记录日志。
- **怎么验收**：
  - `node --check serve.mjs` 通过；
  - 模拟占用项目文件时：删除接口立即 200，首页立刻不列该项目；释放占用后参数目录最终进入 `_deleted/` 且内部 `topic.json` 名字恢复；
  - 无占用时也正常完成。

#### 3.3 开题与首答排队（来源 PR #10）

- **现状**：`serve.mjs` 的 `newTopic()`（约第 297~301 行）建好项目后立即 `prepareTopic(dir, q)`；页面同时 POST `/api/ask` 起回答，两条引擎进程并发抢资源，Windows 本地 CLI 下首答明显变慢。
- **改成什么**：
  - 加一个待开题队列：建项目后先挂起（不立刻调 AI）；
  - 页面开始提问时压住开题；当前回答结束（成功/失败/取消）后再放行开题；
  - 若 20 秒内没人提问，自己开题（可用 `VIBE_LEARNING_PREPARE_IDLE_MS` 覆盖）；
  - 删除项目时一并取消待开题任务。
- **怎么验收**：
  - 构造时序验证：开新项目 → 立刻提问时，开题进程不会与首答同时运行；首答结束后开题才启动；
  - 建项目后不提问，等 20 秒后自动开题；
  - 删除未开题项目不报错、不残留定时器。

#### 3.4 翻页 `data-say` 重叠修复（来源 PR #13）

- **现状**：
  - `template.html` 的 `setStep()`（约第 1970~1987 行）只按页码给 `[data-say]` 切换 `.st-off` / `.st-said`，多页 `data-say` 画在同一坐标时会叠字。
  - `answer-spec.md` 第 73~76 行「话写在图里，挨着那个变化」只说明翻页变淡，没要求各页各占位置。
- **改成什么**：
  - `setStep()` 中检测当前页可见 `data-say` 与上一页/其他页 `data-say` 的包围盒（`getBoundingClientRect()`）；宽、高交集均 > 3px 的前页说明加 `.st-off` 隐藏；不重叠的保持 `.st-said` 半透明；兼容 `data-say="2-3"` 范围写法。
  - `answer-spec.md` 补一句：每页 `data-say` 各占自己的位置，不要叠在同一坐标。
  - `check.mjs` 加回归样例（同位置叠放的「边讲边画同位」），验证所有 `#main .st.says` 翻页时不存在不同 `data-say` 互相重叠；新增检查需确认改前会失败、改后通过。
- **怎么验收**：`node check.mjs <项目目录>` 四种视口通过（需先完成 3.10 跨平台）。

#### 3.5 SVG 内锚点高亮（来源 PR #3）

- **现状**：`template.html` 第 197 行 `tspan.cm { text-decoration: underline; cursor: pointer; }`，图内被追问文字看不出高亮。
- **改成什么**：
  - 在 `wrapRange` 之后，对每个 `tspan.cm` 用 `getBBox()` 量尺寸，在其所属 `<text>` 前插入圆角 `rect.cm-bg` 垫底（垫在字下面，不盖字）；
  - 底色用不透明 `color-mix(in srgb, var(--accent) 15%, var(--sheet))`（激活时 34%），不要用半透明（会与图原有底色混脏）；
  - 点击图上的词仍能激活侧栏卡片，不破坏其他高亮/备注交互。
- **怎么验收**：用含图内锚点的真实/样例项目确认 `tspan.cm` 对应生成 `rect.cm-bg`，高亮可见且文字清晰；`node check.mjs` 通过。

#### 3.6 正文与问题中的数学公式渲染（来源 PR #11，解决 Issue #20）

- **现状**：`template.html` 只有 `formula` 图卡在约第 798 行调用 `katex.renderToString`；正文、问题、引用里的 LaTeX 没有渲染。
- **改成什么**：
  - 复用 `vendor/katex/`（已有，不从 CDN 取），在正文、问题、引用渲染行内公式与独立公式（支持 `$...$`、`$$...$$`、`\(...\)`、`\[...\]` 等，具体边界参考 PR #11 改动）；
  - 较宽的独立公式在回答区内横向滚动；
  - 保留代码块和常见货币文本不被误当公式；
  - 选中公式创建备注时保存 LaTeX 原文/标记，兼容已有数据；
  - `answer-spec.md` 补公式写法一句；`schema.md` 更新引用数据格式（如有新增）；
  - `check.mjs` 加公式回归样例（行内、独立、非法公式回退）。
- **怎么验收**：`node check.mjs` 通过（含新公式用例）；页面肉眼检查公式正常显示、不撑破布局。

#### 3.7 文案「问 Claude」→「问 AI」（来源 PR #4）

- **现状**：`template.html` 第 1832 行按钮文案为「问 Claude」（另有 194、1163、1847、2262 行注释也写了「问 Claude」）。
- **改成什么**：按钮文案改「问 AI」；相关注释一并改成「问 AI」；不改任何逻辑。
- **怎么验收**：页面选中文字后按钮显示「问 AI」；`node check.mjs` 里如有断言文案需同步。

#### 3.8 SVG 文字排版提示词规则（来源 PR #2）

- **现状**：`answer-spec.md` 第 51、90 行只有「字不压字、不压线、不出边界、框要比里面的字宽」这类结果要求，没有可执行做法。
- **改成什么**：在「图的画法」一节补四条可执行规矩（参考 PR #2）：
  1. 文字按列排：同一列的文字同一个 x 起头（左对齐），一句一行；相邻两行 y 至少差 26（字号 16 时）；标签超过四个统一挪到图形一侧排成一列，用细线连回图形上的点；
  2. 小标题单独占一行，与下面第一行至少隔 30；
  3. 文字块给图形让路：文字和图形之间留 12 以上空隙；多行文字整块同 x 起头，右边界不超出 `viewBox` 宽度减 12；
  4. 落笔前先排一遍：把图上所有文字从上到下列清单、标出每行 y，相邻两行差不到 26 先挪开再画。
- **怎么验收**：只改提示词，无代码兼容问题；检查 `answer-spec.md` 表述通顺且和现有内容不冲突。

#### 3.9 流式 SVG 与未转义 `&` 的健壮性（来源 PR #1）

- **现状**：`template.html` 的 `RENDER.draw`（约第 790 行）直接对当前 `v.svg` 做 DOMPurify 清洗渲染；流式生成中的半截 SVG 可能被当成 XML 错误画出来；模型漏转义 `&` 时严格解析可能整张图丢失。
- **改成什么**：
  - 流式期间在还没收到完整的 `</svg>` 前不渲染该图（显示等待/占位或等最终内容），完整后再画；
  - 解析时先用宽容的 HTML 容器解析（例如 `<template>` / `innerHTML`）再接 DOMPurify（继续保留清洗，禁止放宽安全策略：脚本、外部资源、style、image、foreignObject 等仍要清理）；
  - 补充相应测试/检查项（至少手工验证半截 SVG 不画、带 `&` 的标签能画出来）。
- **怎么验收**：构造流式半截 SVG 与未转义 `&` 的样例确认行为；`node check.mjs` 通过。

#### 3.10 `check.mjs` / `e2e.mjs` 跨平台（来源 PR #19）

- **现状**：`check.mjs` 第 27 行起只找 4 个固定路径（mac/linux），`e2e.mjs` 第 7 行写死 `/Applications/Google Chrome.app/...`，Windows 上跑不了。
- **改成什么**：
  - 补 Windows 常见路径（`C:\Program Files\Google\Chrome\Application\chrome.exe`、`C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe` 等）和 Linux/mac 原路径；仍支持环境变量 `CHROME` 覆盖；
  - 两个脚本共用同样查找逻辑（或各自实现但行为一致）；找不到时提示明确；
  - `e2e.mjs` 同样不再写死 Mac 路径；
  - 同步 `AGENTS.md` / `docs/dev/windows-port.md` 的测试说明（Windows 可用 Edge）。
- **怎么验收**：Windows 下 `node check.mjs <临时项目目录>` 能启动 Edge/Chrome 并跑完；`node --check check.mjs`、`node --check e2e.mjs` 通过。

---

### 第二批：安全与一致性（建议做，时间不够可说明后留待下一轮）

#### 3.11 收紧 agy 权限（来源 PR #22）

- **现状**：`serve.mjs` 约第 891~892 行 `agy --output-format stream-json --dangerously-skip-permissions ...` 全放开权限。
- **改成什么**：参考 PR #22 用 `agy --sandbox` + 权限拒绝规则：禁命令执行、禁 MCP，只放开 `files/` 写，针对 `topic.json`、`data`、`sources` 目录加 `write_file` deny。先实测本机 agy 版本是否支持这些参数；如果不支持，保留旧参数并加显式设置开关/错误说明，不能悄悄改坏可用性。同步更新 `docs/design.md`、`README.md` 中权限描述。
- **验收**：agy 能正常回答，同时不能写项目数据目录；文档描述一致。

#### 3.12 回答记录写入引擎/模型元数据（来源 PR #22）

- 在保存问答 JSON 时增加可选顶层字段 `agent: { backend, model, effort?, resolvedModel? }`，旧数据无此字段应按原样兼容；`schema.md` 更新说明。
- 验收：新问答能记录实际引擎和模型；旧项目仍能正常打开。

#### 3.13 默认引擎策略调整（来源 PR #22；同时关系 PR #24，但本轮只改本仓库）

- **现状**：`serve.mjs` 的 `engineName()` 没写 engine 时写死 `atomcode`。
- **改成什么**：默认改成「装了 Claude Code 就优先 `claude`，否则自动选本机已装且可用的引擎」；`settings.json` 里显式写了 `engine` 的仍以用户设置为准；设置页选择逻辑保持。改完在 `README.md` / `schema.md` / `docs/design.md` 同步说明并写一条 ADR 如果算架构决策。
- 验收：无配置时按检测结果选默认；显式配置不被覆盖；设置页仍可切。

#### 3.14 安装脚本与 CI（来源 PR #19/#15，可按时间）

- 可选：新增 `install.ps1`（自动下载 Node、快捷方式）；新增 GitHub Actions 三平台工作流，用假 `claude` CLI 走通安装/开题/提问。若工作量大，本轮至少完成 3.10，其余写进后续待办。

---

### 第三批：大功能创意（暂不排期，仅留档）

- PR #5：回答多版本重做（版本条、切回、上一版 SVG 反馈、追问按题归组、锚点四级匹配）；
- PR #6：话题标签（答后自动起 6~14 字章节名，地图/目录可读，自定不被覆盖）；
- Issue #23：系统课程模式 + 回答强度三档；
- PR #12/#16：Codex 后端 / `codex exec` 模式作为第五个引擎；
- PR #22：中英文切换、模型/思考强度浮层（注意和我们设置页功能重叠，若做要统一入口）；
- Issue #21：模型内容拦截/服务错误时显示明确原因，并提供一键换引擎重试（`serve.mjs` 错误码与 `template.html` 错误展示配合）。

---

## 4. 约束与注意事项

- 参考上游 PR 代码时注意保留来源说明（MIT），不要整文件覆盖我们的多引擎适配层与 Windows 改动。
- 平台差异收敛原则：`serve.mjs` 的 `launchBrowser()`、`killTree()`、`claudeCli()`，`setup.mjs` 的 `setupWindows()`；测试脚本的路径查找可单独处理，但别把 `process.platform` 散进业务逻辑。
- 改数据结构同步 `schema.md`；改设计/决策同步 `docs/design.md`、`docs/decisions/`（新决策用下一个编号 `03-adr-*.md`，不覆盖已有 ADR）。
- 不碰学习者真实数据目录 `~/.vibe-learning/`；所有实测用临时 `VIBE_LEARNING_HOME` 和临时端口（如 4188/4189），测完清理。
- Windows 上跑服务用 `node serve.mjs run`；`curl` 用 `curl.exe --noproxy '*'`（AGENTS.md 已约定）。
- 保存前自测 `node --check`；改动 `answer-spec.md`、`template.html` 时注意已有测试与 4 种视口不回归。
- 不要修改或推送 `aidrivelab/draw-to-learn` 的 `feat/windows-ai-engines` 分支，也不要动 PR #24。

## 5. 验收清单（建议命令）

```powershell
node --check serve.mjs
node --check check.mjs
node --check e2e.mjs
# 改完 check.mjs 跨平台后，用临时/样例项目目录验证（4 种视口）：
node check.mjs <项目目录>
```

- 手工/脚本模拟：删除被占用项目（立即 200 + 首页不列出 + 后台移动成功）；开新项目立刻提问时开题不抢跑；Claude 启动参数含 `--setting-sources ''` 且无 `--safe-mode`；`CLAUDE_EFFORT` 保留。
- 交付时在 `docs/handoff/ACTIVE_TASKS.md` 写明：改了什么、验证了什么、还差什么。