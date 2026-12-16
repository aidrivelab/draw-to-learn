# Draw to Learn

> 基于 [Tasihi89/vibe-learning](https://github.com/Tasihi89/vibe-learning)（MIT）改造：补上 Windows 支持，把 AI 引擎做成可切换的（AtomCode / agy / 豆包 CLI / Claude Code），并加了设置页。原版权归 Tasihi89 所有，本仓库的修改同样以 MIT 发布。
>
> 仓库：[AtomGit](https://atomgit.com/AIDriveLab/draw-to-learn) · [GitHub](https://github.com/aidrivelab/draw-to-learn)

想学什么，写一句话。AI 回答你的时候，会一边讲一边把背后的道理画成一张图：有哪几样东西、它们怎么连、背后是哪条规律。看懂了图，你就能自己往下推。

它在你自己的电脑上运行（Mac / Windows），用你自己的 AI 命令行：AtomCode、agy、豆包 CLI 或 Claude Code。

![首页：写一句想学的，右上角是设置入口](docs/images/home.png)

![一步步翻的图：每页出一个变化，讲它的话就画在旁边（豆包 CLI · DeepSeek V4.1 Flash 实测）](docs/images/step.png)

![翻到最后，整张图连起来（同一题第 4 页）](docs/images/answer.png)

## 能做什么

- **每个回答一张 AI 自己画的图**。图上写真名字（术语），每个跟一句大白话。讲的是有先后的事，图会一页一页翻：每页出一个变化，讲它的那句话就画在旁边，像老师在白板上边讲边画。
- **哪段没看懂，选中它接着问**。问答挂在旁边的备注里，备注还能展开成一整页，里面再选中再问。
- **记着你一路是怎么问下来的**。左边的目录、顶上的地图，重点的页可以标颜色。
- **复述**：想看看自己是不是真懂了，用自己的话讲一遍。AI 把你讲的画出来，和正确的对比，改掉想错的地方。改好的图可以收进首页的「思维模型」。
- **都在你自己的电脑上**：学习记录存在本机，提问用的是你自己本机的 AI（AtomCode、agy、豆包 CLI 或 Claude Code）的登录和额度。

## 安装

需要一台 Mac，装好并登录了 [Claude Code](https://claude.com/claude-code)。

**方法一（推荐）**：打开 Claude Code，把这句话发给它：

```
帮我安装 Draw to Learn：https://github.com/aidrivelab/draw-to-learn
```

一两分钟就装好。装好后浏览器会自己打开首页，桌面上多一个「Draw to Learn」图标，Claude 会告诉你怎么用。

**方法二**：打开「终端」，粘贴这一行，按回车：

```
curl -fsSL https://raw.githubusercontent.com/aidrivelab/draw-to-learn/main/install.sh | bash
```

### 给 Claude 看：帮用户安装时照这个做

1. 在终端运行 `curl -fsSL https://raw.githubusercontent.com/aidrivelab/draw-to-learn/main/install.sh | bash`。它会确认装了 Claude Code，把程序放到 `~/.claude/skills/vibe-learning/`（同时是一个 skill，以后用户打 `/vibe-learning` 就能用），没有 18 版以上的 Node 就下载一份只给它用的（放在 `~/.vibe-learning/_node/`），再在「应用程序」里做图标、桌面放快捷方式、打开首页。不需要管理员密码。
2. 中途出错，照报错的话处理。多半是网络：上 GitHub 或 nodejs.org 要开代理的，请用户打开代理再运行一次。
3. 跑完，把最后「装好了」那一段原样转告用户。

### Windows（本机已改造成能跑）

原版只支持 Mac。这个副本加了 Windows 分支，装法：

```
# 1. 下载仓库解压到 ~/.agents/skills/vibe-learning（各 Agent 的用户级 skill 目录都链到这一份）
# 2. 跑一次 setup：做图标、桌面和开始菜单快捷方式、静默启动器，并打开首页
node "$env:USERPROFILE\.agents\skills\vibe-learning\setup.mjs"
```

之后双击桌面「Draw to Learn」就能打开；命令行等价物是 `node "$VL/serve.mjs"`，关掉服务是 `node "$VL/serve.mjs" stop`。
要求：Node 18+，以及至少一个装好并登录的命令行 AI（AtomCode、agy、豆包 CLI 或 Claude Code）；默认 AtomCode，可在右上角设置页切换。

## 怎么用

- **打开**：点桌面上的「Draw to Learn」（「应用程序」里也有，可以拖到程序坞），或者在 Claude Code 里打 `/vibe-learning`。
- **学**：在首页写一句想学的东西，按回车。有先后的事，图会分几页，点「下一步」往下翻。
- **追问**：哪一段没看懂，用鼠标选中它，点「问 Claude」。
- **复述**：鼠标移到回答上，点右上角的复述图标，用自己的话讲一遍。

## 设置：选本机的 AI 和模型

![设置页：自动检测本机已装的 AI 命令行、登录状态和可选模型](docs/images/settings.png)

打开首页或学习页右上角的设置入口（`/settings/`），页面会自动检测本机装了哪些命令行、有没有登录、版本和路径，并列出现有模型；点卡片切引擎，下面选模型，自动保存，下一题生效。没装或没登录的也会列出来但点不了，卡片上直接写怎么登录。

## 要知道的

- **花的是你自己的 AI 额度**。回答默认用本机的 AtomCode，也可以在设置页切换成 Claude Code、agy 或豆包 CLI；一个回答一般要一两分钟，比平时聊天花得多。
- **学习记录**存在 `~/.vibe-learning/`，只在你的电脑上。
- **AI 能碰什么**：能上网查资料；只读得到每个学习项目自己的文件夹；只能往项目的 `files/` 里存东西；不能运行命令。想让它讲你电脑上的代码、软件，在 Claude Code 里说「让 Draw to Learn 能读我电脑上的文件」（会先跟你说清楚风险）。
- Mac 和 Windows 都能跑，页面和回答都是中文。

## 更新和卸载

- **更新**：在 Claude Code 里说「更新 Draw to Learn」，或者再运行一次上面那行安装命令。学习记录不动。
- **卸载**：在 Claude Code 里说「卸载 Draw to Learn」。

## 模型实测对比（2026-12-16）

同一台 Windows 电脑、同一个问题 **「为什么煮饺子时，生饺子先沉到锅底，煮熟后又浮起来？」**、同一份回答格式（`answer-spec.md`）和同样完整的提示词下，四个本机模型各回答一次。耗时是真实墙钟时间；只测了一次，会受当时网络和额度排队影响；质量评价是主观判断，下面截图都是页面原样截图，没有修图。原始数据在 [`docs/benchmark/2026-12-16-models/`](docs/benchmark/2026-12-16-models/)。

| 引擎 / 模型 | 总耗时 | 开始出字 | 输出 | 图形结果 | 质量评价 |
| --- | ---: | ---: | --- | --- | --- |
| 豆包 CLI · DeepSeek V4.1 Flash | 163.4 秒（最慢） | 151.6 秒（页面空白等约 2 分半） | 4 页分步图，6827 字，3 行 JSON 全部合法 | 四页连贯，浮力、重力、饺子大小变化清楚，文字没有重叠 | 最好 |
| Antigravity CLI · Gemini 4 Hydrogen | 95.6 秒 | 84.6 秒 | 4 页分步图，7136 字，JSON 全部合法 | 三块状态叠着画，右侧解说清楚；图偏小偏紧凑，卡片下方留白略多 | 很好 |
| AtomCode · glm5.3-flash | 58.6 秒（最快） | 39.4 秒 | 单张对比图（生 / 熟两格），2874 字，JSON 全部合法 | 左格文字挤在一起（「比水重所以沉」和「整体沉到锅底」叠字），内容也偏简单 | 一般 |
| AtomCode · Qwen4-35B-A3B | 95.0 秒 | 70.5 秒（中间还报「在查资料 / 在读 topic.json」） | 5 页分步图，5290 字，JSON 全部合法 | 最后一页多处文字叠成一团 | 速度快但图不稳 |

| 豆包 CLI · DeepSeek V4.1 Flash（第 3 页） | Antigravity CLI · Gemini 4 Hydrogen（最终页） |
| :---: | :---: |
| ![豆包 DeepSeek V4.1 Flash](docs/images/compare-doubao.png) | ![agy Gemini 4 Hydrogen](docs/images/compare-agy.png) |
| **AtomCode · glm5.3-flash（单张对比图）** | **AtomCode · Qwen4-35B-A3B（最终页）** |
| ![AtomCode glm5.3-flash](docs/images/compare-glm.png) | ![AtomCode Qwen4](docs/images/compare-qwen.png) |

**结论：** 要图和讲解都稳，优先选豆包 CLI 的 DeepSeek V4.1 Flash 或 agy 的 Gemini 4 Hydrogen；赶时间且图要求不高，AtomCode 的 glm5.3-flash 最快；Qwen4 速度居中，但最后一页图里文字重叠明显，默认不推荐。

## 想换别的 AI

回答引擎可以在设置页（`/settings/`）里切换：AtomCode、agy（Gemini CLI）、豆包 CLI 或 Claude Code。整个程序只有 `serve.mjs` 的 `startAgent()` 在调 AI。想再接一种命令行 AI，照着它下面的 `startXxx()` 加一个分支，先读 `AGENTS.md` 的「换成别的 AI」。

## 它是怎么运转的

```
浏览器里的页面  ⇄  serve.mjs（本机的小服务，127.0.0.1:4178）  ⇄  claude -p（你自己的 Claude Code）
                         │
                  ~/.vibe-learning/<项目>/：问答、资料
```

页面把问题和这一页的来龙去脉发给本机的小服务，小服务调用你电脑上的 Claude Code，回答边写边传回页面，页面边收边画。回答的格式和画图的规矩在 `answer-spec.md`，设计为什么是现在这样在 `docs/design.md`，改它之前先读 `AGENTS.md`。

## 协议

基于 [Tasihi89/vibe-learning](https://github.com/Tasihi89/vibe-learning) 修改，遵循 [MIT](LICENSE)。页面用到的开源库（marked、DOMPurify、KaTeX）和它们的协议见 [`vendor/`](vendor/README.md)。
