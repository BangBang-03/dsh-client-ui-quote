# dsh-client-ui-quote

[![npm](https://img.shields.io/npm/v/dsh-client-ui-quote.svg)](https://www.npmjs.com/package/dsh-client-ui-quote)
[![downloads](https://img.shields.io/npm/dm/dsh-client-ui-quote.svg)](https://www.npmjs.com/package/dsh-client-ui-quote)
[![test](https://github.com/BangBang-03/dsh-client-ui-quote/actions/workflows/test.yml/badge.svg)](https://github.com/BangBang-03/dsh-client-ui-quote/actions/workflows/test.yml)

> 在 DSH 里**选中一段文字**，浮层给出「评论 / 添加到对话 / 侧边对话」。引用以 DSH 原生 `reference-chip` 进输入框，发送后合成**一颗胶囊**，并在原文留下高亮与序号。
> 之后可以跳回原文、复制为 Markdown、在右侧栏**引用清单**里搜索 / 审阅 / 导出，也可以把**侧边线程**的结论带回主会话。
> **所有路径只写草稿、绝不代发**；引用内容不出本机。

[设计说明](docs/design.md) · [自检细节](docs/testing.md) · [开发与发布](docs/release.md) · [English](docs/README.en.md) · [贡献](CONTRIBUTING.md)

## 30 秒上手

1. 安装：桌面版在应用内插件页搜索 `dsh-client-ui-quote`，或 `dsh plugin --profile desktop add dsh-client-ui-quote`。
2. 在消息、文件预览、终端或 diff 里**选中文字**，浮层选「评论」或「添加到对话」。
3. 发送后回原文看高亮；悬停胶囊可**跳回**、可**复制为 Markdown**；右侧栏「引用清单」（桌面 `Alt+L`）可搜索、导出、审阅。

## 界面

| 划词浮层 | 评论：引用与评论各一格，都能改 |
| --- | --- |
| ![选中文字后的引用浮层（官方浮层不可用时的回退形态；合并态在官方「引用文本」按钮后追加这三项）](docs/screenshots/bar.png) | ![评论框：引用正文与评论分开可编辑，可勾选「让模型逐条回应」](docs/screenshots/comment.png) |

| 发送后的胶囊 + 悬停卡片 | 右侧栏的「引用清单」页 |
| --- | --- |
| ![悬停胶囊：引用、评论、跳回原文、改这条引用、复制](docs/screenshots/card.png) | ![引用清单：搜索本会话全部引用、跳回原文、导出 Markdown，底部是侧边线程回流](docs/screenshots/panel.png) |

四张界面轮播（24 秒，静态截图合成，非实时录屏）：

![界面总览：浮层 → 评论 → 胶囊卡片 → 引用清单](docs/screenshots/overview.gif)

素材说明见 [`docs/screenshots/README.md`](docs/screenshots/README.md)。

## 功能一览

| 能力 | 行为 |
| --- | --- |
| **划词浮层** | 对话正文默认并入官方「引用文本」浮层（同 key `quote`、`priority:-1` 接管），在官方按钮后追加「评论 / 添加到对话 / 侧边对话」；官方浮层不可用或 `mergeOfficialBar:false` 时回退自己的浮条，文件预览 / 终端 / diff 始终用自己的浮条。贴选区摆放，配色从宿主取样、深浅主题都适配；文案随界面语言（zh / en / ru）。 |
| **评论** | 浮层就地变评论框：引用正文与评论各一格、都能改；`Enter` 提交、`Esc` 关闭、空内容禁用确认；可选「让模型逐条回应」。 |
| **添加到对话** | 引用落到草稿最上方，输入框里已有的文字另起一行接在下面，光标停在末尾。 |
| **侧边对话** | 引用写进一条独立侧边线程的草稿。默认由宿主半建隐藏子会话（`origin: "subagent"`，不在会话列表）并注入一条隐性上下文；宿主半不可用退回 `sessions.fork`；`sideChatBackend: "better"` 时优先 dsh-better-sidebar。三种后端都**不发送**，一条主会话只开一条线程。 |
| **草稿芯片与聚合条** | 引用是原生行内芯片；输入框上方 `引用 ×N` 聚合条支持逐条跳回、`✎` 编辑、`×` 移除（优先宿主 `consumeToken` 精确删除，退回聚焦 + 退格）。 |
| **发送后胶囊** | 引用与评论合成一颗胶囊留在消息里；悬停出全文卡片，可展开、可复制；一条消息多处引用就是多颗胶囊，中间原话位置不变。 |
| **整轮引用** | 助手回合末尾的「引用提问 / 引用回答」把整轮原文带进评论框；只取对话正文，思考与工具过程不混入，记录型轮次也能定位。 |
| **原文高亮与跳回** | 原句留下高亮与序号，**回合回复结束后自动收回**（`keepHighlight: true` 可常亮）；同一条消息里的多句引用各留各的标记，切到别的对话或页签再回来会自动补画；`跳回原文` 把来源消息停到视野上方 24px 并闪一下。 |
| **引用清单** | 右侧栏页面：搜索、跳回、单条复制 / `导出 Markdown`、`导出 JSON`、`待处理 / 已解决` 与 `#标签`、批量插入，底部是侧边线程回流与宿主自检。 |
| **修订与逐条回应** | `改这条引用` 追加一条新引用并给旧胶囊挂 `已修订`；勾选逐条回应后，回复里的 `「引用N」` / `「Quote N」` 变成可悬停、可跳回的小徽章。 |
| **来源识别** | 正文、文件预览、终端、diff、聊天代码块都能划选；代码类来源按围栏代码块发给模型，预览与 diff 还带上探测到的路径、行号，卡片里可直接打开文件。 |
| **快捷键** | 桌面默认 `Alt+Q` 引用 / `Alt+C` 评论 / `Alt+B` 侧边对话 / `Alt+L` 清单，均可在设置里改；Web 无默认绑定，命令仍列在设置中。 |

## 安装

要求 DSH ≥ 0.2.0-rc.2 的 **web / 桌面**客户端（`engines.dsh` 只有下限、没有上限，0.2.2-rc.5 源码核对）。稳定版当前 **0.14.5**。

```bash
dsh plugin --profile desktop add dsh-client-ui-quote
```

开发时用 `dsh plugin --profile desktop add link:<clone-path>`，改完刷新即生效；日常运行请用 npm 包。手工注册时把 `"dsh-client-ui-quote": "^0.14.5"` 写进 profile 的 `dependencies`、`dsh.profile.bundles` 追加同名条目再重启（包自带 `cordis.patch.yml`，不用手写 loader）；卸载就是移除这两处。完整流程见 [`docs/release.md`](docs/release.md)。

## 目录结构

每个目录都有自己的 `README.md`，写清该目录的职责、文件清单与改动约定；根 README 只做索引与验收口径。

| 路径 | 作用 |
| --- | --- |
| `lib/` | 插件两个出口：`client.js` 承载客户端全部功能，`index.js` 是宿主半、只做隐藏侧聊线程。见 [`lib/README.md`](lib/README.md)。 |
| `locale/` | 插件页卡片的 zh / en / ru 元数据；界面词条在 `client.js` 的词典里。见 [`locale/README.md`](locale/README.md)。 |
| `test/` | 四套离线断言（839 组）、DOM 垫片与真浏览器版。见 [`test/README.md`](test/README.md)。 |
| `docs/` | 设计、自检、发布、市场材料与英文版。见 [`docs/README.md`](docs/README.md)。 |
| `docs/screenshots/` | 本页「界面」一节用到的截图与轮播 GIF。见 [`docs/screenshots/README.md`](docs/screenshots/README.md)。 |
| `submission/` | 插件市场投稿条目。见 [`submission/README.md`](submission/README.md)。 |
| `.github/` | CI / 发布工作流与 PR 模板。见 [`.github/README.md`](.github/README.md)。 |
| 根目录 | `package.json`（清单 + `files` 白名单）、`cordis.patch.yml`（组合包补丁）、`icon.svg`、`AGENTS.md`（红线 + 路由表 + 文档同步）、`CONTRIBUTING.md`、`CHANGELOG.md`。 |

## 配置

开关存在本机 `localStorage` 的 `dsh-client-ui-quote:v1:config`，白名单键，类型不符或越界一律丢弃：

| 键 | 默认 | 作用 |
| --- | --- | --- |
| `minChars` | `1` | 选区短于这个字数就不弹浮层。 |
| `maxQuoteChars` | `4000` | 引用超长时截断并提示；`0` 表示不限。 |
| `replyByDefault` | `false` | 「让模型逐条回应」的起始状态；勾选/取消会记住，下一引用沿用。 |
| `attribution` | `true` | 是否把可读来源头（`引自第 N 轮 · 助手`）写进线格式。 |
| `highlight` | `true` | 是否绘制原文侧高亮。 |
| `keepHighlight` | `false` | 回合结束后是否保留高亮与序号（坐标始终保留）。 |
| `mergeOfficialBar` | `true` | 对话正文的划词动作并入官方「引用文本」浮层；官方浮层不可用、插件被停用或关闭此项时回退自己的浮条（文件预览 / 终端 / diff 始终用自己的浮条）。 |
| `sideChatBackend` | `"native"` | 侧边对话后端：`"native"` 优先宿主半隐藏线程，`"better"` 优先 dsh-better-sidebar；两者都不要求安装 better-sidebar。 |
| `language` | `"auto"` | `"auto"` 跟随宿主，或固定 `"zh"` / `"en"` / `"ru"`。 |

调试句柄 `window.__dshQuote`：`config()` 看开关、`setConfig({...})` 改开关、`state()` 看浮层状态、`probe()` 看宿主服务可见性与 `lastFailure`（只记阶段与原因，不记引用正文，可直接贴进 issue）。

## 自检

```bash
node --check lib/client.js
npm test          # check + capsule + panel + host，839 组
```

合计 **839 组**（check 12 + capsule 600 + panel 176 + host 51），`npm test` 全绿；`.github/workflows/test.yml` 在每次 push / PR 上用 Node 18/20/22 各跑一遍。真浏览器版 `test/capsule.html` 共 51 项。四套断言各自覆盖什么、怎么跑、坑在哪，见 [`docs/testing.md`](docs/testing.md)。

## 兼容性

| 运行面 | 版本 | 约定与适配 |
| --- | --- | --- |
| DSH 宿主 | `>=0.2.0-rc.2`（0.2.2-rc.1 实测复核、0.2.2-rc.5 源码核对） | 只有下限、不写上界；每个宿主契约都按「探测 → 缺失即降级」处理，不假设存在 |
| Node（宿主半 + 离线断言） | `>=18`；CI 跑 18 / 20 / 22 | 宿主半只用 Node 内置模块与 `ctx.get`；`AbortSignal.timeout` 缺失时退化为无超时，仍能建线程；插件本身零运行期依赖 |
| 渲染引擎 | DSH 自带 Chromium（Electron 桌面端 / web profile） | 语言基准是 ES2020（`?.`、`??`），**刻意不用** `structuredClone`、`Array.prototype.at`、`Object.hasOwn`、`String.replaceAll`、`findLast` 等更新 API |
| CSS 特性 | `color-mix()` 需 Chromium 111+；`:has()` 需 105+ | 两者只影响观感：样式表里**每一处** `color-mix()` 前面都留了 `rgba()` 兜底；`:has()` 只用于侧聊页空态显隐，缺失时最多多一层空态文字，不影响引用功能 |
| Custom Highlight API | `CSS.highlights` 需 Chromium 105+ | 缺失时原文高亮退回浮层矩形 + 序号，坐标与跳回不受影响（`quoteHighlightSupported` 探测） |
| 宿主日志字段 | DSH `>=0.2.0-rc.2` | `user/message` 的 `source.kind` 只用来识别注入上下文；**缺失时按读者原话读取**，客户端清单 / 线程回流与宿主半采用同一口径 |
| 文本编码 | UTF-8 | 线格式坐标是 base64url（无空白、不破坏 blockquote）；**CRLF 消息按 LF 解析**，Windows 粘贴的 `\r\n` 不会污染引用正文 |
| 文档形态 | 有 `<html>` 即可 | 没有 `<head>` / `<body>` 的文档（早期启动、非 HTML 宿主）会挂到根元素上，不再抛错 |
| 本机存储 | `localStorage` | 被禁用时不记忆坐标、审阅状态与芯片索引，当页功能照常；内容不出本机 |

## 已知限制

- **DSH 兼容是开区间**：`engines.dsh` 为 `>=0.2.0-rc.2`，只有下限（0.2.2-rc.5 源码核对）。宿主改内部接口时表现为静默降级，升级后请跑 `npm test` 与一次侧聊探针；**不要写上界**，否则下一次 rc 会被 DSH 直接禁用。
- **依赖宿主内部契约**（app.asar 0.2.1-rc.3 首次实测、0.2.2-rc.5 源码核对）：客户端依赖 `conversation.input.overlay`、`inputTriggers.registerSource`、`insertReference` / `consumeToken`、scoped `slash/input-insert-reference`、`sessions.fork` / `sessions.retain`、`sidebarRightTabs` / `sidebarRight.openResource`、`reference-chip`、`conversation.chat.turnTail`；宿主半依赖 `webServer.register` / `connection.requestRejection` / `agents.create` / `subagent/descriptor` v3。缺哪一项就按回退链降级，不会让插件整体挂掉。
- **与官方 `dsh-message-quotes` 的关系**：DSH 0.2.2 自带「引用文本」选区和 blockquote 展示。官方引用由宿主渲染，本插件不二次包装；我们自己发出的引用（带 `❝`）在官方解码后的 `[data-quote-preview]` 里仍会被识别成胶囊。0.2.2-rc.5 的 `QuotePreview` 在带 summary / removal 时会同时渲染摘要 label 和移除按钮，本插件优先读内层 `[data-quote-preview-text]`，不会把 chrome 当正文；宿主在不可继续的子代理里隐藏官方引用动作时，本插件也不弹浮层。对话正文上默认合并成一套 UI：本插件以 key `quote`、priority -1 接管官方浮层（0.2.2-rc.5 的 `dsh-client-ui-chat` / `ui-slots` 源码核对），先复刻官方「引用文本」，再追加评论 / 添加到对话 / 侧边对话；官方浮层不可用、`dsh-message-quotes` 被停用或 `mergeOfficialBar: false` 时回退自己的浮条，文件预览 / 终端 / diff 仍走自己的浮条。官方那条只带原文、不带坐标，因此不参与原文高亮与跳回。
- **隐藏线程的种子形状是硬契约**：一个收口回合（`turn/start` → `step/start` → 空 `system/message` 头 → 隐性上下文 → `step/end` → `turn/end`）+ `subagent/descriptor`；第一个 surface 节点必须是 system 头，descriptor 必须排在继承切点之后，否则历史打不开（`subagent/not-resumable`）。客户端用形状版本戳只复用自己建过的线程，旧线程点一次即重建。
- **「改这条引用」是追加，不是原地编辑**：DSH 的 transcript 只追加、没有编辑 API；修订发出一条新引用，旧胶囊挂 `已修订`（本机 `localStorage`，按 `ref + 原文` 归一键，上限 60 条）。
- **线格式只增不改**：`> ❝ …` / `> ❞ …` / `> ※ 指令：…` / `> ※ 引自第 N 轮 · 助手 │q1:…`；标记形状的正文会转义，旧消息没有转义层仍按旧规则读。代码引用靠首行围栏识别，收尾围栏必须成对。
- **路径与行号是 DOM 探测**：文件预览、diff、聊天代码块拿不到宿主标注时就不带，引用本身不受影响；Markdown 预览没有源码行锚点。宿主换渲染形状时只会丢这些附加信息。
- **跨消息的选区不带来源头**：起点与终点分属不同消息时照常发出，但不写 `引自第 N 轮`、也不带可跳回坐标——一句话横跨两轮时任何单一轮次都是错的。
- **同一行里同一句出现多次时按原文去重**：坐标里的 `n` 记录「这一句的第几次出现」，但当前选词路径拿不到“选的是第几次”，重复保存同一句会复用已有坐标并指向第一次出现；同一行里不同措辞的多句引用不受影响（按 `ref + 原文` 分别记录）。
- **高亮依赖 `CSS.highlights`**：支持时由浏览器直接绘制（滚动、流式输出都跟手），不支持时退回浮层只画序号；行不在视口、文字已变、宿主不给 `Range` 时静默跳过，绝不改宿主 DOM。回合尾槽位缺失时高亮保持常亮（等同 `keepHighlight: true`）。
- **页签/侧栏切回后的补画依赖宿主的隐藏方式**：DSH 0.2.2-rc.1 的停靠页签用 `hidden` 属性、收起的右侧栏用 `aria-hidden`（`app.asar` 0.2.2-rc.1 源码核对）；如果宿主改用纯 CSS `display` / `visibility` 隐藏，补画不会触发，下一次滚动或消息变化会恢复。宿主换隐藏方式时只是少一次主动重画，不影响坐标与胶囊。
- **浮层层级夹在宿主之间**：宿主设置面板的背景是 `z-index:1000`、宿主 toast 是 1100（`dsh-web-frontend` 资源 CSS，0.2.2 实测）；本插件的聚合条、划词栏、toast、悬停卡片固定在 980–983，不会盖住设置面板。宿主若调整层级，只影响遮挡顺序，不影响引用本身。
- **侧边对话与主会话记忆不互通**：只带创建时最近几轮的快照（上限 8000 字），之后互不同步；回答要回来，只能在清单页点「带回主会话」（写成草稿，不发送）。
- **清单数据来自事件日志 + 本机索引**：历史分页，更早的要点「加载更早的消息」；上下文压缩裁掉的消息靠本机索引兜住，只在本机、不跨设备。右侧栏服务缺失时页面不注册，`Alt+L` 只给一条 toast。
- **没装插件的窗口会看到线格式原文**：胶囊是客户端增强层，另一个 profile 或插件被停用的窗口会原样显示 `> ❝ …`；插件加载与窗口唤醒时会重扫补画。
- 仅 web / 桌面 profile；输入框内的选区属于改稿、不触发；收起状态的胶囊是单行，长引用会被省略号截断（悬停或点开可看全文）。

完整的宿主契约、回退链与设计取舍见 [`docs/design.md`](docs/design.md)。

## 贡献

PR 目标分支是 `main`，标题写成 `fix(quote): 中文说明` 这类口径（squash 后就是主干提交标题）；提交前跑 `node --check lib/client.js && npm test`。规则见 [`CONTRIBUTING.md`](CONTRIBUTING.md)，红线见 [`AGENTS.md`](AGENTS.md)，变更见 [`CHANGELOG.md`](CHANGELOG.md)。

## License

[MIT](LICENSE)
