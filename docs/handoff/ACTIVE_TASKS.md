# 🤝 多 Agent 协同动态任务看板与交接本 (ACTIVE_TASKS.md)

> **文档状态**：`现行 📌`
> **文档编号**：`docs/handoff/ACTIVE_TASKS.md`
> **所属系统**：Draw to Learn 多 Agent 协同中心
> **最后修订**：2026-12-16 | 修订 Agent: 豆包（MainAgent）

---

## 一、当前全局运行状态 (Live State)

```text
[ 当前全局状态 ]: 🟢 IDLE（第一批 3.1–3.10 已完工并验收）
[ 当前活动 Agent ]: 无（开发工程师 worktree: upstream-fixes-devengineer-20261216-170732）
[ 当前锁定任务 ]: 上游 Issue/PR 调研结论落地（第一批 3.1–3.10 已完成；第二、三批未开工）
[ 分支基线 ]: main
[ 最近构建状态 ]: ✅ Pass（check.mjs 四视口 + 临时服务 E2E 实测通过）
[ 单元测试状态 ]: ✅ check.mjs / e2e.mjs 已跨平台（render.mjs 导出 findBrowser()，Chrome/Edge 常见路径 + CHROME 环境变量覆盖）
```

---

## 二、新 Agent 入场操作指南 (开工协议)

1. **物理隔离**：不在主目录施工。先 `bash scripts/new-agent-worktree.sh --task-name "..." --agent-name "..."`（用 Git Bash），之后只在脚本输出的目录里改文件。
2. **认领任务**：把上面 `[ 当前全局状态 ]` 改成 `🟡 IN_PROGRESS`，填 `[ 当前活动 Agent ]`、`[ 当前锁定任务 ]`。
3. **先读避坑**：`docs/decisions/` 全部 ADR；平台相关改动只在 `launchBrowser()` / `killTree()` / `claudeCli()` / `setupWindows()` 这几处动。
4. **收工（DoD）**：`bash scripts/finish-agent-worktree.sh --commit-message "..."` 整体提交 → `bash scripts/verify-committed.sh --verification-command "node check.mjs"` → 在本文件追加交接记录 → 状态改回 `🟢 IDLE` 并提交。

---

## 三、最近交接历史 (Recent Handoffs)

### 📌 2026-12-16 — MainAgent（上游 Issue/PR 调研 → 开发任务交接）
- **交付目标**：整理上游 `Tasihi89/vibe-learning` 全部 4 个 Issue、19 个 PR 的反馈与可借鉴修改，写入 `docs/handoff/2026-12-16-upstream-review-and-fix-plan.md`，交给开发工程师按第一批清单修复本仓库。
- **涉及核心文件**：`serve.mjs`、`template.html`、`answer-spec.md`、`schema.md`、`check.mjs`、`e2e.mjs`、`docs/handoff/2026-12-16-upstream-review-and-fix-plan.md`、`docs/design.md`、`docs/decisions/01-adr-windows-port.md`。
- **验证证据**：调研来源为 `gh` 实拉上游 Issue/PR 数据；项目治理结构已用 project-init 核对（目录、`scripts/`、`ACTIVE_TASKS.md`、`CLAUDE.md` 均就绪，重复的通用占位 ADR 已移除）；本轮只写文档不改业务代码。
- **遗留待办**：开发工程师在独立 worktree 实施交接文档第一批（Claude 启动参数、Windows 删项目/开题排队、翻页叠字、锚点高亮、正文公式、文案、SVG 排版提示、SVG 健壮性、测试跨平台），完工后更新本看板并回报验证结果；第二批（agy 沙箱权限、引擎元数据、默认引擎策略、安装/CI）与第三批大功能视情况排期。

---

### 📌 2026-12-16 — 开发工程师（上游反馈第一批修复 3.1–3.10）
- **交付目标**：在独立 worktree 完成交接文档第 3 节第一批 3.1–3.10；第二批、第三批未开工。
- **改了什么**：
  - 3.1 Claude 参数：`--safe-mode` 改为 `--setting-sources ''`（两个独立参数）；`SESSION_ENV` 移除 `CLAUDE_EFFORT`（思考力度随会话继承）。
  - 3.2 删项目：先把 `topic.json` 改名 `.deleted.json` 摘出（首页立刻不列），后台每 500ms 重试挪进 `_deleted/<时间戳>-<slug>`（EBUSY/EPERM/EACCES，最多 60 秒），挪好后改名回 `topic.json`；一直挪不出去则改回名字，不留死项目；失败有日志。
  - 3.3 开题排队：新项目先挂起；首答开始压住开题，首答结束（成功/失败/取消）放行；空闲默认 20 秒自动开题（`VIBE_LEARNING_PREPARE_IDLE_MS` 覆盖）；删未开题项目取消定时器。
  - 3.4 翻页叠字：`setStep()` 按包围盒隐藏与当前页重叠的前页说明，不重叠保持 `.st-said`；兼容 `data-say="2-3"`；`answer-spec.md` 补「每页各占自己位置」。
  - 3.5 锚点高亮：`tspan.cm` 按 `getBBox()` 在字下插 `rect.cm-bg`（不透明 15%/激活 34%，不用半透明）；点击仍走原备注卡片。
  - 3.6 正文公式：复用 `vendor/katex`，正文/问题/引用渲染行内与独立公式；宽独立公式横向滚动；代码块与货币不误判；坏公式回退原文；`schema.md`、`answer-spec.md` 同步；check.mjs 加行内/独立/坏公式/货币用例。
  - 3.7 文案：按钮与注释、README/SKILL/setup/design 里的「问 Claude」改「问 AI」，逻辑不变。
  - 3.8 SVG 文字排版：`answer-spec.md` 补四条规矩（按列排行距≥26、小标题独占一行隔≥30、文字给图形让路留≥12 且右边界不超 viewBox-12、落笔前先列清单查行距）。
  - 3.9 流式 SVG：未收到完整 `</svg>` 不渲染半截；宽容 HTML 容器解析后交 DOMPurify，清洗策略不放宽（脚本/外部资源/style/image/foreignObject/事件属性仍去掉）；未转义 `&` 能画出。
  - 3.10 跨平台：`render.mjs` 导出 `findBrowser()`（CHROME/BROWSER 优先，按平台找 Chrome/Edge 常见路径，找不到明确提示）；`check.mjs`、`e2e.mjs` 共用；AGENTS.md、windows-port.md 测试说明同步。
- **验证了什么**：
  - `node --check`：serve.mjs、render.mjs、check.mjs、e2e.mjs、setup.mjs 全过；template.html 内联脚本 `new Function` 语法校验通过。
  - check.mjs 四视口（1500×900 / 1143×1000 / 2048×1100 / 390×844）全过；新检查在旧模板上全部复现失败（行内公式、坏公式回退、锚点色块、同位叠字），新代码通过。
  - 临时数据目录 + 4188 端口假 CLI E2E：实际 argv 含 `--setting-sources` 和空字符串、不含 `--safe-mode`；`CLAUDE_EFFORT` 被继承；占用时删除立即 200、首页不列、释放后进 `_deleted/` 且 `topic.json` 命名恢复；无占用删除正常；空闲后自动开题、首答不重复开题。测完服务已停，临时目录待清理。
- **遗留与风险**：
  - 3.9 半截 SVG 门控只做了代码审查与正则确认，未在浏览器单独跑半截样例；未转义 `&` 与清洗策略由 check.mjs 用例覆盖。
  - 选中公式存的是渲染可见文字，不是原始 TeX；原文保留在 KaTeX 输出的 `<annotation encoding="application/x-tex">`。
  - 假 CLI 返回的不是开题规格 JSON，服务日志有「开题没拿到 JSON」，属桩限制，不是代码问题。
  - 第二、三批（agy 沙箱权限、引擎元数据、默认引擎策略、安装/CI 与大功能）未开工。

---

### 📌 2026-12-16 — 设置页（右上角选本机 AI 命令行）
- **交付目标**：首页和学习页右上角加入设置入口；`/settings/` 自动检测本机的豆包 CLI、AtomCode、Antigravity CLI、Claude Code 是否已安装/登录、版本、路径和可选模型；点卡片切引擎、选模型，自动写回 `settings.json` 且保留其他字段。
- **涉及核心文件**：`settings.html`、`serve.mjs`（`/settings/`、`/api/engines`、`/api/settings`）、`home.html`、`template.html`、`schema.md`、`docs/design.md`、`AGENTS.md`。
- **验证证据**：独立临时数据目录 + 4188 端口跑 Edge 调试协议端到端检查：390 手机宽与 1440 桌面宽无横向溢出；切 AtomCode / agy / 豆包均保存成功，模型选项与默认值正确，其他设置字段未丢；非法引擎返回 400；无头截图确认桌面/手机/首页/学习页显示正常。
- **遗留待办**：第二步评估「类似 dsh 的 API 模型配置」；候选 CLI 补充见回复。

---

### 📌 2026-12-15 — 豆包（MainAgent）(Windows 移植 + 项目初始化)
- **交付目标**：把只支持 Mac 的 Draw to Learn 移植到 Windows，并把它接入本机所有 Agent 的用户级 skill；随后克隆到 `D:\Develop\Vibe-Learning` 作为唯一真源，按 project-init 建立治理层。
- **涉及核心文件**：`serve.mjs`、`setup.mjs`、`SKILL.md`、`README.md`、`win/*`、`AGENTS.md`、`docs/decisions/01-adr-windows-port.md`、`docs/dev/windows-port.md`、`scripts/*`。
- **验证证据**：服务/页面/API/开题/流式/删除/启动器全部实测通过；真实模型回答待网关或 ARK key。
- **遗留待办**：见下方 Backlog。

---

## 四、待办任务池 (Backlog)

| 优先级 | 任务主题 | 涉及模块 | 说明 / 触发条件 |
| :--- | :--- | :--- | :--- |
| **P0** | ~~上游经验吸收第一批（Claude 启动参数、Windows 删项目/开题排队、翻页叠字、锚点高亮、正文公式、文案、SVG 排版提示与健壮性、测试跨平台）~~ **已完成（2026-12-16）** | `serve.mjs`、`template.html`、`answer-spec.md`、`schema.md`、`check.mjs`、`e2e.mjs` | 详见上一条交接记录；第二批、第三批未开工 |
| **P0** | 挑一个默认引擎并给图上 `data-say` 加约束 | `answer-spec.md`、`settings.json` | 四个引擎都已接上并实测：atomcode（glm/Qwen4）、agy（Gemini 4 Hydrogen）、doubao（DeepSeek V4.1 Flash）、claude。agy 的分步图最稳；Qwen4 最快但图毛躁；doubao 走豆包账号额度 |
| **P1** | ~~让 `check.mjs` / `e2e.mjs` 跨平台~~ **已完成（2026-12-16）** | `check.mjs`、`e2e.mjs` | 共用 `render.mjs` 的 `findBrowser()`，按平台找 Edge/Chrome，`CHROME` 可覆盖 |
| **P2** | 加一次真实回答的回归用例 | `check.mjs` | 用一个假 CLI（stream-json 桩）跑通 `/api/ask`，避免每次都要真模型额度 |
| **P3** | 跟随上游更新 | 全仓 | 上游修 bug 时按 `docs/dev/windows-port.md` 的改动清单重新对齐，别整份覆盖 |