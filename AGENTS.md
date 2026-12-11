# AGENTS.md

**dsh-client-ui-quote** —— DSH（DeepSeek Harness）的划词引用插件。本页只写两件事：**红线**（违反即回滚）与**路由表**（按改动目标、症状、文件查位置）。产品行为以 `README.md` 的功能表为验收口径，改行为要同时改它。行号会漂，路由表里的行号只是锚点，**以函数名 / 常量名为准**。

## 一、红线

违反任何一条，改动应当被回滚，而不是「先合了再补」。

### 1.1 结构与生命周期

| # | 红线 | 为什么 | 违规长什么样 |
| --- | --- | --- | --- |
| R1 | 客户端功能只住在 `lib/client.js`；`lib/index.js` **只**承载隐藏侧聊线程的创建路由与种子，不承载其它功能 | 客户端 bundle 只有一个提示词/胶囊入口；host 半只补客户端公开面做不到的一件事——用 `agents.create` 建 `origin: "subagent"` 的种子会话。把浮层/胶囊搬进 host 半会让序列化与热重载全部变复杂 | 在 host 半加通用服务、别的路由、文件读写，拆新模块，引 TS、打包器、CSS 文件 |
| R2 | 客户端 bundle 内只 `require("react")`；host 半只允许 Node 内置模块与 `ctx.get` 宿主服务，不写 `peerDependencies` | `@deepseek-ai/dsh*` 的 peer 是唯一被 preflight 强校验的字段，写错整行会被 `disabled`；`check.mjs` 对未知 require 直接抛；host 半静态 import DSH 包会把插件版本绑死在宿主构建上 | 客户端引 lodash / 日期库；host 半 `import "@deepseek-ai/dsh-*"`；写 `peerDependencies`，改用 ESM `import` 客户端 bundle（bundle 是 vendor-CJS 工厂） |
| R3 | 不搬移、不改写、不删除宿主的 React 节点。胶囊 = 给原 run 加 `display:none`，再在它**前面**插入自己的节点；徽章只切**助手**消息的文本（用户自己写的「引用1」一个字都不许动），且原文必须能还原 | 那些节点归 React 所有，搬移会在下一次渲染时炸出第二颗胶囊或丢内容；用户消息里的编号是草稿的一部分 | `replaceWith`、改宿主节点文本、`innerHTML`、把 run 挪进自己的容器、在用户消息上切徽章、切完不还原 |
| R4 | 高亮、卡片、浮层、toast 一律是浮层（`position: fixed/absolute`），并且卸载要干净（`uninstall*` 系列成对） | 插件会被禁用、热重载；残留节点就是关不掉的黄条 | 往 transcript 里塞 `<mark>`；卸载只清样式不清节点 |
| R5 | `sessions.retain()` 必须配 `release()`；用现成的 `withSession` | 不释放会把会话钉在内存里 | 直接 `retain` 后忘记 release，或把 reference 存进模块级变量 |
| R6 | document 级单例走引用计数（`holdRuntime` / `releaseRuntime`），不挂在某个输入框座位的 effect 上 | 胶囊、浮层监听、快捷键都是 document 级，而座位会重挂、会不在 | 在 `QuoteSelection` 的 effect 里装胶囊增强器 |

### 1.2 数据与线格式

| # | 红线 | 为什么 | 违规长什么样 |
| --- | --- | --- | --- |
| R7 | **线格式只增不改**：`❝` / `❞` / `※ 指令：` / `※ … │q1:` 的语义、转义规则、剥离规则，改动必须兼容**已发出的旧消息**（旧消息没有转义层） | 已发送消息是纯文本，是唯一真相。改规则 = 历史引用全部错位——`❞` 截断引用、`※ │q1:` 静默丢行都真发生过 | 换标记字符、改 `REF_LINE` 正则、去掉 `escapeBodyLine`、让新字段挤进同一行 |
| R8 | 坐标随消息走（`│q1:<base64url>`），本机 `sourceIndex` 只是缓存 | 跨刷新、跨窗口、清单里「没被插件看着选中」的引用都要跳得回去 | 只把坐标写 localStorage；依赖「插入时插件正看着」 |
| R9 | 归一键 = `ref + 原文`（没有 ref 才退回 `text:` + 原文） | 同一句话从两个位置引用会互染「已修订」 | 只按原文建键 |
| R10 | 本机存储只用白名单键，统一 `dsh-client-ui-quote:v1:*` / `v2:*`；内容不出本机（不进模型上下文、不跨设备、不上报） | 用户的引用是隐私；宿主也没有同步通道 | 新键不带前缀；把审阅状态塞进消息文本发给模型 |
| R11 | 不写盘、不发外部网络请求。仅有的两个例外都是本机同源：本插件自己的 `POST /ui-quote/api/sidechat.start`（宿主半必须用 `connection.requestRejection` 做围栏）与 better-sidebar 的 `POST /sidebar/api/sidechat.start`；导出走 `Blob` 下载 | 客户端插件没有写盘接口，宿主也没给；引用是隐私，不能上报 | 加 `fetch` 上报、加 `fs`、自己拼 `data:` 大文件、把本地路由做成无围栏的开放端点 |

### 1.3 交互与降级

| # | 红线 | 为什么 | 违规长什么样 |
| --- | --- | --- | --- |
| R12 | **永不代发**：所有路径（含侧边对话、带回主会话）只写草稿 | 提问由用户写。`sidechat.start` 的 `question: ""` 是契约的一部分——非空会被当成线程第一条消息发出去 | 传非空 question、调发送接口、「顺手」帮用户发出 |
| R13 | 宿主服务/DOM 缺失 = 静默降级，绝不让整个插件挂掉 | 每个宿主契约都是探测而非保证：缺 `webServer` / `agents` / `connection` 时宿主半不注册路由或返回 503，客户端退回 fork；缺 better-sidebar、`CSS.highlights`、`consumeToken`、turnTail 槽位也都有兜底或直接隐藏 | 顶层 `throw`；`querySelector(...).foo` 空引用；把可选服务写进 bundle 的 `inject` 数组；host 半在 `apply` 里因缺服务抛错 |
| R14 | 公开 id 不改名：source `quote` + trigger `#`、命令 `ui-quote.quote/comment/sidechat/list`、tab `dsh-client-ui-quote/list`、locale 命名空间 `ui-quote`、class 前缀 `dshq-` | 用户改过的键位、已存的本地数据、离线断言都认这些名字 | 重命名 slot id / tab kind 图省事 |
| R15 | 文案三处同改：`lib/client.js` 的 `zh`/`en`/`ru`、`locale/zh.json` + `locale/en.json` + `locale/ru.json`、`package.json` 的 description；行为变了顺带改 README 功能表 | `check.mjs` 核对三份 locale 的元数据与 `sourceLost`；插件页只读 `locale/*.json` | 只加中文；改了浮层文案忘了 README |

### 1.4 质量、范围与发布

| # | 红线 | 为什么 | 违规长什么样 |
| --- | --- | --- | --- |
| R16 | `npm test` 全绿才算改完；新增行为必须带断言；**不许删断言或放宽断言换绿** | 839 组离线断言是唯一的回归网；这条线断过一次——文档里的断言数曾经三处互相矛盾 | 注释掉失败断言、`try {} catch {}` 吞掉、把期望值改成实际值 |
| R17 | 数字以实跑为准：check **12** 组 + capsule **600** + panel **176** + host **51** = **839**；**凡写到断言数的文件必须同改**——`README.md`、`docs/README.en.md`、`docs/design.md`、`docs/testing.md`、`docs/release.md`、`docs/distribution.md`、`test/README.md`、`CONTRIBUTING.md`、`.github/workflows/README.md`、`.github/pull_request_template.md`、CHANGELOG 当轮小节；改完用 `grep -rn "离线断言" --include=*.md .` 复核 | 断言数是对外承诺的一部分，同类对比也引用它 | 手写一个新数字；只改一处 |
| R18 | 新增 DOM API 先补 `test/dom.mjs` 垫片；新增宿主契约要在 README「已知限制」写出处（app.asar 或真机实测版本） | 否则 `capsule.mjs` 在 Node 里直接挂；没有出处的契约下个版本就会静默失效 | 用 `TreeWalker`/`CSS.highlights`/`Range` 但不垫片；「应该就是这样」 |
| R19 | 范围红线：不做图片/截图引用、不做 Topic 系统、不做常显大块引用、不做翻译/改写类选区动作、不做原地编辑已发送消息（DSH 没有 API，只能追加修订） | 主线是「文本引用 + 坐标 + 发送后的管理」；每加一条支线都会冲淡它 | 「顺手」把插件做成笔记/标注平台 |
| R20 | 分支：**GitHub 只有一个长期分支 `main`**，它同时是默认分支、开发线与发版线；不要新建长期 `lab` 分支，也不要把 `main` 当"待验收区"再往回拷。已推送的 `main` 不 amend / 不 rebase / 不 `push --force`；入库的 `package.json` 不能是 `-lab.N` 之类的预发布号（CI 已不再产生，出现即为手误） | 双分支时代（≤0.12.9）每次发版要按顺序搬三个 ref、维持 ff 祖先关系，而"main 是备份"的理由不成立（同一远端一起丢）；产物身份本来就由标签与 dist-tag 表达，第二个长期分支没承载额外信息 | 重新引入 lab/dev 长期分支；amend 已推的 main；把 `-lab.N` 版本号提交进仓库 |
| R21 | 推送通道：`git` 优先，失败走 REST 兜底，**同一轮别来回切** | REST 重建的提交时区归一到 `+0000`，同内容不同 SHA → 平行提交（`git status` 干净，远端多一条线） | 手动一半 git 一半 REST；分叉后用 force 掩盖 |
| R22 | 不进仓库：`node_modules/`、`.workbuddy/`、报告与截图工作区（`.dsh-quote-work/`、`PLUGIN-*.md` 都在仓库外）；`package.json` 的 `files` 是 npm 发货白名单，别加工作文件 | 包体、CI 时间、以及「报告被发到 npm」都不该发生 | `git add -A` 把工作稿一起提交；把 `AGENTS.md` 加进 `files` |

### 1.5 文档同步（原 `skills/docs/SKILL.md`）

用户说「**更新文件 / 更新文档**」= 按下面的默认文件集逐处检查；说「**更新日志**」= 只处理 `CHANGELOG.md`。不要再问「改哪几处」；只有会改变红线本身时才回问。

| 文件 | 管什么 | 什么时候必须动 |
| --- | --- | --- |
| `README.md` | 落地页：功能一览（验收口径）、安装、目录结构、自检、已知限制 | 行为、版本、已知限制、目录结构、断言数变了 |
| `AGENTS.md` | 红线与路由表 | 红线、文件/脚本、断言数（R16/R17）、分支或发版流程变了 |
| `CHANGELOG.md` | Release notes 的唯一来源 | 每个用户可见改动；发版时把 `## Unreleased` 变成正式小节 |
| `test/README.md` | 四套断言各自覆盖什么 | 断言数、套件职责变了 |
| `docs/design.md` | 工作原理、同类对照、`package.json` 声明、结构、下一步 | 架构/取舍变了；R17 的「真机验证」在这里 |
| `docs/testing.md` | 断言细节、真浏览器版 51 项 | 测试策略或套件变了 |
| `docs/release.md` | link / stable、推送通道、发布运维、发版前交付自查 A–F | 发布流程、分支拓扑、npm 通道、自查清单变了 |
| `docs/README.en.md` | 英文全文 | 英文卖点或功能列表变了 |
| `docs/distribution.md`、`submission/` | 渠道状态、投稿文案与市场条目 | 版本、功能亮点、渠道规则变了 |
| `CONTRIBUTING.md` | 外部贡献者的最短路径 | 断言数、PR 规则、CI 门槛变了 |

三条强制同步：版本号四处逐字一致（`package.json` / README 稳定版当前 + 安装示例 / CHANGELOG 小节 / `docs/distribution.md`）；断言数按 R17（数字必须来自 `npm test` 实跑，发版前全仓搜旧值，见 `docs/release.md` 的 B3）；文案按 R15 三语成对。

「更新日志」平时进 `## Unreleased` 的 `Added` / `Fixed` / `Changed` / `Docs`，发版时挪成 `## X.Y.Z — YYYY-MM-DD`（`publish.yml` 按 `## ${VERSION} ` 截取 Release notes）；每条写发生了什么、影响谁，不写 commit hash。

改完回复里列出改了哪些、没改哪些及原因；`docs/screenshots/*` 每个文件都必须被根 README 引用（check.mjs 有断言）。工作稿不进仓库（R22）；第三方仓库、外部账号与对外投稿先问再做。

## 二、路由表

### 2.1 按改动目标找位置

代码改动的主入口都在 `lib/client.js`；推送/发版流程在 `docs/release.md`。「连带」是要一起看的东西，「断言」是必须仍然通过的那一组。

| 要改的东西 | 主入口（行号锚点） | 连带 | 断言 |
| --- | --- | --- | --- |
| 浮层菜单 / 评论框 / 提交 | `ensureBar` 4670、`renderMenu` 4702、`renderComment` 4752、`commit` 5059、`close` 5010、`toast` 5037、`quotableSession`（宿主准入）、`focusComposerAtEnd` | `STYLE_TEXT` 546、`applyTheme` 4629、`position` 4840 | capsule「where the selection menu sits」「comment box」「宿主准入」「插入后的光标落点与 IME 组合保护」 |
| 官方划词浮层合并 | `HostQuoteBar`、`apply` 的 `conversation.chat.text-interaction` 注册、`mergeOfficialBar` / `mergeOfficialBarFor` / `hostQuoteInteractionAvailable` / `mergedSlotReady` | key `quote` + `priority:-1`、官方 slot 的 `readText/dismiss/clearSelection/inputActions`、`STYLE_TEXT` 的 `.dshq-hostbar`、`mergeOfficialBar` 配置 | capsule「merged host surface」段 |
| 选区识别（正文/预览/终端/diff/代码块） | `readSelection` 1198；`previewPathOf` 1095、`diffPathOf` 1129、`chatCodeBlockOf` 1072 | `PREVIEW_SELECTORS` 403、`closestAny`、`TERMINAL_SELECTOR` 404、`DIFF_SELECTORS` 411 | capsule「code quotes」「diff selection」 |
| 芯片插入（原生 → 事件 → 文本兜底） | `ensureSource` 1844、`insertionFace` 1923、`insertChip` 1972 | `chipRef` 1751、`chipLabel` 1759、`SOURCE_NAME` 453 | check「reference source」、capsule 的芯片插入段 |
| 线格式（写入 / 回读） | `quoteBlock` 1578、`splitQuoteRuns` 1626 | `QUOTE_MARK` 316、`COMMENT_MARK` 325、`REPLY_MARK` 336、`REF_PREFIX` 353、`escapeBodyLine` 1327 | capsule「the wire line」「marker-shaped body lines」 |
| 坐标（生成 / 解码 / 落库 / 迁移） | `encodeQuoteRef` 1493、`decodeQuoteRef` 1519、`saveSource` 2836、`sourceFor` 2892 | `REF_LINE` 360、`SOURCE_KEY` 494、`migrateSources` 2774 | capsule「the same sentence from two rows」「migration」「two windows」 |
| 发送后胶囊 | `capsuleFor` 2171、`isQuoteRun` 2129、`isHostQuote` / `hostQuoteTextOf` / `splitDecodedQuote`（官方 `message-quotes` 的 `[data-quote-preview]`）、`enhance` 4157、`installCapsules` 4292、`rescanCapsules`（install / 窗口唤醒重扫） | `CAPSULE_STYLE_TEXT` 596、`onCapsuleMutations` 4214、`onCapsuleWake` | capsule 的胶囊段（多引用/重渲染/消息删除/卸载/窗口唤醒重扫、宿主解码引用/原生引用/摘要 chrome） |
| 原文高亮 + 序号 | `paintAnchors` 4007、`rangeForQuote` 3957、`quoteHighlightSupported` 3982、`clearQuoteHighlight` 3997、`clearSpentSources`（回合尾 `data-dshq-turn` 后标 `spent`）、`retractChipSource` / `restoreChipSource` / `setChipRetracted`、`capsuleJumpKeys` / `refInTranscript`（迟到的转正与发送缝隙）、`quoteTextFor` / `fullQuoteKeysOf` / `rememberQuoteText`（完整原文按 ref + 原文作键）、`sourceWordingOf` / `sourceWordingMatches`（同 ref 多句只处理目标那句）、`onVisibilityMutations`（隐藏页签/侧栏重新出现时补画） | `QUOTE_HIGHLIGHT`（`dshq-quote`）、`SOURCE_HIGHLIGHT` 4876、`ANCHOR_LIMIT` 2325、`saveSource` 的 `chip` / `spent` 标记、`promoteSource` / `dropSourceMarks`、`capsuleOnSourcePage`、`keepHighlight` 配置 | capsule「source-side highlight helpers」「草稿芯片删掉后标记收回」「回合结束收回」「胶囊已在页面时迟到的转正自愈」「多对话 / 多页签」「同一行多句草稿引用」+ `test/dom.mjs` 的 Range |
| 悬停卡片（胶囊 + 输入框芯片） | `ensurePopover`、`fillPopover`、`placePopover`、`wireChips` | `chipInfoFor`、`CHIP_LIMIT`、`quoteRowMarkdown`（卡片的「复制为 Markdown」载荷） | capsule「the hover card」「the composer chip」 |
| 跳回原文 | `jumpToSource` 3442、`searchSourceRow` 3360、`alignRow` 3283、`landRow` 3308 | `JUMP_*` 442-445、`markJumpLost` 3416 | capsule「jump」整套 |
| 草稿聚合条（`引用 ×N`） | `ensureDraftBar` 3675、`syncDraftBars` 3811、`consumeDraftChip` 3746、`removeDraftChip` 3765 | `chipSpanOf` 3707、`PERSISTED_CHIP_KEY` 2293 | capsule「draft bar」 |
| 改这条引用（追加式修订） | `startRevision` 4943、`startDraftEdit` 4978、`rememberRevision` 3031、`revisedFor` 3048 | `REVISED_KEY` 513 | capsule「改这条引用」 |
| 逐条回应徽章 | `enhanceRefNode` 4471、`flushRefBadges` 4594 | `REF_LABEL` 4377、`replyInstruction`（zh/en/ru） | capsule「逐条回应 / Quote N」 |
| 回合尾「引用提问/回答」 | `TurnTailQuote` 1045 | 槽位 `conversation.chat.turnTail`（`apply` 7417） | capsule 的回合尾段、check 的槽位断言 |
| 侧边对话（内置隐藏线程 / fork / better 三档；浮层里只有一行） | `sideChatBackend`、`hiddenSideChatRequest`、`probeBuiltinSideChat`、`startBuiltinSideThread`、`nativeSideChatRequest`、`openSideChat`、`openThreadTarget`、`openThreadTab`、`installNativeSideChatPage`、`sideChatPhase`（自营页固定聊天态，不画 hero）、`SideChatFixedView`（视图槽空态）；`sideChatService`、`mintedHiddenThread`（形状版本戳） | `SIDECHAT_BUILTIN_API`、`SIDECHAT_LABEL_PREFIX`、`SIDECHAT_TARGET_KEY`、`targetOfThread` / `threadRetainTarget`、`knownSideThreadIds`、`prefillDraft` / `prefillQuoteDraft`（芯片优先）、线程记忆、`SIDECHAT_API` | capsule「侧边对话」「原生侧聊页」、check 槽位断言 |
| 隐藏线程创建（宿主半，隐性上下文） | `lib/index.js` 的 `apply`（`ctx.inject(["webServer"])` → `handleSideChatRequest`）、`startSideChat`（创建完、定完标题就 dispose；活句柄会让宿主子代理 resume 失败）、`buildThreadSeed`（切点 → 收口回合：**空 `system/message` 头** → `session-context` 的 `user/message` → `turn/end` → descriptor；第一条 surface 节点必须是 system 头）、`transcriptOf`、`threadLabel`、`parentSelection`、`presetOf` | `package.json` 的 host 入口、R1/R2/R11/R13、`inheritedEventCount` 必须 ≤ descriptor 的 seq、客户端 `openThreadTarget` 优先自营页（内置 `subagentchat` 仅在页签未注册时兜底）、README「已知限制」的宿主契约出处 | `test/host.mjs` 全篇、真宿主探针、`verify-seed`（真构造器 + v4 关系校验器） |
| 引用清单页 | `QuoteListBody` 6328、`quoteRowElement` 6142、`readQuoteRows` 6788、`loadOlderQuotes` 6922、`openQuoteList` 7137 | `quoteTabService` 7118、`QUOTE_TAB_*` 529-531、`PANEL_STYLE_TEXT` 5858 | panel 全篇 |
| 清单导出 / 单条复制 | `quoteListMarkdown`、`quoteRowMarkdown`（单条，复制按钮的载荷）、`quoteListJson`、`downloadText` | `MARKDOWN_MIME`、`wireSourceLabel` | panel「Markdown export」「one quote, copied as Markdown」 |
| 审阅工作台（状态/标签/批量） | `quoteMetaFor` 3115、`setQuoteStatus` 3142、`markRowsResolved` 3152、`addQuoteTag` 3171 | `QUOTE_META_KEY` 516、`REVIEW_STATUSES` 3069 | panel「the review workbench」 |
| 侧边线程回流 | `loadThreadSummary` 6993、`bringThreadBack` 7006、`exportThread` 7028、`loadThreadList` 6957 | `THREAD_LIMIT` 536、`threadConclusion` 6093 | panel「side thread」 |
| 快捷键 | `registerShortcut` 7175、`registerPlaceShortcut` 7204 | `shortcutDefaults` 7171 | capsule 键位段、panel「shortcut」 |
| 配置开关 / 调试探针 | `sanitizeConfig` 249、`config` 273、`setConfig` 287、`installProbe` 7221、`failureSnapshot` 1804 | `CONFIG_KEY` 226、`CONFIG_RANGES` 243 | capsule 的配置段（默认值/清洗/落库）+ 探针段 |
| 装配与槽位注册 | `apply` 7265、`QuoteSelection` 5820、`inject` 7156 | 晚到服务用 `ctx.inject([...])`（7404）；**不要**改 bundle 的 `inject` 数组除非真加了必需服务 | check 全篇（槽位/词典/渲染 null） |
| 词条 / 插件页文案 | `zh` 54、`en` 138、`ru` 239；`locale/zh.json`、`locale/en.json`、`locale/ru.json`；`package.json` description | README 功能表与首屏 | check「dictionaries」「locale metadata」 |
| 清单与打包契约 | `package.json`（`files` / `exports` / `dsh` / `icon` / `engines`）、`cordis.patch.yml`、`icon.svg` | `docs/design.md`「声明（package.json）」 | check「manifest」「bundle patch」「exports」「icon」 |
| 推送 / 发版流程 | `docs/release.md`（`link` / `stable`、推送通道、发布运维） | 工作区根 `promote.ps1`、`.github/workflows/publish.yml`、该文档的**发版前六组交付自查**；分支与通道见 R20/R21 | `npm test` 839 + 远端 `main`/标签一致 + 六组自查结论 |
| 文档同步（「更新文件 / 更新文档 / 更新日志」） | §1.5 的默认文件集 | R15/R16/R17、`docs/release.md` 的 B3 | `npm test` 839 + `git show --stat HEAD` 的文件集合 |

### 2.2 按症状找位置

| 症状 | 先看哪里 | 常见真因 |
| --- | --- | --- |
| 选中文字不出浮层 | `readSelection`、`attachListeners` 5744、`refresh` 5718 | 选区不在会话正文/预览/终端/diff 里；`minChars`；该会话没注册 `inputActions` |
| 浮层出现但插入失败 | `insertionFace` → `insertChip` → `insertPayload` | `inputTriggers` 或 `conversation` 不可见（退回纯文本引用块）；芯片写入被宿主拒绝 |
| 引用后回车变换行 / 消息发不出去 | `focusComposerAtEnd`、`renderComment` 的 Enter 分支 | 原生光标落在编辑器根节点边界（最后一个段落之外）+ 在 `keydown` 里同步移动焦点，输入法组合状态粘到编辑器上；宿主把回车当成仍在组合中的 IME 按键，既不提交也不 `preventDefault`，浏览器就插了换行。发送按钮仍可用 |
| 插入/删除/侧聊失败，说不清停在哪 | `probe().lastFailure`（`failureSnapshot` 1804） | `stage` 只有 source / insert / remove / sidechat；`detail` 是那一环的原因，不记正文 |
| 胶囊不出现 / 出现两颗 | `isQuoteRun`、`enhance`、`onCapsuleMutations`、`capsuleFor` | 宿主改了消息 DOM 形状；文本没变却重建；`run` 账本没对上 |
| 官方「引用文本」的引用被二次包装 / 出现重复胶囊 | `isHostQuote`、`splitDecodedQuote`、`enhance` | DSH 0.2.2 `message-quotes` 把 blockquote 解码进 `[data-quote-preview]`；只替换带 `❝` 的，原生引用必须原样留给宿主 |
| 合并官方浮层后动作不出现 / 又出现两条 | `HostQuoteBar`、`apply` 的注册、`mergeOfficialBar`、`hostQuoteInteractionAvailable`、`mergedSlotReady` | 宿主没有 `conversation.chat.text-interaction`（或没接受 key `quote`/`priority:-1`）时回退自己的浮条；`uiConversation.interactions.getSnapshot()` 里 `quote` 不在第一个时不该让位（dispatch 是 first-open-wins）；组件抛错宿主会退回官方条目 |
| 胶囊重复或消息删了还在 | `collectRuns`、`dropCapsule` | React 复用了 run 节点，账本按 `Map<run, …>` 记 |
| 跳不回去 | `coordinateOf`、`sourceFor`、`rowFor`、`walkForRow` | 坐标没进消息文本；行被虚拟列表藏着；跨消息选出的引用**故意没有坐标**（见 `readSelection`），不是 bug |
| 高亮只亮前 120 字 | `rangeForQuote`、`fullQuoteByRef` | 胶囊还没渲染，手里只有身份键 |
| 高亮滚动时落后 / 漂移 | `quoteHighlightSupported`、`paintAnchors`、`scheduleAnchors` | 走了浮层兜底（宿主没有 `CSS.highlights`）；若 API 在还漂，检查是否被 `clearQuoteHighlight` 后没有再 set |
| 切回另一个对话 / 页签后原文高亮与序号消失 | `onVisibilityMutations`、`scheduleAnchors`、`paintAnchors` | 转写被 `hidden` / `aria-hidden` 遮住时没有 childList 变更；旧版只在滚动或消息变化时重画 |
| 同一行选了多句草稿引用，只剩最后一句高亮 | `quoteTextFor` / `fullQuoteKeysOf` / `rememberQuoteText`、`paintAnchors` | 多句共用一个 ref；完整原文只按 ref 作键，最后一句覆盖前几句，重画时都拿最后一句去 `rangeForQuote` |
| 同一行的多句引用发/删一句，别句的 `chip` / `draft` 也被清 | `sourceWordingOf` / `sourceWordingMatches`、`dropSourceMarks`、`promoteSource`、`setChipRetracted` | 只按 ref 匹配；ref 相同不代表是同一句，匹配必须带上原文 |
| 删掉草稿芯片后原文高亮还在 / 第二条引用没有高亮（或芯片还在却提前灭了） | `syncDraftBars` 的 `cardChips` 比对、`retractChipSource` / `restoreChipSource`、`saveSource` 的 `chip` 标记、`paintAnchors` 里「draft + 胶囊已在页面」的迟到转正、`refInTranscript` | 坐标没带 `chip`（不是芯片路径写的）；芯片节点没被 `data-dshq-chip` 认出（与聚合条同一个前提）；整条输入框离页（切会话）按设计不算删除；页面上已有胶囊时按设计保留；**第二条没有高亮**多半是坐标卡在 `draft`（收回跑在转正之后），下一次重画看到胶囊就会自愈，仍不亮时先查胶囊在不在 DOM 里 |
| 草稿条删不掉 | `consumeDraftChip`、`chipSpanOf`、`health().token` | 宿主没有 `consumeToken`，或两条同标签芯片无法区分 → 退化为聚焦 + 退格 |
| 清单页打不开 / 空白 | `quoteTabService`、`apply` 里的 `ctx.inject([...])`、`readQuoteRows` | 右侧栏服务晚到（别改回 eager 注册）；`hasMore` 分页没点「加载更早的消息」 |
| 清单里少了旧引用 | `readQuoteRows` + `mergeIndexedQuotes`、`QUOTE_INDEX_KEY` | 上下文压缩裁掉了消息；本机索引没覆盖到 |
| 模型看不懂引用 | `codec.serialize` → `quoteBlock` | 路径/行号被 `sanitizePath` 挡掉；`※` 开头的正文被转义，模型读到反斜杠 |
| 侧边对话整项消失 | `sideChatAvailable`、`sideChatBackend`、`builtinSideChatState`、`nativeSideChatAvailable` | 探针失败且 fork / better 也不可用（设计如此，不报错） |
| 侧边对话开了但没草稿 | `prefillDraft`、`writeDraft`、`displayedThreadId` | 子会话外壳还没挂载（200ms 轮询）；隐藏线程用自营 `quote-sidechat` 页，外壳可能晚于 5 秒；外壳版本没有 `setDraft` |
| 隐藏线程创建失败 / 显示成普通 fork | 宿主半 `apply`、`startSideChat`、`probeBuiltinSideChat`、`probe().sideChatBuiltin` | `webServer` / `agents` / `connection` 没就绪；父会话不在线（409）；`agents.create` 拒绝；客户端按设计退回 fork |
| 侧聊显示「历史加载失败：subagent descriptor is unavailable」 | 宿主半 `buildThreadSeed` 的继承切点与 `inheritedEventCount`；客户端 `mintedHiddenThread`（形状版本戳）/ `hiddenThreadReadable` | descriptor 的 `seq` 落在 `inheritedEventCount` 之前（没标 `session/end-seed{inherited:true}`，或标记被补在末尾）；这类子会话永远读不出来，客户端下一次点会丢弃它并新建。**别用 `sessions.retain` 判断这类线程**：retain 对坏线程照样成功，只有历史 RPC 会拒 |
| 线程在 better-sidebar 与我们的清单里重复 | `SIDECHAT_LABEL_PREFIX`、`knownSideThreadIds`、`targetOfThread` | 两边共享 `Side: ` 持久约定，这是有意为之；不是两套数据互相覆盖 |
| 非中文界面混中文 | `zh`/`en`/`ru` 词典成对检查、`translateFor` 2119 | 只加了一边；导出函数里写死中文 |
| `npm test` 挂了 | 先看是哪一套：check / capsule / panel | 新增 DOM API 没垫片；新增词条没进三份字典；manifest 字段动了 |
| 推 main / 发版 / 标签或 publish CI 失败 | `docs/release.md`、工作区根 `promote.ps1`、`.github/workflows/publish.yml` | 版本未 bump、标签已存在、未跟踪工作稿阻塞、git 与 REST 混用、CHANGELOG 小节缺失 |

### 2.3 文件地图

| 文件 | 作用 |
| --- | --- |
| `lib/client.js`（≈9.7k 行） | 客户端全部功能。顺序：locale → 配置 → 常量（线格式/选择器/存储键）→ 选区读取 → 线格式 → 芯片插入 → 胶囊/卡片 → 坐标表 → 高亮 → 草稿条 → 侧聊 → 清单页 → 快捷键 → `apply` |
| `lib/index.js`（≈0.6k 行） | host 半，只做隐藏侧聊线程：`/ui-quote/api/sidechat.start` 路由（同源围栏）、隐性上下文种子（切点 → `session-context` 消息 → descriptor）、`agents.create`、标题固定与卸载清理。不要再往这里加别的功能 |
| `cordis.patch.yml` | 组合包层补丁，插入 `ui-quote` loader 条目 |
| `package.json` | 清单（`dsh.bundle.patch` / `dsh.client.platform` / 四个 `exports` / `icon` / `engines.dsh`）+ `files` 白名单 + 测试脚本 |
| `icon.svg` | 插件页卡片图标（相对路径、≤ 256 KiB、realpath 必须留在包内） |
| `locale/*.json` | 插件页卡片文案（zh / en / ru）；`en.json` 是扫描锚点 |
| `test/check.mjs` | 12 组：manifest、导出、图标、词典、槽位注册、`codec.serialize`、无强制 peer、截图被 README 引用 |
| `test/capsule.mjs` | 600 组：输入框 → 发送后（线格式、胶囊、卡片、跳回、复制为 Markdown、高亮、草稿条、隐藏侧聊 / fork / better（含侧聊草稿的芯片注入）、宿主准入、官方 surface 摘要 chrome、官方浮层合并、徽章、diff、插入后的光标落点与 IME 组合保护） |
| `test/panel.mjs` | 176 组：清单页（解析、搜索、导出、单条复制 Markdown、读取、注册、审阅、JSON、本机索引、线程回流、底部 Star 链接） |
| `test/host.mjs` | 51 组：宿主半（标签 / 隐性上下文种子（收口回合 + 空 system 头）/ 截断超长单条消息 / 空日志兜底 / 切点与 descriptor 顺序 / `agents.create` 参数 / 探针 / 围栏 / 路由注册与卸载） |
| `test/dom.mjs` | 最小 DOM / MutationObserver / Range / localStorage 垫片；新 API 先补这里 |
| `test/capsule.html` | 真浏览器版（51 项），`file://` 打开，结果写进标题与 `#probe-out` |
| `docs/screenshots/*` | README 用的四张截图 + 24 秒轮播 GIF（静态合成） |
| `docs/design.md`、`docs/testing.md`、`docs/release.md`、`docs/README.en.md` | 根 README 之外的深度内容：设计原理与同类对照、自检细节、开发与发布/推送通道、英文版 |
| `docs/distribution.md`、`submission/*.yml` | 市场提交材料；投稿是人工动作，需要仓库所有者账号 |
| 各目录 `README.md` | 目录职责与约定（`lib` / `locale` / `test` / `docs` / `docs/screenshots` / `submission` / `.github` / `.github/workflows`）；新增目录必须配一份 |
