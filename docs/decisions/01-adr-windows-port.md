# 架构决策记录 (ADR-01): 移植到 Windows，并把本仓库定为唯一真源

> **文档状态**：`现行 📌`
> **文档编号**：`docs/decisions/01-adr-windows-port.md`
> **所属系统**:Draw to Learn
> **决策日期**：2026-12-15 | 决策 Agent: 豆包（MainAgent）

---

## 1. 背景与问题

上游程序只支持 macOS：`install.sh` 首行校验 `uname -s = Darwin`，`setup.mjs` 遇到非 darwin 直接退出，`serve.mjs` 用 `open`/`xdg-open` 开浏览器、用 `spawn('claude')` 必须靠 PATH 找到 CLI。使用者的工作机是 Windows，需要在同一台机器上给 Antigravity、Trae、Qoder、WorkBuddy、Croli、豆包 PC、Claude Code 等 Agent 提供同一份 skill。

另外，程序原先只装在 `~/.agents/skills/vibe-learning` 一份，改造后没有任何版本历史，谁改了什么无从追溯。

## 2. 决策方案

1. **平台差异收敛到 4 个函数**：`serve.mjs` 的 `launchBrowser()`（Windows 走 `System32\cmd.exe /c start`，失败退 `explorer.exe`）、`killTree()`（`taskkill /T /F` 绝对路径）、`claudeCli()`（`claudePath` 配置 → PATH → WinGet 链接目录 → WinGet 包目录；`.cmd/.bat` 经 `cmd.exe` 启动）；`setup.mjs` 的 `setupWindows()`（生成 `~/.vibe-learning/open.vbs`、桌面＋开始菜单 `.lnk`、图标）。业务逻辑不写 `process.platform`。
2. **环境变量三层合并**：`process.env` < `~/.claude/settings.json` 的 `env`（隔离启动不读它，不补就会去打官方地址） < `~/.vibe-learning/settings.json` 的 `env`（只对 Draw to Learn 生效，换网关、换模型不动全局 Claude Code）。隔离参数从 `--safe-mode` 改为 `--setting-sources ''` 的经过见 ADR-03。
3. **模型与思考力度可配**：`settings.json` 的 `model`、`effort` 覆盖默认的 `opus` / `high`；`effort` 写 `none` 或空串则不传 `--effort`，兼容不支持该参数的兼容网关。
4. **本仓库（`D:\Develop\Vibe-Learning`）是唯一真源**：`~/.agents/skills/vibe-learning` 及各 Agent 的 `skills\vibe-learning` 都是指向它的目录联接（Junction）。改代码只改这里，一路同步到所有 Agent，不需要再手工复制。
5. **治理层按 project-init 落地**：主目录只协调、施工进 Git worktree，完工必须整体提交并在干净 worktree 验收（`scripts/` 三个脚本）。看板在 `docs/handoff/ACTIVE_TASKS.md`。

## 3. 约束与防踩坑警告

> ⚠️ 以下四条都是实际踩过或极易踩的：
>
> 1. **不要用 `spawn('taskkill')`、`spawn('cmd')` 这类裸名字**：本机 PATH 被裁剪时会抛 `ENOENT` 且是异步 `error` 事件，未挂处理器会直接把服务进程打崩（本轮实测崩过一次）。一律走 `sysExe()` 拼 `System32` 绝对路径并挂 `on('error')`。
> 2. **行尾统一 LF**：仓库 `core.autocrlf=false`、`core.eol=lf`。在 Windows 上用别的工具另存为 CRLF，会让 `git diff` 变成整文件重写，评审失效。
> 3. **隔离启动会屏蔽 Claude Code 的配置**：网关卡在 `~/.claude/settings.json` 的 `ANTHROPIC_BASE_URL` 里时，必须由程序显式把 `env` 注入子进程，否则表现为「连不上 Claude」，且报错信息里看不出是配置没读到。当前隔离参数是 `--setting-sources ''`（旧的 `--safe-mode` 已被 Claude Code 移除）。
> 4. **不要为图省事把 `preparing` 卡死的项目删掉**：那是学习者的真实记录，先看 `topic.json` 再动，必要时只清 `preparing` 标志，正文别碰。