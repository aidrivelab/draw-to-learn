# ADR-03: 上游反馈第一批修复的落地决定

> **文档状态**：`现行 📌`
> **文档编号**：`docs/decisions/03-adr-upstream-first-batch.md`
> **所属系统**：Draw to Learn
> **决策日期**：2026-12-16 | 决策 Agent: 开发工程师

---

## 1. 背景与问题

上游仓库反馈了一批问题（见 `docs/handoff/2026-12-16-upstream-review-and-fix-plan.md` 第 3 节第一批 3.1–3.10）。这批改动落在本仓库多引擎层（`serve.mjs`）、学习页（`template.html`）和测试脚本（`check.mjs`、`e2e.mjs`），需要定下来各自的取舍，避免后续又按上游旧做法改回去。

## 2. 决策

### 2.1 Claude 启动参数：`--setting-sources ''` 取代 `--safe-mode`

- Claude Code 2.1.156 起 `--safe-mode` 已被移除，继续传会报未知参数。改用 `--setting-sources ''`：不读用户全局的 settings.json、技能和 MCP 配置，隔离意图不变。
- `CLAUDE_EFFORT` 不再从子进程环境里清理：它是当前会话的思考力度，子进程应当继承。`SESSION_ENV` 相应移除这一项。
- settings.json 里的自建网关变量（`ANTHROPIC_BASE_URL`、`ANTHROPIC_AUTH_TOKEN`）仍由 `claudeEnv()` 注入子进程环境，隔离启动下不补就会打默认官方地址。

### 2.2 删项目：先改名摘出，后台重试挪目录

- 删项目时先把 `topic.json` 改名为 `.deleted.json`：首页靠 `topic.json` 判断项目在不在，改名后立刻不列。后台再把目录挪进 `_deleted/<时间戳>-<slug>`。
- Windows 上文件/目录刚被停掉的进程占用会抛 `EBUSY/EPERM/EACCES`：后台每 500ms 重试、最多 60 秒；挪好后把 `.deleted.json` 改回 `topic.json`，保留「挪回数据目录即可恢复」的撤销办法。一直挪不出去时把名字改回去，不留下「首页看不到、目录还在」的死项目。
- 正在跑的开题/回答进程先杀掉；还没跑起来的待开题任务一并取消。

### 2.3 开题排队：首答压住开题，空闲自动开题

- 新项目建好先挂起，不立刻起开题引擎。首答开始后压住开题，首答结束（成功/失败/取消）再放行，两条引擎进程不抢跑。
- 一直没人问，过空闲时间（默认 20 秒，`VIBE_LEARNING_PREPARE_IDLE_MS` 可覆盖）自动开题。删未开题项目不报错、不留定时器。

### 2.4 流式 SVG：收完整再画，清洗策略不放宽

- 没收到完整 `</svg>` 前不渲染半截图，避免半截标记留在页面上。
- 先用宽容的 HTML 容器解析（模型漏转义 `&` 这类也兜得住），再交 DOMPurify；清洗策略不放宽：脚本、外部资源、`style`、`image`、`foreignObject`、事件属性仍去掉。

### 2.5 正文公式：复用本地 KaTeX，坏公式回退原文

- 正文、问题、引用里的 LaTeX（行内 `$...$`、`\(...\)`，独立 `$$...$$`、`\[...\]`）用 `vendor/katex` 本地渲染，不走 CDN；宽的独立公式横向滚动。
- 代码块/行内代码里的 `$` 不当公式；不闭合的 `$` 不匹配，货币文本不误判。坏公式回退成原文 `<code>`，不丢字。
- 选中文本存的是可见文字，旧数据没有公式也照常显示。

### 2.6 图里锚点：字下垫底色块

- 被追问的 `tspan.cm` 按包围盒在字下面插一块圆角 `rect.cm-bg` 垫底；底色用不透明 `color-mix(in srgb, var(--accent) 15%, var(--sheet))`，激活时 34%，不用半透明（会和图原有底色混脏）。点击仍走原来的备注卡片。

### 2.7 跨平台浏览器查找

- `check.mjs`、`e2e.mjs` 共用 `render.mjs` 导出的 `findBrowser()`：环境变量 `CHROME`/`BROWSER` 优先；再按平台找 Chrome、Edge 常见安装路径；找不到时明确提示，不再写死 Mac 路径。

## 3. 取舍与已知限制

- 公式选中后存的是渲染出来的可见文字，不是原始 TeX；需要原文时 KaTeX 输出里保留了 `<annotation encoding="application/x-tex">`。
- 开题排队只挡首答与开题之间的抢跑；多轮备注问答不会重复触发开题。
- `--setting-sources` 的具体隔离行为随 Claude Code 版本变化，升级引擎时回归一次 `settings.json` 环境变量注入。
