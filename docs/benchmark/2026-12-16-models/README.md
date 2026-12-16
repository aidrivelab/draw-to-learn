# 2026-12-16 本机模型实测原始数据

测试问题：**为什么煮饺子时，生饺子先沉到锅底，煮熟后又浮起来？**

同一台 Windows 电脑、同一份回答格式（仓库根目录的 `answer-spec.md`）和同样完整的提示词，让当时本机可用的四个模型各回答一次：

| 文件前缀 | 引擎 | 模型 |
| --- | --- | --- |
| `doubao-deepseek-v4.1-flash` | 豆包 CLI | DeepSeek V4.1 Flash（CLI 默认） |
| `agy-gemini-4-hydrogen` | Antigravity CLI（agy） | Gemini 4 Hydrogen（agy 默认） |
| `atomcode-glm5.3-flash` | AtomCode | AtomGit-glm5.3-flash |
| `atomcode-qwen4-35b-a3b` | AtomCode | AtomGit-Qwen4-35B-A3B |

每个模型两个文件：

- `.json`：服务端测到的汇总数据。`totalSec` 是请求开始到回答结束的秒数；`firstDeltaSec` 是第一次收到正文的秒数；`firstStatusSec` 和 `statuses` 是查资料等状态提示；`jsonLines` / `validJsonLines` 是模型返回的 JSON 行数和能解析的行数；`chars` 是正文字符数；`stats` 是各块内容的摘要（图类型、字数、`data-step` / `data-say` 数量）。
- `.txt`：模型原样返回的三行 JSON（文字块、图块、结尾文字块），页面就是用这份内容渲染出 README 里的截图。

说明与限制：

- 每个模型只跑了一次，耗时是真实墙钟时间，会受当时网络、模型服务排队和本机状态影响。
- 质量评价是主观判断，对照的是页面渲染后的截图（README 的「模型实测对比」一节）。
- 所有原始回答均未修改，README 里的截图也是页面原样截图。