# ADR 02：把回答引擎换成随换随用的适配层，默认 atomcode

> **文档状态**：`现行 📌`
> **文档编号**：`docs/decisions/02-adr-atomcode-engine.md`
> **最后修订**：2026-12-15 | 修订 Agent: 豆包（MainAgent）

## 背景

上游只有一个回答引擎：`claude -p`，用的是 Claude Code 的登录和额度。这台机器上 Claude Code 指向的是本机网关（`127.0.0.1:4199`），网关不开，页面上就一个回答也出不来。本机另有两个已经登录、能直接用的命令行 AI：`atomcode`（AtomGit CodingPlan，glm5.3-flash / Qwen4）和 `agy`（Gemini 4 Hydrogen）。

## 决定

1. `serve.mjs` 的 `startAgent()` 改成按 `settings.json` 的 `engine` 分派：`atomcode`（默认）、`claude`。以后加 `agy` 只加一个分支，页面、提示词、回答格式都不动。
2. atomcode 的调用方式定为：
   `atomcode --prompt-file <临时文件> -C <项目目录> --output-format jsonl --append-system-prompt <SYSTEM> --no-review -y --no-telemetry [-y 之外只有 --model 可选]`
   - 提示词走 `--prompt-file`：Windows 命令行有长度上限，回答格式那条提示词一万多字，走参数会截断。
   - **不加 `--ephemeral`**。不带会话的无头请求会被 AtomGit 的策略拒绝（`403 access disabled by request policy`），Qwen4 还能过、glm5.3-flash 一律不过；加了会话就正常。这是实测出来的，不是参数猜错。
3. 流事件翻译：`message.delta` → 页面文字；`reasoning.delta` → 丢掉（思考过程不给学习者看）；`tool.started` → 页面上的「在读 xx / 在网上搜 xx」，同时作废之前半句话；`turn.completed` / `error` → 收尾。
4. 权限：atomcode 没有按工具收权限的命令行参数，`-y` 就是全放开。学习者明确选了「先全放开、能用为重」，所以先这样；`--append-system-prompt` 里只加一句「待在项目文件夹里」的软约束，不假装是硬限制。
5. **起子进程一律带 `windowsHide: true`**。服务本身没有控制台，再起一个控制台程序（atomcode、claude）会新建一个可见的黑窗口，用户看到的就是「每问一句弹一个 cmd」；带上这个参数走 `CREATE_NO_WINDOW`，连它自己拉起来的 MCP 服务（context7、playwright、pencil 那几个走 cmd/npx 的）也一起跟着不显示。
6. **切模型传 `--provider`，不传 `--model`**。AtomCode 的 `--model` 只改模型名、不动 provider，写 `AtomGit-Qwen4-35B-A3B` 会拿 glm 的 provider 去要 Qwen，直接被套餐挡成 403；`--provider <模型条目名>` 才对。所以 `settings.json` 的 `atomcodeModel` 写的是模型条目名（`AtomGit-glm5.3-flash` / `AtomGit-Qwen4-35B-A3B`）。

## 后果

- 页面上的 AI 在 atomcode 下**能执行命令、能写 `files/` 以外的文件**，和 `docs/design.md` 里「不能运行命令」的旧描述不一致；那句描述只在 `engine: "claude"` 下成立。
- 不加 `--ephemeral` 的代价：AtomCode 会在 `~/.atomcode/sessions/` 留会话记录，问答多了要清。
- 质量：glm5.3-flash 能守住「一行一个 JSON、带 SVG」的格式（实测 3 次，58 到 120 秒一个回答），但 `data-say`（图里的话跟着页翻）时有时无，翻页时话不会变淡。这是提示词层面的问题，不是管道问题。

## 待办

- 接 `agy`（`step_update` 事件里 `text_delta` / `tool_name`）作为第二备选。
- 图里的 `data-say` 能不能稳定产出，看几次真实使用再决定要不要在 `answer-spec.md` 里加一句强调。