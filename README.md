# Harness · 多 AI 协作黑板

让 **Claude Code、Codex CLI、Antigravity** 这些 AI 命令行工具在同一块黑板上分工干活。你只跟「主控」说话；开帮手、派活、验收、收拾结论都由主控去做。你在旁边看着谁在干什么、做出了什么。

*A blackboard for several AI coding CLIs working together: you talk to one lead, the lead spawns and directs the others, and you watch the topology, the shared log and the live artefacts.*

![编排总台](docs/shot-orchestra.png)

## 能做什么

- **一个主控，多个帮手**：主控可以随时开新的席位，每个席位用不同的 CLI 和模型（比如 Claude 主控、Codex 施工、Gemini 复核）。它负责派活、收结果、让别人复核。
- **黑板**：对话、共识、决策、提问都记在一份只追加的日志里。主控自己收拾黑板，答过的问题、定下的事不用你一条条去点。
- **拓扑**：谁派给谁、谁在等谁、谁正在跑什么命令，一张图就能看清。
- **中途插话**：主控正在干活时你发的消息，能中途读输入的 CLI（Claude Code、Antigravity）会当场收到，读不了的会排队，气泡上标着是哪种。
- **产物舞台**：右边按"每次派活"列出这一轮改过的文件，能搜索，也能按目录看。网页、Word、Excel、PPT、3D、图片、PDF 都能直接预览，还能回看每一步的历史版本、前后对比、在作品上批注。
- **停掉也不丢**：手动停掉的一轮，下一轮能从停下的地方接着做。
- **自动换班**：帮手上下文快满了，或者 CLI 自己压缩过上下文，下一轮就换一个新帮手。
- **不写死**：接一个新的 CLI 只改 `kit/adapters.json`；状态叫什么、给哪些按钮、换班规则、文件栏挡掉哪些草稿，全在 `kit/defaults.json` 里。

| Word 文档预览 | 3D 场景预览 |
|---|---|
| ![docx](docs/shot-docx.png) | ![three](docs/shot-three.png) |

## 快速开始（Windows 便携版）

1. 到 [Releases](../../releases) 下载 `Harness-<版本>-win-x64.zip`，**整个文件夹**解压出来。
2. 装好至少一个 AI 命令行工具并登录。Harness 自己不带模型，靠它们干活：
   - [Claude Code](https://docs.anthropic.com/claude-code)（命令 `claude`）
   - [Codex CLI](https://github.com/openai/codex)（命令 `codex`）
   - Antigravity（命令 `agy`）
3. 双击 `Harness.exe`，新建会话：选好工作目录和主控用的工具、模型，然后在左边跟主控说要做什么。

- 包里自带精简版 Python，不用另装 Python 或 git。
- 数据默认放在 `%USERPROFILE%\.gemini\harness_hub`，可以在应用里改。
- 用掉的 AI 额度和费用都算在各个 CLI 自己登录的账号上。

## 从源码运行

内核只用 Python 3.12 标准库；桌面壳是 Electron 33（也可以直接用浏览器打开）。

| 想做什么 | 命令 |
|---|---|
| 只起内核，用浏览器看 | `python board.py serve --port 47800`，打开它打印的地址 |
| 桌面版 | `.\start.ps1`（Electron 路径用 `HB_ELECTRON` 指定） |
| 看演示（独立的 `.demo_hub`，不调真模型） | `.\start.ps1 -Demo [-Scene orchestra\|web\|docx\|xlsx\|pptx\|three\|media]` |
| 命令行操作黑板 | `python board.py init\|post\|mark\|seat\|run\|stop\|release\|step\|restore\|preview\|watch …` |
| 打包便携版 | `python tools/build_release.py [--out <release 下的子目录>]` |

演示会话由脚本演员 `demo/actor.py` 驱动，不调用模型，但走的是真实的内核管线：真实回合、真实文件改动、真实快照和插件渲染。

### 测试

```
python -m pytest -q                                   # 内核、HTTP/SSE、回合、中途插话、换班、文件栏……（全部用假 CLI）
electron . -- --selftest                              # 桌面版自检：发话 / 流式 / 决策 / 排队 / 分叉 / 插件热加载 / 归档
electron . -- --shot <场景> <out.png>                 # 离屏截图
electron lenses/_dev/verify.js                        # 舞台插件验收
```

所有测试和截图都用临时的数据目录，不碰真实数据。

## 它是怎么搭起来的

| 路径 | 内容 |
|---|---|
| `board.py` | 内核和命令行：只追加的日志、席位、租约（各 CLI 的原生会话）、回合、适配器、快照 |
| `hub_server.py` | HTTP / SSE 薄门面（纯标准库） |
| `ui/` | 工作台：对话 → 编排拓扑 → 产物舞台，纯静态 ES 模块 |
| `app/` | Electron 壳、自检、截图 |
| `lenses/` | 舞台插件（网页 / docx / xlsx / pptx / 3D / 媒体 + 兜底），`_sdk` 是协议封装 |
| `kit/` | 可以直接改的数据和文本：`adapters.json` 适配表、`defaults.json` 策略、提示词模板、协作约定 |
| `demo/` · `samples/` | 演示播种和确定性生成的样本文件 |
| `tests/` | pytest（假 CLI，不调真模型） |

想深入了解：

- [PRODUCT_RULES.md](PRODUCT_RULES.md)：产品规矩，优先于其它文档
- [ARCHITECTURE.md](ARCHITECTURE.md)：契约和设计
- [README_KERNEL.md](README_KERNEL.md)：内核和命令行
- [README_UI.md](README_UI.md)：工作台
- [lenses/README.md](lenses/README.md)：怎么写舞台插件

### 接一个新的 CLI

在 `kit/adapters.json`（或数据目录里的同名文件）加一条 JSON：怎么启动、怎么续上次的会话、权限档位、输出用哪种流解析器。输出是纯文本或已有的流格式时不用写代码。可选的能力也是数据：`live_input`（干活时能读新消息）、`resume_partial`（被停的一轮能接着用）、`usage_cumulative` + `session_log`（从 CLI 自己的记录里读真实上下文）、`denied_retry`（权限被拒后提示它换个做法重来一次）。

### 加一个舞台插件

在 `lenses/<id>/`（或运行中数据目录的 `lenses/<id>/`）放 `lens.json` 和 `view.html`，工作台不用刷新就会加载。

## 素材

界面风格致敬《NEEDY GIRL OVERDOSE》。`ui/ngo/` 里的部分图片素材版权归原作者所有，仅用于个人学习和非商业用途。第三方前端库（pdf.js、three.js、SheetJS 等）在 `lenses/_vendor/` 下，各自保留原许可。
