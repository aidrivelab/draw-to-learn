# 🤝 多 Agent 协同动态任务看板与交接本 (ACTIVE_TASKS.md)

> **文档状态**：`现行 📌`
> **文档编号**：`docs/handoff/ACTIVE_TASKS.md`
> **所属系统**：Draw to Learn 多 Agent 协同中心
> **最后修订**：2026-12-16 | 修订 Agent: 豆包（MainAgent）

---

## 一、当前全局运行状态 (Live State)

```text
[ 当前全局状态 ]: 🟡 IN_PROGRESS (已交接，待开发工程师认领)
[ 当前活动 Agent ]: 开发工程师（待认领）
[ 当前锁定任务 ]: 上游 Issue/PR 调研结论落地（docs/handoff/2026-12-16-upstream-review-and-fix-plan.md 第一批）
[ 分支基线 ]: main
[ 最近构建状态 ]: ✅ Pass（Windows 移植版已实测，见 docs/dev/windows-port.md 第五节）
[ 单元测试状态 ]: ⚠️ check.mjs / e2e.mjs 仍是 Mac 专用（写死 /Applications 下的 Chrome 路径）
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
| **P0** | 上游经验吸收第一批（Claude 启动参数、Windows 删项目/开题排队、翻页叠字、锚点高亮、正文公式、文案、SVG 排版提示与健壮性、测试跨平台） | `serve.mjs`、`template.html`、`answer-spec.md`、`schema.md`、`check.mjs`、`e2e.mjs` | 详见 `docs/handoff/2026-12-16-upstream-review-and-fix-plan.md` 第 3 节；由开发工程师在独立 worktree 实施 |
| **P0** | 挑一个默认引擎并给图上 `data-say` 加约束 | `answer-spec.md`、`settings.json` | 四个引擎都已接上并实测：atomcode（glm/Qwen4）、agy（Gemini 4 Hydrogen）、doubao（DeepSeek V4.1 Flash）、claude。agy 的分步图最稳；Qwen4 最快但图毛躁；doubao 走豆包账号额度 |
| **P1** | 让 `check.mjs` / `e2e.mjs` 跨平台 | `check.mjs`、`e2e.mjs` | 现在写死 `/Applications/Google Chrome.app/...`，Windows 上跑不了；改成按平台找 Edge/Chrome |
| **P2** | 加一次真实回答的回归用例 | `check.mjs` | 用一个假 CLI（stream-json 桩）跑通 `/api/ask`，避免每次都要真模型额度 |
| **P3** | 跟随上游更新 | 全仓 | 上游修 bug 时按 `docs/dev/windows-port.md` 的改动清单重新对齐，别整份覆盖 |