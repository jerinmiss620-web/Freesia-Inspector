# Freesia 诊断侠 · Freesia Inspector v0.9.9-forensics.4

**TT 实机测试版**：用于后续 TT 2.4 / iOS 26.2 设备验证，不宣称已正式适配。桌面缺失 API 和移动视口模拟不等于真实 iPhone 验收。

酒馆运行环境诊断与异常追踪工具。

本版完善 RP 中断前证据、可安全观测的导航与页面重写调用，并加入悬浮球自由拖动。保留主题诊断、CSS / DOM、图片资源、性能测试、操作录制、来源追踪和历史对照，保留独立 RP 异常追踪。所有持续采样默认关闭，报告本地生成。

## 安装

1. 备份原扩展，停用重复助手版或旧副本。
2. 原生 ZIP 解压后直接得到 `manifest.json`、`index.js`、`README.md`、`THIRD-PARTY-LICENSES.txt`，没有外层目录，可直接放入 Git 仓库根目录；安装时将这四个文件覆盖原扩展目录。不要新建第二个扩展。入口文件为仓库根目录的 `index.js`。
3. 刷新，从扩展菜单打开 **Freesia 诊断侠**。底栏小花快捷键可自选，默认关闭。

保留 `/theme-inspector`，宿主需提供原项目验证的 SlashCommandParser / SlashCommand 接口；不可注册时仍可使用原生菜单。酒馆助手版与原生扩展版只启用一个；本发行包仅包含原生扩展。

内部 `ThemeInspector`、`stti.settings.v1`、`__ST_THEME_INSPECTOR__`、`data-stti-host`、CSS 类、DOM ID、存储键、事件标识继续兼容。本轮交付安装包，未覆盖生产扩展、TLE Core 或 TT 源码。

## 操作位置

| 标签页 | 操作 |
| --- | --- |
| 总览 | 检查当前主题与界面：原 diagnose()，先调查已发生改动再扫描 |
| 运行诊断 | 独立 RP 追踪；10/30/60秒短时性能检测；高级区域保留限时操作录制、持续性能监控 |
| 部件检查 | 选取页面部件、按选择器查找、扫描并观察界面变化（30秒） |
| 图片资源 | 检查图片资源、HEAD 体积读取、用户主动选择的有界下载读取 |
| CSS / DOM | CSS统计、覆盖证据、选中部件的结构与规则检查 |
| 报告与基线 | 分析已发生的改动、保存当前基线、重新检查并比较、导出主题诊断报告、历史报告管理 |

30秒观察仍调用 completeDiagnosis()：调查、初始扫描、DOM观察与原有来源追踪、结束扫描比较；没有改成普通扫描。高级入口可单独观察变化。原完整来源追踪仅在用户主动进入对应功能时运行；独立的RP活动实验见文末。

顶部“停止全部采集”停止 RP、DOM观察、来源追踪、性能测试、操作录制及资源读取，已有结果保留。Ctrl+Alt+Q 紧急停止并关闭。“结束采样”只停止 RP。关闭面板不会停止 RP。

## RP 使用与采集边界

推荐流程：**开始 RP 异常追踪 → 最小化诊断侠 → 正常 RP → 异常发生后重新打开诊断侠 → 复制恢复报告**。TLE 状态自动只读检测，设备信息可选填。最小化期间继续采集。状态每10秒或关键事件更新：时长、RP次数、上次保存时间、异常信号。无额外逐秒刷新计时器。

使用已核对 ST 1.19.0 / TT 2.4.0 的原生事件签名：GENERATION_STARTED(type, options, dryRun) 仅建立待确认事件，随后 GENERATE_AFTER_DATA(data, false) 才确认非 Dry Run 的 normal / swipe / regenerate / continue 流程；GENERATION_STOPPED 与 GENERATION_ENDED 分别记录主动停止和流程结束。普通翻页不计数，不排除真正的 swipe 生成；缺少参数、后续事件或未知生成类型保留未确认记录，不计入 RP 或缺失结束。只读取类型及 dryRun 布尔值，不访问 options / data 内容。确认的是请求准备流程，不证明服务端已收到请求或生成成功。

必要信号只有页面生命周期、导航类型、JS错误类型及直接来源、未处理拒绝、支持时的 Long Task / Long Animation Frame、10秒级心跳的明显定时器延迟。最多两个 PerformanceObserver。无已验证可靠低成本内存接口，标记 unavailable。

活动调查开关关闭时，RP 不启动原 Timeline、性能采样器、DOM监测器或来源追踪器，仅在启动时读取已有扩展管理条目的标识，不扫描 CSSOM/图片/第三方源码，不做 RAF、逐token记录或 fetch/XHR 包装；会话内仅为可安全包装的 History、Document 与根节点移除/替换入口安装有限钩子，逐接口报告覆盖范围。结束时移除本次监听、观察器、定时器及会话锁。

## 保存与恢复

- 专用 IndexedDB `freesia-rp-trace-v1`，独立诊断会话 ID、页面实例 ID。
- 最近5分钟、最多300条事件、每会话128KiB，数据库最多6个会话；最旧会话可能淘汰。
- 约10秒保存一次心跳；生成边界、页面生命周期及时保存。异常风暴合并写入，重复性能信号最多约10秒写一次。
- 重新打开后提示“发现上次未正常结束的采样记录”，可查看、导出、清除；不自动重新开始 RP。
- 支持 Web Locks 时，无轮询会话锁排除仍在运行的其他页面，并允许标签页标识丢失后恢复。无法验证会话锁时，以只读待核实记录显示，允许查看、复制和导出；不认定中断、不确认或删除可能仍在活动的会话。标签页标识可被复制，不能单独作为归属证据。
- 恢复记录首次出现时，额外观察最多15秒的可见性和页面状态，然后清理监听；不重新启动 RP。
- 正常停止不作为异常恢复；最近正常停止记录在同一标签页重载后仍可导出。导出或清除后不再恢复。
- IndexedDB 被拒绝、超时或写入失败时明确提示只能内存采样。系统清理存储、未提交的末次写入可能造成证据缺失。

## RP 报告与隐私

一个“导出 RP 异常报告”按钮生成 `Freesia-RP-Incident-日期时间.json`，类型 `freesia-rp-incident-v1`。当前采样需先结束；已有恢复记录可在新采样期间单独导出。

默认最多20KiB：最近60秒关键时间线、恢复后最初15秒页面状态，合计最多40条事件；最多5组错误、5个来源候选、5项LoAF脚本活动，长任务按10秒时间段聚合。额外保留最近3次已确认 RP 的开始、结束、时长及结束状态，即使生成超过60秒或5分钟也不会丢失该摘要；与时间线去重，不重复输出 latestGeneration。省略、丢弃数量明确列出。不会附加旧主题报告或完整 Timeline。

宿主识别优先读取 TT 公开标识 `window.__TAURITAVERN__` 和 `window.__TAURITAVERN_HOST__`；平台类型优先使用后者的 `platform` / `kind`。缺少 TT 标识时保留通用 Tauri、SillyTavern 兼容宿主和普通浏览器回退。平台 UA 仅作类型线索，不读取或推断 iOS UA 版本；真实系统版本和设备型号无法验证时保持 unavailable，手填值单独标注 user-provided。真实 TT native IPC 可用时，启动追踪仅调用一次 get_client_version、get_tauritavern_settings、get_extensions，提取发行版本、修订号、高清头像开关与扩展名称；不调用 Web Host HTTP 回退。没有已验证的独立构建号则保持 unavailable。API 状态按实际启用情况记录，JS Heap 不进行采样。

未启用活动调查时，导航及错误证据也会尝试读取已有来源元数据；启用活动调查后追加执行责任、创建者/注入者和识别限制。错误位置和LoAF脚本活动是直接观察，不证明导致黑屏；长任务和定时器延迟不提供脚本因果。TLE 使用运行实例及 modules.list / moduleLoader.getStatus / moduleLoader.list 自动只读检测；缺失字段显示 unavailable，读取失败保留原因。

RP 不记录聊天、思维链、提示词、角色卡、世界书、输入值、密码、凭证、Cookie、DOM正文、图片内容、完整存储或URL查询参数。错误消息与堆栈正文不保存；脚本URL去凭证、查询、片段并对路径作有界脱敏。所有报告本地生成，不上传。

启动追踪时保存紧凑 configuration 快照，恢复时不读取重启后的当前配置。完整预设名称优先使用 TavernHelper.getLoadedPresetName()，回退原生预设管理器；不从名称猜测预设版本。模型、流式及上下文等字段标注为当前配置，不等同于实际请求采用的配置。仅在确认生成时检查预设、API、模型和流式是否变化，最多保留3条变化；心跳不重复读取环境清单。

扩展清单使用 TT 原生发现结果或已渲染的原生管理元数据；ST 后者可能不完整，coverage 明确标注 partial/unavailable。助手脚本只提取名称和开关，不访问源码；启用项、文件夹和作用域开关分开记录，角色脚本作用域总开关缺少可验证的公开元数据接口时为 unavailable。正则只计数，不保存名称、表达式或替换正文；预设作用域按已核对的助手4.x接口读取。预设版本、真实设备/系统版本、实际请求配置等取不到时均不猜测。清单超出预算先省略停用项，报告记录省略项及数量；完整预设名称极端超限时整项标明省略，不截取成另一个名称。

查看报告可检查名称，勾选“隐藏报告中的名称与手填设备信息”同时作用于复制和导出，原快照不变。正式报告标题右侧提供复制按钮，使用与对应导出一致的完整 JSON 或 Markdown；成功提示“报告已复制”，失败保留可选中的手动复制文本。复制不会清除记录或停止采样。

正常结束采样时，仍在生成的 RP 只记录停止时状态，不增加缺失结束计数。性能聚合保留起止时间、时间桶和 RP 序号；跨边界为 unknown，明确在生成外为 outside-generation。缓冲区优先保留生成、生命周期、错误与恢复关键事件，并按实际淘汰记录分类计数；旧记录无法追溯的分类归 other，关键事件历史数量保持未知。

## 原功能与开销

startupLight、keepLightOnClose 默认关闭，保留已有用户设置。原“轻量预监控”改称“持续性能监控”，明确其逐帧RAF、500ms心跳、事件监听和多类 PerformanceObserver 开销；与 RP 完全独立。

限时录制保留主题切换、聊天进入/退出、滚动、交互和资源场景，可主动附加来源追踪，保留 DevTools trace 导入。短时测试仅评价所测窗口，不将FPS、CSS数量或定时器延迟解释成根因。

图片检查保持独立，HEAD不自动下载图片，未知大小保持未知；主动下载每张5MB、本次50MB。CSS统计、覆盖机制、有限DOM样本、节点迁移、图案绘制证据、事后调查、来源关联和独立隔离报告导入沿用原实现。主题基线保留原存储；历史报告仍为最多6份内存记录。

## 发行内容与验证

本 native-extension 发行包及对应发行仓库是可直接安装的构建产物，不是完整源码包，也不包含源码工程、构建脚本或测试夹具；不要在本发行仓库中运行 npm 构建命令。仓库根目录包含 `manifest.json`、`index.js`、`README.md`、`THIRD-PARTY-LICENSES.txt`。

发行前在开发工作区执行针对性宿主识别测试、TT 模拟检查和原有 RP 回归，并核对包内代码哈希。测试使用桌面 Chrome、合成宿主标识/事件、真实 IndexedDB 与页面刷新；移动检查仅为视口模拟。相关测试记录留存在开发工作区，不作为本发行仓库中的文件引用。

自身开销记录采集成本、数据库事务墙钟时间与丢弃量；开发验证另外做相同负载的开关对照及主线程/堆测量，不能换算为移动设备保证。

本版本修正基于用户的真实 iPhone / iOS 26.2 / TT 2.4 反馈；本轮开发验证为桌面模拟，尚未完成新版实机验收。页面JS无法确认WebView内容进程终止、系统OOM或GPU原因；后台暂停和心跳断续不会认定为OOM，pagehide也不能证明或排除崩溃。桌面模拟刷新/中断不等于已验证iOS进程终止。

回退：停止采集并停用新版，用升级前备份覆盖原 ThemeInspector 目录中的四个文件，再刷新。旧内部标识、基线与设置格式保留；新版RP专用库不被旧版使用。不要同时启用两份。

## RP 责任取证（forensics.2）

以 0.9.9-forensics.1 为基线升级。活动调查仍默认关闭。启用后支持来源与执行责任、动态注入创建者/注入者、异常安全栈、被动存储失败、观察器连续触发链、分 RP 阶段报告。报告界面包含责任表和可展开异常时间线。

- 来源缓存为 64 项 LRU；缓存淘汰不改变已知 URL 的确定性身份，活跃任务保留来源引用。TLE/Helper 的显式映射独立于临时 URL 缓存。宿主扩展名称和版本来自 manifest。Helper 通过脚本树 ID 对齐运行 iframe，脚本版本与管理器版本分列。
- TLE 在初始化、开始采样和生成报告时读取公开运行实例，无轮询，不调用生命周期或设置写入接口。不改 Bootstrap 1.0.6。模块只有提供明确 sourceURL/url 元数据时才能与执行源关联；缺少映射时保留真实模块清单和证据缺口，不按 ID 猜测作者。
- Blob 的创建者、注入者与作者分离。没有作者元数据时，不把创建者升级为作者。Promise.then/eval/Function 不改写。
- 新建目标的监听器可计时，保留 once/passive/capture/signal、对象回调、返回/抛错和原回调 remove 身份。诊断前已存在的目标只记录注册/移除，避免原生去重失效。停止后仍存活的包装监听器保留不采集数据的身份转接，直到其生命周期结束。
- 存储只观察 setItem 异常以及 IndexedDB 请求/事务失败，不读取键、值、数据库名、存档内容，不写探测数据。异常关联失败操作，不据此认定 RP 中断原因。
- 普通执行/DOM 活动按来源、操作、RP 和 5 秒窗口聚合；保留代表与最慢样本。关键异常独立聚合，普通活动不能挤掉最后一条执行样本。事件环仍 384 条 / 40 KiB，活动快照目标 64 KiB，会话 128 KiB，数据库六会话。达到边界时明确记录省略，不保证无限历史。
- DOM 的首个操作栈与后续执行上下文样本分开标注；后续嵌套调用者未独立采样时不声称直接作者。回调累计耗时对应注册责任、含嵌套执行，不是独占 CPU 时间。

验收与性能证据见源码包 docs。桌面浏览器合成 RP 对照不等于 TT/iOS 实机验收。极短微任务负载的相对开销仍高于 5%；不能据合成渲染结果保证全部负载。宿主未提供的 WebContent/OOM 原因、既有异步任务、缓存原生入口及不可访问 Realm 均明确列为限制。

## TLE 异步自动检测修复（forensics.3）

无需手动选择 TLE 状态。初始化、开始 RP 采样及生成报告时只读检测一次；`RPTrace.report()` 现在返回 Promise，界面查看和导出均等待完成，复制使用已完成的报告。并发报告共享正在进行的读取，心跳不读取模块清单。历史记录保留采样时的 TLE 快照，当前读取放在 `runtime.tleAtReport`；若两者相同，后者明确引用 `runtime.tle`，避免重复存储模块清单。

- Core：`window.__TAVERN_LAYOUT_ENGINE_V02__` 的 `version / ready / moduleApiVersion`。
- Kernel Inventory：`modules.list()` 的同步快照，保留 `id / name / version / apiVersion / parentId / dependencies / permissions / settingsSchemaVersion / enabledByDefault / status / error / startedAt`。
- Loader Inventory：等待 `moduleLoader.list()` 的 Promise，同时兼容同步数组。保留 `id / name / version / availableVersion / status / installed / enabled / lastKnownGoodVersion / previousVersion / pendingVersion / error`。仅按 ID 与 Kernel 关联，实际数组数量和两边独有 ID 分开记录。
- Module Loader 状态：`getStatus()` 仅映射 `channel / started / destroyed / persistentCache / manifestLoaded / moduleCount / lastError`，不再读取臆测的 version、manifestVersion 或嵌套 manifest。状态中的 moduleCount 与清单实际长度分别保留。
- Bootstrap / Remote Loader：只读已存在的 `__TLE_REMOTE_BOOTSTRAP_V1__`、`__TLE_REMOTE_LOADER_STABLE_V1__`、`__TLE_REMOTE_LOADER_TEST_V1__` 运行对象。没有运行实例不代表未安装。不修改永久 Bootstrap 1.0.6。
- Promise 默认最多等待 1000 ms；成功后立即清除一次性超时计时器，无轮询、额外事件监听、Observer 或 RAF。超时不能取消宿主工作；后续用户操作复用尚未结束的读取，避免叠加请求。同步宿主函数阻塞无法被 JS 超时器打断。
- 每个接口记录是否存在、调用成功、返回/解析类型、timeout、异常类型及完整性。接口缺失、类型错误、异常、超时和明确 false 分开表达；保留其他成功读取结果。`complete` 描述接口和清单采集是否完整，字段缺失另见 `fieldIssues`。清单有界保留并明确计数省略，错误正文不导出，避免泄漏 URL 或配置。

本修复不新增网络请求、Manifest 刷新、生命周期调用或配置写入，也不改变责任取证采样语义。测试命令：`node tests/tle-runtime.mjs`；其他 RP 回归与功能回归沿用原测试。自动化基于用户已核对的接口契约；没有真实 iPhone + TT 2.4 实机验收，不宣称移动端验收通过。

## RP 中断取证与悬浮球拖动（forensics.4）

以 forensics.3 为基线。报告首先展示中断分类、最后生成状态和故障前15秒关键事件。History、document.open/write/writeln/close、根节点移除/替换的调用记录包含来源、版本、调用位置、调用前后状态和原生返回/抛错结果；捕获调用不代表已经证明它造成黑屏。Chrome 的 Location 方法不可配置，本版如实标记 unavailable，绝不强制覆盖。

页面实例重新创建与原生 WebView 重建分别标注。只有浏览器恢复页的 navigation entry 才确认 reload；无原生证据时，WKWebView 终止和 OOM 始终 unconfirmed。活动聊天从存在到不存在只是返回首页候选。通过旧会话锁与 IndexedDB 恢复已提交证据；后台暂停、正常结束和生成中手动停止不认定崩溃。

普通 DOM 操作在已知异步任务内沿用注册上下文，不重新逐次抓栈；上下文之外每秒最多4次抽样，开始新会话重置抽样额度。DOM 突增、异常和导航另保留关键调用位置。嵌套调用作者与注册责任严格区分，未抽样操作不借用其他脚本身份。保持既有容量边界和批量保存。

小花支持鼠标和触摸拖动，6像素阈值区分点击；结束拖动仅写入一次位置，取消不写入。刷新恢复，视口或方向变化修正边界，并避让公开的酒馆输入/发送/菜单区域。只读取少量固定锚点，不扫描正文、不轮询；自定义控件或无空闲空间时不能保证完全避让。位置存储失败时仍可在当前页面移动。触摸已用 Chrome 实际触摸事件仿真验证，尚未完成真实 iPhone/iPad + TT 2.4 验收。

完整修改清单、性能实测及限制见 `docs/Freesia-v0.9.9-forensics.4.md`；原始测试数据在 `docs/evidence-v0.9.9-forensics.4/`。
