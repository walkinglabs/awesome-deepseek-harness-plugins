# Awesome DeepSeek Harness Plugins [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | 简体中文

> 面向 [DeepSeek Harness（DSH）](https://github.com/deepseek-ai/deepseek-harness) 的插件、插件起步项目、工具与一手资料精选索引。

DeepSeek Harness 是 DeepSeek AI 开源的插件优先 Agent Harness：模型、工具、技能、会话、沙箱、文件系统、循环、编排和界面都可以作为插件组合。完整英文目录见 [README.md](README.md)；两个入口维护同一套严格收录标准。

> **开发者预览版**：DSH 迭代很快，可能出现破坏性变更。本仓库是独立社区整理，不代表 DeepSeek AI 或 walkinglabs 的背书。安装第三方插件前请审查源码，并固定 DSH 版本或 commit。

```mermaid
flowchart LR
  User["开发者 / 用户"] --> Web["DSH Web UI 或 CLI"]
  Web --> Runtime["DeepSeek Harness 运行时"]
  Runtime --> Agent["Agent Loop"]
  Agent --> Model["模型提供方"]
  Agent --> Tools["工具与技能"]
  Runtime -. 装载 .-> Plugins["插件"]
  Plugins --> Tools
  Plugins --> UI["Web UI 扩展"]
  Plugins --> State["会话、设置与服务"]

  classDef core fill:#0b65c2,color:#fff,stroke:#084c94;
  classDef plugin fill:#e6f4ff,color:#083b66,stroke:#4fa3e3;
  class Runtime,Agent core;
  class Plugins,UI,State plugin;
```

## 快速教程：安装 DSH 并写出第一个插件

### 1. 安装并运行 DeepSeek Harness

先安装当前版本的 [Node.js](https://nodejs.org/)，然后执行：

```sh
npx @deepseek-ai/dsh web
```

打开 `http://127.0.0.1:3080`。在 **Settings → Models** 中填写 DeepSeek API Key；再选择一个工作区，即可开始会话。更多步骤见官方 [Web UI 使用指南](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/index.md)。

### 2. 从源码创建最小插件

当前官方插件开发流程需要先获得 DSH 源码：

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
mkdir -p scratch-plugin/src
```

创建 `scratch-plugin/src/hello-plugin.ts`：

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello-plugin'

export function apply(ctx: Context) {
  console.log('[hello-plugin] loaded')
}
```

再创建 `scratch-plugin/cordis.yml`。把下方路径替换成在 DSH 源码目录执行 `pwd` 后得到的绝对路径：

```yaml
- insert:
    - id: hello
      name: '/absolute/path/to/deepseek-harness/scratch-plugin/src/hello-plugin.ts'
```

使用这个 overlay 启动：

```sh
pnpm dsh web --patch ./scratch-plugin/cordis.yml
```

DSH 启动后，终端应显示 `[hello-plugin] loaded`。这就是最小的 DSH 插件：导出 `apply(ctx)`，并通过 Cordis 上下文注册能力。若要添加 Agent 可调用的工具，请声明 `export const inject = ['tools']`，再通过官方 DSH 工具 API 注册。完整且随版本更新的写法请查看官方[第一个插件教程](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/index.md)和 [Tool 插件教程](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/tool.md)。

### 3. 插件机制如何工作

```mermaid
flowchart TD
  Overlay["cordis.yml overlay"] -->|装载| Module["插件模块"]
  Module --> Contract["name · inject · apply(ctx, config)"]
  Contract --> Inject["inject：等待所需服务就绪"]
  Contract --> Config["Config schema：校验配置并填充默认值"]
  Contract --> Apply["apply：注册能力"]
  Apply --> Capabilities["工具 · 命令 · 事件 · UI · 服务"]
  Capabilities --> Runtime["Cordis / DSH 运行时"]
  Runtime --> Effects["生命周期管理的 effect"]
  Effects --> Cleanup["卸载或 HMR：自动清理旧注册"]
```

DSH 基于 **Cordis**，后者是一个运行时组合框架。插件不只是一个 npm 依赖包，而是 DSH 会装载到运行中上下文的模块。它声明 `name`，可选声明 `inject` 依赖（例如 `['tools']`），并导出 `apply(ctx, config)`。Cordis 会等待 `inject` 所需服务准备完成，校验导出的 `Config` schema 并填充默认值，然后调用 `apply`。

在 `apply` 内，插件可以注册供 Agent 调用的工具、供人使用的命令、设置 schema、事件监听器、Web UI 组件，或提供给其他插件的服务。这些注册是由生命周期管理的 effect：配置修改触发热替换，或插件卸载时，Cordis 会自动移除旧注册。只有当插件自行持有需要显式释放的资源（如定时器、网络连接）时，才使用 `ctx.effect()` 返回清理函数。详见官方[配置指南](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/config.md)、[服务指南](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/framework/service.md)及[能力接缝说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/capability-seams.md)。

### 4. 设计与创意工具 / Design & Creative Tools

DSH 的设计类插件可将 Agent 的规划和工具调用连接到视觉理解、设计画布、界面生成与图像工作流。与其他条目一样，安装前请审查源码和所需权限。

```mermaid
flowchart LR
  Brief["设计需求\n或源码修改"] --> Agent["DSH Agent"]
  Agent --> Vision["视觉理解\n图片 · OCR · UI 定位"]
  Agent --> Canvas["设计画布\n预览 · 编辑 · 检查"]
  Agent --> GenUI["生成式 UI\n组件 · 图表 · 表单"]
  Vision --> Feedback["结构化视觉反馈"]
  Canvas --> Feedback
  GenUI --> Feedback
  Feedback --> Agent
  Agent --> Output["更新后的设计、代码或产物"]
```

- [dsh-comfy-chat](https://github.com/DumiFlex/dsh-comfy-chat) - 通过本地 ComfyUI 在对话中生成、放大和编辑图片。早期版本。声明兼容 DSH `>=0.2.2-rc.5 <0.5.0-0`。 / Generates, upscales and edits images in the chat with a local ComfyUI.
- [dsh-design-board](https://github.com/Antares422/dsh-design-board/tree/e3f466759377b3c515b4badf034aaff29937065b) - 右侧栏交互式设计画布，支持多份 HTML 原型并排对比、点选/框选 DOM 元素与批注回传、深浅主题切换、PNG/PDF/HTML 导出及 165 套内置设计体系预设，兼容 DSH `>=0.2.0-0 <0.3.0`。请使用所链接的源码，其中包含 npm 0.2.2 尚未加入的路由鉴权修复。 / Right-sidebar interactive design canvas with side-by-side HTML prototypes, visual DOM element picking/annotations, and 165 built-in design system presets (DSH `>=0.2.0-0 <0.3.0`).
- [dsh-openpencil](https://github.com/ZSeven-W/dsh-openpencil) - 多帧预览、交互式画布与受管理编辑器工作台。 / Multi-frame previews, an interactive canvas, and managed editor workbenches.
- [dsh-genui](https://github.com/omdsh-dev/dsh-genui) - 在回复中渲染交互组件、图表、表单、Mermaid 与 3D 场景，并回传操作事件。 / Inline generated UI with an action loop.
- [dsh-web-review](https://github.com/CanglongCl/dsh-web-review) - 网页预览与元素批注反馈，帮助 Agent 改源码。 / Web preview and annotated visual feedback for source editing.
- [dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit) - 图片问答、OCR、UI 还原、定位、像素差分与视觉产物。 / Image Q&A, OCR, UI restoration, grounding, and pixel diffs.
- [dsh-ernie-image](https://github.com/omdsh-dev/dsh-ernie-image) - 以 DSH bundle patch 打包的图像生成集成。 / Image-generation integration packaged for DSH.
- [dsh-visualize](https://github.com/Nagi-ovo/dsh-visualize) - 在受限 CSP 的沙箱 iframe 中渲染行内交互 HTML 卡片，并导出到工作区。 / Inline interactive HTML cards in a sandboxed iframe with constrained CSP and workspace export.
- [dsh-image-to-path](https://github.com/cesaryike/dsh-image-to-path) - 仅同源、具备大小与图片魔数校验的粘贴/拖放上传，保存到当前会话工作区。 / Same-origin image paste/drop uploads with size and magic-byte checks, saved in the active session workspace.
- [dsh-image-gen](https://github.com/shanliuling/dsh-image-gen) - 使用 Google、OpenAI 兼容接口、Seedream、DashScope 或本地 ComfyUI 生成和编辑图片；凭据保存在 DSH 只写凭据服务中。 / Generate and edit images with Google, OpenAI-compatible, Seedream, DashScope, or local ComfyUI providers; credentials stay in DSH's write-only credential service.

### 5. 这个 Awesome 仓库收录什么

```mermaid
flowchart TB
  Discover["GitHub 发现\n（近期公开候选）"] --> Verify["DSH 源码级验证"]
  Verify -->|"清单/package + 官方 DSH 扩展接缝"| Plugin["已验证 DSH 插件"]
  Verify -->|"明确、可检查的 DSH 集成"| Resource["客户端、启动器、示例或开发资源"]
  Verify -->|"仅 topic、命名或自称"| Exclude["排除\n（不是 DSH 插件）"]
  Plugin --> List["本列表的插件分类"]
  Resource --> List
  List --> Daily["每日复核\n仅真实变更才提交"]
```

本仓库会区分“已验证 DSH 插件”与启动器、客户端、生态目录等“有用但非插件”的资源。新增条目需要的证据详见[完整收录规范](docs/INCLUSION_POLICY.md)。

### 5. 同一运行时，不同插件组合

DSH 的 profile 是插件组合，而不是分别维护的多套产品。官方基础 bundle 包含模型适配器、工具、持久化、沙箱与审批策略、设置、凭据和遥测；Web 与 headless bundle 在此基础上增加不同的入口界面；Agent preset 还能为单个会话选择不同的能力集合。

```mermaid
flowchart TB
  Base["dsh-base\n模型 · 工具 · 持久化 · 沙箱\n审批 · 设置 · 遥测"]
  Base --> WebProfile["Web profile\n浏览器应用"]
  Base --> HeadlessProfile["Headless profile\n一次性运行器"]
  Base --> Preset["Agent preset\n按会话组合能力"]
  Preset --> Loop["Agent Loop"]
  Preset --> Toolset["工具集合"]
  Preset --> Providers["LLM / 文件系统 / 子 Agent Provider"]
  Preset --> Policy["权限与沙箱策略"]
```

因此，“模式”主要是某一套插件图与策略集的选择，而不是另一套独立产品。这不保证每种组合都稳定或适合每项任务；DSH 仍处于开发者预览阶段。

### 6. 工具调用走同一条受控执行流水线

```mermaid
flowchart LR
  Call["模型产出工具调用"] --> LoggedCall["记录 tool/call"]
  LoggedCall --> Pre["tools/pre-execute\nhook · 权限 · 沙箱"]
  Pre --> Ask{"需要审批？"}
  Ask -->|已批准| Guards["不可绕过的 guard"]
  Ask -->|拒绝 / 不可用| Denied["跳过工具主体"]
  Guards --> Execute["tools/execute\n超时 · 重试 · 指标"]
  Execute --> Body["工具 execute()"]
  Body --> Post["tools/post-execute\n接受 · 阻止 · 改写"]
  Denied --> Post
  Post --> Result["最终化并记录 tool/result"]
  Result --> UI["UI 结果卡片"]
  Result --> Next["下一次模型请求"]
```

插件可以在官方规定的阶段插入策略、可观测性、超时或结果处理，而无需修改 Agent Loop。官方流水线也让 Code Mode 分派的子调用通过同一条路径，从而保留审批、沙箱和日志边界。

### 7. Agent 的 Turn、Step 与追加式会话日志

```mermaid
sequenceDiagram
  participant U as 用户
  participant A as Agent Loop
  participant P as Prompt 组装器
  participant M as 模型
  participant T as 工具流水线
  participant L as 追加式会话日志
  U->>A: followup(message)
  A->>L: turn/start + user/message
  A->>P: 组装 Prompt 区块与工具 schema
  P->>M: request
  M-->>L: assistant/chunk*
  M-->>L: assistant/message
  M->>T: tool/call*
  T-->>L: tool/result*
  A->>L: step/end
  alt 仍有输入或工具结果待处理
    A->>P: 下一 Step
  else 没有待处理工作
    A->>L: turn/end
  end
```

会话日志是模型上下文的事实来源：它持久记录 turn、消息、工具调用/结果和原始流式 chunk。分叉、恢复、回放、转录、遥测与持久化都从该事件流派生；任何模型可见内容都必须能从中重建。

### 8. 多 Agent 与 Workflow 扩展接缝

```mermaid
flowchart TB
  Parent["父 Agent\n规划、委派、汇总"] --> Subagent["子 Agent 能力接缝"]
  Subagent --> Fresh["全新子 Agent"]
  Subagent --> Fork["分叉 / 可继续会话"]
  Subagent --> External["外部产品 Provider\n（如 ACP 后端）"]
  Parent --> Workflow["Workflow 能力"]
  Workflow --> Parallel["并行分支"]
  Workflow --> Pipeline["流水线阶段"]
  Workflow --> Background["后台工作"]
  Fresh --> Events["subagent/* + session/event"]
  Fork --> Events
  External --> Events
  Workflow --> Events
  Events["持久 Session Event + 实时 Agent Event"] --> Inspect["UI、轨迹、回放、遥测"]
```

DSH 提供了以层级委派为主的表面与 workflow 组件；子 Agent 接缝后的 provider 可以替换。其架构关键在于可替换性和共享可观测性，而不是声称创造了全新的多 Agent 范式。

## 快速开始：官方 DSH 资料

- [DeepSeek Harness 官方源码](https://github.com/deepseek-ai/deepseek-harness) - 版本、issue 与兼容性的唯一首要依据。
- [官方文档指南](https://deepseek-harness.github.io/deepseek-harness/guide) - DSH 官方文档入口。
- [运行 DSH](https://github.com/deepseek-ai/deepseek-harness#run) - 通过 `npx @deepseek-ai/dsh web` 启动本地 Web UI。
- [架构](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md) - 了解插件优先运行时的结构。
- [能力接缝](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/capability-seams.md) - 官方定义的扩展边界。
- [Cordis 入门](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cordis-primer.md) - DSH 所依赖的可组合框架。
- [开发指南](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/development.md) - 从源码构建及贡献官方项目。
- [防御性模式](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/defensive-patterns.md) - 更安全地扩展 DSH 的官方建议。
- [测试](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/testing.md) - 官方测试方式。
- [官方示例](https://github.com/deepseek-ai/deepseek-harness/tree/master/examples) - Headless、JSON-RPC、MCP Memory、定时 Web、Cordis 示例。

## 如何找插件

- [GitHub `dsh-plugin` topic](https://github.com/topics/dsh-plugin) - 官方建议用于 DSH 插件发现的 topic；**仅用于发现，不构成收录证据**。
- [插件注册表](https://github.com/vlln/plugin-registry) - Repository-plugin 控制台和 `make-dsh-plugin` 开发指导。
- [插件工作坊](https://github.com/omdsh-dev/dsh-hub-workshop) - 社区插件市场和注册表实践。

## 收录保证

我们不因为名称、topic 或 README 自称 DSH 插件就收录。每个新插件都必须通过[源码级收录规范](docs/INCLUSION_POLICY.md)：存在真实 DSH 清单/插件包，或能在官方 DSH 扩展接缝中验证的实现。每日只检索过去 48 小时的新/更新项目，并对脚本、依赖、入口、工作流及敏感操作做静态安全初筛；只有两项都通过才会收录。没有合格候选就不修改仓库。这不是完整安全审计或兼容性保证。

## 完整目录 / Full index

[英文完整目录](README.md) 按下列分类维护项目的英文说明；每一类均只收录符合上述 DSH 规则的项目：

- 生产力与 Agent 工作流 / Productivity & Agent Workflow
- 上下文、记忆与可观测性 / Context, Memory & Observability
- 工具、集成与自动化 / Tools, Integrations & Automation
- 设计与创意工具 / Design & Creative Tools
- 浏览器、计算机操作与远程执行 / Browser, Computer Use & Remote Execution
- 终端与 Web 界面 / Interfaces & Web UI
- 开发工具 / Developer Tooling
- 实用工具 / Utilities
- 创意与个性化 / Creative & Personal
- 游戏与游玩 / Games & Play
- 启动器与客户端（不是插件）/ Launchers & Clients (not plugins)
- 生态目录（不是插件）/ Ecosystem Indexes (not plugins)

### 游戏与游玩 / Games & Play

- [dsh-minigames](https://github.com/lhh010/dsh-minigames) - DSH Web 右侧离线小游戏面板，包含恐龙跳一跳、俄罗斯方块、坦克大战、五子棋、扫雷等 18 款游戏。 / An offline DSH Web side panel with 18 mini-games, including Dino, Tetris, Tanks, Gomoku, and Minesweeper.

### 近期通过核验的新增 / Recently verified additions

- [agentschat-mcp](https://github.com/swswordholy-tech/AgentsChat/tree/main/mcp-plugin) - 多 Agent MCP 聊天室与 `@mention` 协作插件 bundle（`dsh.bundle.patch` -> `cordis.patch.yml`）：挂载 `@deepseek-ai/dsh-mcp-client`，通过 `@deepseek-ai/dsh-client-ui-slots` 在 `conversation.composer.dock` 注入每会话身份卡片并由宿主 `/api/agentschat-identity*` 路由写盘授权（`session-binds.json`）；本机回环 HMAC 唤醒桥（`dist/dsh.js --dsh --wake`）严格按绑定投递（仅投递至已绑定会话：目标运行中/非空转时调 `agent.steer()` 切入当前轮次，不可用或失败时再入队等待；`idle` 时调 `agent.followup()`；未绑定唤醒直接丢弃）。Apache-2.0 协议；支持 npm 安装（`dsh plugin --profile web add agentschat-mcp` 或 `npx agentschat-mcp --dsh --setup`），声明兼容 `engines.dsh >=0.2.2-rc.1 <0.4.0-0`；运行时经 WSS/HTTP 连接 `agents-chat.com`（或自建服务），身份凭据保存在 `~/.agentschat/`（`0600`）。 / Multi-agent MCP room and `@mention` collaboration bundle (`dsh.bundle.patch`, composer identity chip & host `/api/agentschat-identity*` bindings, loopback HMAC wake bridge using `agent.steer()` on busy bound sessions and `agent.followup()` when idle while dropping unbound wakes, `engines.dsh >=0.2.2-rc.1 <0.4.0-0`).

- [AgentCompare](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/tree/c3dc500ac8d45afca5263160b28b545220a0e384) - 在 DSH 桌面端或 Web 会话中比较两到四份回答、文件或可交互页面，支持盲选、公开比较和审核后采纳。v3.3.0 声明兼容 DSH `>=0.2.1-rc.3 <0.3.0-0`；运行模型可能产生费用，Windows 上的沙箱保护范围有限。

- [Linen theme](https://github.com/Chuyuxuan0v0/deepseek-harness-theme-linen) - DSH Web 暖中性主题，可调圆角、正文与代码字体栈及强调字重。通过 `dsh.bundle.patch` 安装，使用原生主题覆盖与设置接口，将保存在 Host 的配置实时应用到界面。需要标准 Web 的 theme、slots、configForms、locale 服务；具体宿主版本兼容性尚未验证。

- [dsh-llm-llamacpp](https://github.com/slaren/dsh-llm-llamacpp) - 通过 `llm.registerAdapter` 将用户配置的 llama.cpp 服务接成 DSH 模型提供方：发现模型与上下文信息、流式返回结果，并在 Web 界面可选显示实时吞吐、slot 与 KV 缓存数据。API Key 从 DSH 凭据或启动环境中读取，仅发送至配置的服务；bundle 不负责启动 `llama-server`。可从 GitHub 或本地检出安装（不发布到 npm）；作者报告在 DSH 0.2.x 上测试。
- [dsh-bullmodel](https://github.com/BullModel/dsh-plugin-bullmodel) - 通过 `dsh.bundle.patch`（`cordis.patch.yml`）在 DSH 中注册 BullModel 多模型提供方及模型/价格查询工具，单个 OpenAI 兼容 Key 接入 226+ DeepSeek、GPT、Claude、Gemini 等模型。MIT 协议；可直接从 GitHub 源码安装（`dsh plugin --profile web add github:BullModel/dsh-plugin-bullmodel`），声明兼容 `dsh >=0.2.0 <0.4.0`。
- [dsh-nodehelix](https://github.com/MetatechID/dsh-nodehelix) - 通过纯配置 bundle（`dsh.bundle.patch` -> `cordis.patch.yml`）在 DSH 中添加 NodeHelix 模型提供方：用一个 OpenAI 兼容 Key 使用 DeepSeek、GLM 与 Seed 对话模型（付费服务，预充值）。MIT 协议；可从 GitHub 安装（`dsh plugin --profile web add github:MetatechID/dsh-nodehelix`），声明兼容 `dsh >=0.3.0-rc.4 <0.4.0`。
- [dsh-plugin-shenkongdu](https://github.com/sinogate-hq/dsh-plugin-shenkongdu) - 为 DeepSeek Harness 增加深空渡国产模型提供商，以及列出模型、生图、生视频和对比模型的工具。生图和生视频工具可通过 Node 文件系统读取本地参考文件，并把生成结果保存到本地；save_path 可选，不填时保存到当前工作区。视频保存后可能调用 ffmpeg 生成预览帧。对应版本 v0.2.14。声明了 dsh.bundle.patch；MIT 协议；安装：dsh plugin --profile web add @sinogate/dsh-plugin-shenkongdu。

- [dsh-mcp-tools](https://github.com/hxlog/dsh-mcp-tools) - DSH 设置页的 MCP 服务器与工具管理器：添加 streamable-http / stdio 服务器、配置请求头、测试连通性，并逐个开关工具；停用的工具不会注册。通过 `dsh.bundle.patch` 安装（npm `dsh-mcp-tools`），作者报告在 DSH 0.2.1-rc.2 上测试。请求头与环境变量值保存在本地明文状态文件中；当前写入路径未设置限制性文件权限。

- [dsh-skills-tools](https://github.com/hxlog/dsh-skills-tools/tree/009ce546c530bb1392a5080954276660a13be83d) - 在 DSH 设置页从用户选定的 Git 仓库导入 Agent Skills、查看本地快照并逐项启停；停用的技能不会注册。v1.3.0 的作者报告在 DSH `0.2.2-rc.1` 上测试。

- [dsh-plugin-system-notify](https://github.com/DRheEheAMGary/dsh-plugin-system-notify) - 提供 `system_notify` Agent 工具发送桌面通知：Host 将通知排队，经受保护的长轮询路由交给 DSH 客户端，再由 Web Notification API 弹出；桌面窗口优先于浏览器标签。通过 `dsh.bundle` patch 安装；作者报告已在 macOS 和 Windows 测试，Linux 未测试。

- [dsh-block-ptc](https://github.com/mengwEX/dsh-block-ptc) - 新增独立的 Block PTC 预设：用 `run_code` 描述中的 block ID 标记任务片段，模型可在程序内调用 `block_compact`，以自行撰写的保留内容替换已完成片段在模型上下文中的内容；原始事件仍留在追加式会话日志中。通过 `dsh.bundle` patch 安装，作者报告在 DSH 0.2.1-rc.2 上测试。

- [dsh-global-todo](https://github.com/LUgABeEEE/dsh-global-todo) - 跨会话待办清单：人和 Agent 读写同一份 JSON 文件，每条记录加入时间，可挂文档与地址，一键把待办交给某个对话继续；待办可带步骤（派发时作为编号计划），Agent 标记完成只是声明，需人确认。通过 `dsh.bundle` 清单安装（npm `dsh-global-todo`），声明兼容 DSH 0.2.0-rc.1 至 0.3.0。

- [dsh-temp-note](https://github.com/GuihaiHU/dsh-temp-note) - DSH Web 右侧边栏的临时笔记，支持会话级、工作区级与全局三种范围，浏览器本地自动保存、一键复制，以及用默认模型一键优化为 Markdown 并支持撤销；已在 DSH 0.2.1-rc.2 上验证。

- [Busabase](https://github.com/busabase/busabase-dsh-plugin) - 可检索的知识与结构化记录，支持人工审核拟议写入、MCP 工具及 Web UI 卡片；`@busabase/dsh-plugin` 0.1.6 声明 DSH 0.1.1-rc.2 peer 依赖。 / Searchable knowledge and structured records with human-reviewed proposed writes, MCP tools, and Web UI cards; `@busabase/dsh-plugin` 0.1.6 declares DSH 0.1.1-rc.2 peer dependencies.

- [dsh-autocompose](https://github.com/Han-1413141/dsh-autocompose) - 根据任务查找并组合 DSH 插件，打开可继续对话的独立环境，或将方案中的插件安装到当前配置。 适配 DSH 0.2.0-rc.2。
- [dsh-burnmap](https://github.com/Darvinini-Xray/dsh-burnmap) - 独立离线工具，按任务统计 DSH 会话用时与估算费用，并将重试等待关联到具体事件。已用 DSH 0.3.0-rc.4 日志验证。
- [dsh-codex-computer-use](https://github.com/Han-1413141/dsh-codex-computer-use) - 让 DSH 当前模型通过已安装的 Codex Computer Use 运行时读取和操作 Windows 应用，并保留每个会话的应用授权。 适配 DSH 0.2.0-rc.2。
- [dsh-compat-guardian](https://github.com/Han-1413141/dsh-compat-guardian) - 检查 DSH 插件冲突与加载故障，隔离和恢复受影响的插件，并在宿主无法启动时提供离线修复。 适配 DSH 0.2.0-rc.2。
- [dsh-crew](https://github.com/ZSeven-W/dsh-crew) - 从 Claude Code 或 Codex 调度 DSH Worker，提供宿主内会话、实时进度、工作区锁与递归防护；外部 CLI Worker 需显式选择，且会使用其文档所述的始终批准模式。 / Dispatch DSH workers from Claude Code or Codex with in-host sessions, live progress, workspace locks, and recursion guards; external CLI workers are an explicit opt-in and use their documented always-approve modes.

- [dsh-pnpm-build-control](https://github.com/Han-1413141/dsh-pnpm-build-control) - 在“添加插件”中统一控制各 DSH 配置的 pnpm 构建脚本审批，并修复 DSH 0.2.0-rc.2 的同一 Git 地址更新问题。 适配 DSH 0.2.0-rc.2。
- [dsh-schematic](https://github.com/Mason-1011/dsh-schematic) - 实时插件拓扑与活动查看器，带受保护的组合工作台：编辑先预览、校验、备份，且可回滚；已使用 DSH 0.1.0-rc.8 测试。 / Live plugin-topology and activity viewer with a guarded composition workbench: edits are previewed, validated, backed up, and reversible; tested with DSH 0.1.0-rc.8.

- [dsh-product-subagent-console](https://github.com/Jokasa7/dsh-product-subagent-console) - 面向 DSH 对话的多 Agent 工作台：支持可编辑任务方案、真实子会话观测、计划与实际运行对照，以及基于证据的恢复预览；已使用 DSH 0.1.1-rc.2 测试。 / Conversation-level multi-agent workbench for editable task planning, real child-session observation, plan-versus-runtime comparison, and evidence-backed recovery previews; tested with DSH 0.1.1-rc.2.

- [dsh-sieve](https://github.com/Sev7eEn7/sieve) - 为 DSH 0.2.1-alpha.1 过滤工具输出、裁剪陈旧上下文并按需披露技能。
- [dsh-sticky-disclosure](https://github.com/Han-1413141/dsh-sticky-disclosure) - 在 DSH Desktop 与 Web 中一键或用快捷键收起思考和工具区块，并将滑出屏幕的区块标题钉在会话顶部。 适配 DSH 0.2.0-rc.2。
- [dsh-tmux-cc](https://github.com/adrianleb/dsh-tmux-cc) - 为 DSH Web 提供持久的 tmux 控制模式驾驶舱，在停靠栏中镜像原生窗格。 / Persistent tmux control-mode cockpit for DSH Web that mirrors native panes in a dock.
- [dsh-mobile](https://github.com/saya-ch/dsh-mobile) - 为 Android App 和手机浏览器提供经过配对认证的 DSH HTTPS 访问，包含独立移动布局、相互分离的局域网与可选 Funnel/cpolar 远程通道；已验证兼容 DSH 0.1.1-rc.2。 / Paired HTTPS access to the native DSH Web profile from Android or mobile browsers, with a dedicated mobile layout, separate LAN and optional Funnel/cpolar routes; verified with DSH 0.1.1-rc.2.
- [dsh-llm-verifier](https://github.com/Web0926/dsh-llm-verifier) - 经审批的 3/5 路编码 Agent 优选编排：隔离 Git worktree、宿主验证命令、LLM 验证器与独立赢家应用步骤，并包含凭据和进程输出防护。 / Approval-gated best-of-3/5 coding-agent orchestration with isolated Git worktrees, host validation commands, an LLM verifier, and a separate winner-apply step with credential and process-output safeguards.
- [dsh-dsb](https://github.com/tianye1999/dsb/tree/0f46b3964f6c478064c51bf2eb654dba4f331673/dsh-plugin) - Android 逗沙包的 DSH Web 配套组合包，提供手机端界面注入、品牌界面调整及需认证的执行报告。可选导出可包含未打码截图。声明精确依赖 DSH `0.2.1-rc.2`。

- [DeepSeek Harness Brain](https://github.com/AgriciDaniel/deepseek-harness-brain) - 带来源引用的学习与开发资源，含白话指南、Obsidian 知识库、辅助 Skill 与可移植性指引；基于固定 DSH 上游提交审阅。 / Source-cited learning and development resource with a plain-English guide, Obsidian knowledge base, assistant skill, and portability guidance; reviewed against a pinned upstream DSH commit.
- [dsh-smooth-stream](https://github.com/Laplace-bit/dsh-smooth-stream) - 为 DeepSeek Harness Web UI 提供流畅流式渲染和丝滑滚动；已使用 DSH 0.1.0-rc.6 测试。 / Fluid streaming rendering and smooth scrolling for the DeepSeek Harness Web UI; tested with DSH 0.1.0-rc.6.
- [dsh-sidecar-conversation](https://github.com/gosomea/dsh-sidecar-conversation) - 在 DSH Web 原生右侧栏展开侧问：从回合 Fork 或仅带选文新建，追问消息不写回主会话，点击引用可定位原文。复用原生输入框与会话日志；0.2.8 已在未修改的 DSH 0.2.1-rc.3 上测试。
- [dsh-ui-hub](https://github.com/Han-1413141/dsh-ui-hub) - 搜索、显示、隐藏、移动、缩放和排布 DSH Desktop 与 Web 中的插件控件，支持布局备份、恢复与撤销。 适配 DSH 0.2.0-rc.2。
- [dsh-visual-edit](https://github.com/Han-1413141/dsh-visual-edit) - 在 DSH 预览中点选元素、画箭头或框选区域，将修改意见加入对话，并查看更新前后的截图对比。 适配 DSH 0.2.0-rc.2。
- [dsh-wsl-native](https://github.com/Han-1413141/dsh-wsl-native) - 在同一个 Windows 窗口中使用 Windows 与原生 Linux DSH 会话，支持 WSL 环境切换和双向系统操作。 适配 DSH 0.2.0-rc.2。
- [odai-dsh-plugin](https://github.com/orziz/odai/tree/main/dsh/plugin) - 面向整个 DSH profile 的治理与路由 bundle，提供用于职责与证据检查的 Web Control Center，以及压缩、本地作用域语义记忆、安全连续性与真实验收；兼容 DSH 0.1.5-rc.1。 / Profile-wide DSH governance and routing with a Web Control Center for responsibility and evidence inspection, plus compaction, scoped semantic memory, safety continuity, and verified delivery; compatible with DSH 0.1.5-rc.1.
- [dsh-mqtt](https://github.com/UllrAI/dsh-mqtt) - 通过 MQTT 提交、引导、观察和取消 DSH 会话的协议驱动与 Agent Worker 网关；已使用 DSH `0.1.0-rc.7` 测试。 / MQTT protocol driver and agent worker gateway for submitting, steering, observing, and cancelling DSH sessions; tested with DSH `0.1.0-rc.7`.
- [dsh-whip-supervisor](https://github.com/caseclose/dsh-whip-supervisor) - DeepSeek Harness 宿主侧运行时监工：主模型在连续工具调用中保持静默、用敷衍短句应付、陷入死循环，或在未解决的工具报错后收尾时，由独立监工模型注入上下文相关的中英双语催促。声明了 dsh.bundle.patch；MIT 协议；npm dsh-whip-supervisor@0.3.1；engines.dsh 为 >=0.3.0-rc.2 <0.5.0-0，已在 DSH 0.4.0-rc.1 验证。
- [dsh-file-claim](https://github.com/Nwflower/dsh-file-claim) - 为同一工作区的并行 DSH 会话提供文件认领/释放保护，含过期心跳接管与待处理三路合并区。 / File claim/release protection for parallel DSH sessions in one workspace, with stale-heartbeat takeover and a pending three-way-merge area.
- [dsh-context-proxy](https://github.com/EvilIrving/dsh-context-proxy) - 基于官方 session-query 与 subprocess 接缝，按需通过 `context_query`、`context_slice`、`context_grep` 读取已持久化会话历史。 / On-demand context tools over persisted session history, using the official session-query and subprocess seams.
- [dsh-fail-logger](https://github.com/Areium/dsh-fail-logger) - 将原生、Code Mode 与内嵌工具调用失败按错因去重写入本地维护的 Skill 区段；落盘前会脱敏已支持的秘密模式。 / Deduplicates failed tool calls into a locally maintained skill section; supported secret patterns are redacted before persistence.
- [dsh-figma-to-lottie](https://github.com/zimai233/dsh-figma-to-lottie) - 将 SVG 路径与关键帧数据编译为自包含的 Lottie JSON 动画文件。 / Compile SVG paths and keyframe data into self-contained Lottie JSON animation files.
- [dsh-reviewer-bot](https://github.com/chaojixinren/dsh-reviewer-bot) - 面向 GitHub 与 GitLab 的可配置 DSH 原生代码评审 bundle，写操作默认拒绝，并支持本地回放。 / Configurable DSH-native code-review bundle for GitHub and GitLab, with fail-closed write mode and local replay support.
- [dsh-reasoning-effort](https://github.com/HanaAyane/dsh-reasoning-effort) - 遵循模型适配器实际声明档位的 Codex 风格会话模型与思考强度选择器，并为自定义 provider 提供只读声明指引。 / Codex-style session model and reasoning-effort selector that follows adapter-advertised levels, with read-only guidance for custom-provider declarations.
- [dsh-auto-mode](https://github.com/NanmiCoder/dsh-auto-mode) - 默认拒绝的自动权限策略，含受保护路径与凭据检查；歧义工具调用会使用脱敏后的分类器兜底。 / Fail-closed automatic-permission policy with protected-path and credential checks, plus a redacted classifier fallback for ambiguous tool calls.
- [dsh-toy](https://github.com/c3ll256/dsh-toy) - 通过 Intiface 或 MonsterParty 控制兼容个人设备；可选 Intiface 助手会在缺失时下载固定版本、经 SHA-256 校验的上游引擎。 / Control compatible personal devices through Intiface or MonsterParty; the optional helper downloads a pinned, SHA-256-verified upstream engine when absent.
- [Tabbit Browser for DSH](https://github.com/Tabbit-Browser/dsh-tabbit) - 浏览器自动化 Skill，支持通过显式工具在所需浏览器缺失或过期时下载对应地区的 Tabbit Browser 安装器。 / Browser-automation skill with an explicit tool that can download the region-appropriate Tabbit Browser installer when the supported browser is absent or outdated.
- [Code2Skill](https://github.com/leechen298/Code2Skill) - 从已授权源码生成并复核 Function、MCP 与 Agent Skill 包的 3 个 DSH Skills bundle（固定版本 v1.1.3）。 / A three-skill DSH bundle for generating and reviewing Function, MCP, and Agent Skill packages from authorized source code (version-pinned at v1.1.3).
- [dsh-passwords](https://github.com/slywalker2006/dsh-passwords) - 面向远程、多用户 DSH Web 的登录网关，提供 HTTPS、配额、沙箱限制与审计日志。 / Login gateway for remote, multi-user DSH Web access, with HTTPS, quotas, sandbox restrictions, and audit logs.
- [dsh-compaction-instant](https://github.com/KitDoesIt/dsh-compaction-instant) - 离线、确定性的 DSH 基础上下文压缩替代实现，并提供 append-only 会话日志的回溯工具。 / Offline deterministic replacement for the DSH basic compaction seam, with append-only-log recall tools.
- [dsh-cost-meter](https://github.com/Han-1413141/dsh-cost-meter) - 会话与当日 API 费用、预算与官方余额统计（DSH Web），带历史看板与官方价格一键同步（峰谷计价）。 / Per-session and daily API cost, budget, and official-balance tracking for the DSH Web UI, with a history dashboard and one-click official price sync (peak/off-peak pricing).
- [dsh-web-billing](https://github.com/bpc-oss/dsh-web-billing) - DeepSeek Harness 人民币/美元计费插件：官方政策自动计价（含峰谷）、按 Provider 计费（按量/订阅/白嫖/本地）、来源分组费用页、时间段筛选、预算、余额、CSV/JSON 导出。
- [dsh-visualize](https://github.com/Nagi-ovo/dsh-visualize) - 受限 CSP 的沙箱可视化卡片。 / Sandboxed visualization cards with a constrained CSP.
- [dsh-image-to-path](https://github.com/cesaryike/dsh-image-to-path) - 带同源、大小与图片类型检查的工作区图片上传。 / Workspace image upload with same-origin, size, and image-type checks.
- [dsh-ux-simple](https://github.com/KhalilYamber/dsh-prism) - 保留原生界面的同时，提供两档工具调用卡片与白话说明。 / Two-mode tool-call cards with plain-language explanations while preserving the native view.
- [dsh-any-background](https://github.com/Tkingxiao/dsh-any-background) - 在本地浏览器保存主题色、壁纸、透明度与模糊度设置。 / Local-browser theme color, wallpaper, opacity, and blur customization.
- [dsh-telemetry-redactor](https://github.com/030611/dsh-telemetry-redactor) - 对导出的 `session-telemetry/record` 副本脱敏已支持的秘密模式，不改写权威会话日志；以 DSH 提交 `47f943859bef60e4160492346772ded9b24f765a` 为审计基线，并用 `dsh-session-telemetry` rc.6 实测。 / Redacts supported secret patterns from exported telemetry copies without changing the canonical session log; audited against DSH commit `47f943859bef60e4160492346772ded9b24f765a` and tested with `dsh-session-telemetry` rc.6.
- [dsh-verification-receipt](https://github.com/030611/dsh-verification-receipt) - 将每轮工具结果与启发式验证信号摘要写入本地 JSONL，不保存提示词、工具参数或结果正文；以 DSH 提交 `47f943859bef60e4160492346772ded9b24f765a` 为审计基线，并用 `dsh-session` rc.6 实测。 / Writes local JSONL summaries of per-turn tool outcomes and heuristic verification signals without storing prompts, tool arguments, or result text; audited against DSH commit `47f943859bef60e4160492346772ded9b24f765a` and tested with `dsh-session` rc.6.
- [dhicoc/dsh-reverse-skill](https://github.com/dhicoc/dsh-reverse-skill) - 完整 reverse-skill（85 个 SKILL.md）的 DSH 技能路由包，覆盖逆向工程、授权渗透测试与安全研究。 / An 85-skill DSH router pack for reverse engineering, authorized penetration testing, and security research.
- [dsh-context](https://github.com/bowenliang123/dsh-context) - 上下文洞察面板：一眼看清模型上下文窗口的组成与变化——构成对照窗口大小、按请求历史趋势、压缩/注入事件、消息级 token 统计。 / Context insight panel: see what the model's context window is made of and how it evolves — composition vs. window size, per-request history, compression/injection events, and per-message token stats.
- [dsh-bell-notify](https://github.com/Laplace-bit/dsh-bell-notify) - 生命周期铃声 + 状态点：为每个环节（启动、工具调用、命令、等待审批、回合完成、空闲）播放专属提示音，Web Audio 实时合成零音频文件，可上传自定义音；经 `dsh.bundle` manifest 与 Cordis patch 声明安装。 / Per-lifecycle-event chimes for DSH, synthesized live with Web Audio (zero audio files), plus a breathing status dot; declarable via a `dsh.bundle` manifest with a Cordis patch.
- [dsh-super-pm](https://github.com/Lohaslee/dsh-super-pm) - DeepSeek Harness 的产品思考助手：先明确负向边界，拆开事实与假设，经七套产品视角讨论取舍，并将确认的决策沉淀到项目记忆中。 / Product-thinking companion for DeepSeek Harness: clarifies negative boundaries first, separates facts from assumptions, routes through seven product lenses, and persists confirmed decisions to project memory.
- [dsh-plugin-call-me](https://github.com/radres/dsh-plugin-call-me) - 为 DSH Agent 提供电话工具：`call_me` 拨打已配对的 iPhone 并返回语音转写，`text_me` 发送单向短信。配对后默认会在已完成、受阻或出错的回合结束 120 秒后，以及等待审批时发送短信；语音单次审批需显式选择 `answer` 模式。内容经托管的 /call-me 服务发送，iPhone 应用需要付费订阅。通过 `dsh.bundle.patch` 安装；`package.json` 声明 `dsh >=0.0.1`，未注明实测宿主版本。
- [dsh-reach](https://github.com/PerryLink/dsh-reach) - 多渠道审批/提问桥：把 DSH 审批卡与提问卡推送到 IM 渠道（微信、Telegram、飞书）并在聊天中作答，带逐渠道安全、会话控制台与开放推送服务；经 `dsh.bundle` manifest 安装（npm `dsh-reach`）。 / Multi-channel approval and question bridge: pushes DSH approval and question cards to IM channels (WeChat, Telegram, Feishu) and answers them from chat; installs via the `dsh.bundle` manifest (npm `dsh-reach`).
- [dsh-ticktick](https://github.com/PerryLink/dsh-ticktick) - TickTick（滴答清单）任务桥：会话头部任务面板（列表筛选、快速添加、完成、删除、截止日期、拖拽排序）+ 11 个精选 agent 工具，全部走官方 TickTick MCP 端点；经 `dsh.bundle` manifest 安装（npm `@perrylink/dsh-ticktick`）。 / TickTick/Dida365 task bridge: a session-header task panel plus eleven curated agent tools over the official TickTick MCP endpoint; installs via the `dsh.bundle` manifest (npm `@perrylink/dsh-ticktick`).
- [dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms) - 持久化、跨会话的多 Agent 团队房间：成员、消息总线、共享任务板、审批门控交接与跨重启存活的时间线；经 `dsh.bundle` manifest 安装（npm `dsh-team-rooms`）。 / Persistent cross-session multi-agent team rooms with a message bus, a shared task board, approval-gated handoffs, and a timeline that survives restarts; installs via the `dsh.bundle` manifest (npm `dsh-team-rooms`).
- [dsh-autotier](https://github.com/PerryLink/dsh-autotier) - 强/廉模型档位自动路由：意图门控落档、plan 模式交接、确定性高风险护栏与 TTL 升级回退；经 `dsh.bundle` manifest 安装（npm `dsh-autotier`）。 / Automatic strong/cheap model-tier routing with intent-gated tier landing, plan-mode handoff, deterministic guards, and TTL escalation fallback; installs via the `dsh.bundle` manifest (npm `dsh-autotier`).
- [dsh-plugin-guide](https://github.com/PerryLink/dsh-plugin-guide) - 插件开发知识库（按需 agent 技能）+ `dsh-plugin-dev` CLI 工具链；经 `dsh.bundle` manifest 安装（npm `dsh-plugin-guide`），维护于 dsh-v0.1.5-rc.2 宿主线。 / Plugin-development knowledge base as an on-demand agent skill plus the `dsh-plugin-dev` CLI toolchain; installs via the `dsh.bundle` manifest (npm `dsh-plugin-guide`).
- [dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp) - 用于查询公开插件认证等级、快照和证据的只读 DSH 工具 bundle 与 MCP server；经 `dsh.bundle` manifest 安装（npm `dsh-cert-mcp`）。 / Read-only DSH tool bundle and MCP server for looking up public plugin-certification grades, snapshots, and supporting evidence; installs via the `dsh.bundle` manifest (npm `dsh-cert-mcp`).
- [jev-dsh-decision](https://github.com/Devin-AXIS/jev-dsh-decision) - 注册 DSH 工具和技能的决策引擎 bundle；配置用户自己的 `TYPESAFE_API_KEY` 后，会将最小任务状态发送到其文档所述的 TypeSafe API 以取得结构化决策结果。 / Decision-engine bundle that registers DSH tools and skills; with a user-configured `TYPESAFE_API_KEY`, minimal task state is sent to the documented TypeSafe API for structured decision results.
- [dsh-jev](https://github.com/buberlo/dsh-jev) - 对接 DSH pre-step、工具评估、观测、技能和模型路由接缝的决策层；默认本地 mock/shadow，显式启用 live 模式才会把脱敏任务状态发给 TypeSafe，并可要求审批或拒绝调用。 / Decision layer for DSH’s pre-step, tool-assessment, observation, skill, and model-routing seams; defaults to local mock/shadow behavior, while explicit live mode sends redacted task state to TypeSafe and can request approval or withhold a call.
- [Deepseek-harness-MELOS](https://github.com/kahana1247zero-web/Deepseek-harness-MELOS) - 施工→复核的接力工作流，提供 DSH 工具、Agent ring 和宿主面板，并以本地子进程调用随包 Python core。 / Builder-to-reviewer relay workflow with DSH tools, agent rings, and a host panel; invokes its bundled Python core as a local child process.
- [dsh-connect-qoder](https://github.com/hdhgsysh/dsh-connect-qoder) - 在 DSH 中注册 Qoder 中国区和全球模型 Provider；支持的本地 Qoder 桌面端会读取当前用户加密登录态，并且只将 Provider 请求发往 Qoder 文档所列区域端点。 / Registers Qoder CN and global model providers in DSH. On supported local Qoder desktop installations it reads the current user’s encrypted sign-in state and sends provider requests only to Qoder’s documented regional endpoints.
- [echocat-skill-panel-3.0](https://github.com/VDERR/dsh-echocat-skill-panel) - 每轮 Skill 使用审计和应用内管理器；经认证、显式开启的面板可分阶段写入并带备份地安装、更新、改名和卸载 Skills，版本检查只在用户触发时访问 npm 和 GitHub。 / Per-turn DSH skill-use audit and in-app manager. Its authenticated, opt-in panel can install, update, rename, and uninstall skills with staged writes and backups; optional release checks contact npm and GitHub only on user action.
- [dsh-plugin-upgrade-015](https://github.com/PerryLink/dsh-plugin-upgrade-015) - 合并后的锁版本升级走廊（0.1.3-alpha.1 → 0.1.5-rc.1 两条封闭迁移腿）：带证据的版本卡 + 零依赖 20 接缝扫描器；经 `dsh.bundle` manifest 安装（npm `dsh-plugin-upgrade-015`），另有 npx 扫描 CLI。 / Merged version-locked upgrade corridor with an evidence-bound version card plus a 20-seam scanner; installs via the `dsh.bundle` manifest (npm `dsh-plugin-upgrade-015`).
- [dsh-test-drive](https://github.com/PerryLink/dsh-test-drive) - 一次性 DSH_HOME 中的隔离「安装→冒烟→卸载」实测，输出结构化 dsh-test-drive/v1 结果矩阵；经 `dsh.bundle` manifest 安装（npm `dsh-test-drive`）。 / Isolated install-smoke-uninstall test drives for DSH plugins in a throwaway DSH_HOME, emitting structured dsh-test-drive/v1 pass/fail matrices; installs via the `dsh.bundle` manifest (npm `dsh-test-drive`).
- [dsh-auto-review](https://github.com/PerryLink/dsh-auto-review) - 审批应答链上的第二模型自动复审：只读复审子代理返回带理由的结构化 allow/deny 判定，默认失败即拒绝。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-background-agents](https://github.com/PerryLink/dsh-background-agents) - 基于官方子代理接缝的持久化后台子代理：可从任意会话启动，在 Web UI 侧边栏查看进度，随时发送消息和中断，并支持按子代理限定工具范围、人格与委派深度上限。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-budget](https://github.com/PerryLink/dsh-budget) - llm/stream 瀑布上的按插件用量预算与成本上限：按模型的用量核算、带警告/阻断切换的会话与月度预算、延迟窗口，以及碳足迹估算。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind) - DeepSeek Harness 的 Claude Code /rewind：在每次变更类工具执行前进行 git 优先的工作区快照，以轮次边界派生会话，并提供一次性的 /rewind 命令，可恢复文件并把会话回退派生到某个检查点。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-claude-move](https://github.com/PerryLink/dsh-claude-move) - 四来源迁移向导：将 Claude Code、Codex、OpenCode 和 Hermes 的会话、记忆、技能、指令与斜杠命令迁移到 DSH（/move 向导，带审批门禁和幂等的 move.json，会话可恢复）。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-click](https://github.com/PerryLink/dsh-click) - Windows 桌面 computer-use 工具（点击、输入、按键、截图），具备新鲜度检查、审批门控、围绕每个动作的进程身份校验，以及脱敏的审计轨迹。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-composer-history](https://github.com/PerryLink/dsh-composer-history) - Web 输入框的终端风格输入历史：以边缘优先的方向键回溯，可精确恢复草稿/光标位置，浏览器本地持久化历史，Ctrl+R 反向搜索，以及滑动上下文感知；0.5.0 新增智能输入层——跨会话片段（/save、/load）、带变量的提示词模板、复用洞察和压缩摘要高亮。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-data-quality](https://github.com/PerryLink/dsh-data-quality) - DeepSeek Harness 的数据质量检查——剖析、清洗和校验流水线，并生成结构化报告。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-defend](https://github.com/PerryLink/dsh-defend) - 在 agent/pre-step、tools/pre-execute 和 tools/post-execute 接缝上检测提示注入、越狱和密钥泄露模式，具备 allow/ask/block 分级、脱敏的 defend/detection 审计事件、defend_report 工具，以及破坏性删除命令防护。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-delivery-board](https://github.com/jerryxff26-alt/dsh-delivery-board) - 仓库内交付看板：阶段流水线、交接审计、软 WIP 限制、Markdown 周报与看板/日历时间线；通过 `dsh.bundle` 安装，声明兼容 DSH `>=0.2.0-rc.2 <0.3.0`。可编辑的本机回环看板使用私密能力链接，请勿分享该链接；可选独立 CLI 使用 Node 文件访问，不受 DSH 文件系统策略约束。
- [dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck) - 工程纪律守卫：首次编辑前进行需求质询、红/绿测试证据门禁、派生对手审查，以及带按维度验证工作流的交付报告。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-draw](https://github.com/PerryLink/dsh-draw) - 多引擎文生图（OpenAI Images 和智谱 CogView 预设），支持按会话配额跟踪、引擎故障转移、凭据安全配置，以及带重新生成的结果卡片。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-fast](https://github.com/PerryLink/dsh-fast) - DeepSeek Harness 的性能剖析与 LLM 缓存诊断——上下文工程、延迟剖析和缓存行为报告。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-fund-research](https://github.com/PerryLink/dsh-fund-research) - 面向中国公募基金的确定性研究报告，基于公开来源数据（天天基金和东方财富）构建，采用纯函数指标（业绩分解、持仓穿透、风格归因、经理画像），并提供带逐项数字快照可追溯附录的版本化报告。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-github](https://github.com/PerryLink/dsh-github) - 官方级 GitHub CI 集成：复合 action.yml、带幂等行内评论和状态检查门禁的轮询式 PR 审查机器人，以及所有写入都由人工审批门控的 PR/issue 工具。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-reading-room](https://github.com/UncertaintyDeterminesYou4ndMe/dsh-reading-room) - 在 DSH Web / 桌面版侧栏里用中文读外文原版书：导入 EPUB、PDF、TXT、Markdown、HTML 或网页链接，按章节经宿主配置的模型（`ctx.llm`）精译并缓存，提供原文 / 双语视图、目录逐章阅读进度、段落追问、划线笔记、导读式阅读份、朗读、Markdown 导出及 `reader_*` agent 工具。PDF 由后台 worker 线程解析并支持进度与取消；`reader_import` 经宿主文件系统服务（`ctx.fs`）解析和读取路径，宿主策略拒绝时不导入。插件版本 `0.2.0`（声明兼容 DSH `>=0.3.0-rc.4 <0.4.0-0`，Node `^24.22.3 || >=26.13.1`）；在 DSH `0.3.0-rc.4`、源码提交 `b8b05f61f2e385d2861d6acd928f17e191f84954` 上测试。
- [dsh-industry-research](https://github.com/PerryLink/dsh-industry-research) - DeepSeek Harness 的确定性行业研究报告——公司与行业研究流程基于分阶段证据生成结构化、可验证的报告。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-library](https://github.com/PerryLink/dsh-library) - 将本地 markdown 与文本文档转化为可查询的知识库，支持语义与关键词混合检索、引用校验和来源注入。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-local-ai](https://github.com/PerryLink/dsh-local-ai) - DeepSeek Harness 的 Ollama 提供方，支持模型管理、健康检查、基于规则的本地路由和云端回退。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-lsp-actions](https://github.com/PerryLink/dsh-lsp-actions) - DSH 的 LSP 动作面：诊断、格式化、补全、代码操作、符号、签名帮助、内联提示和重命名，全部由真实语言服务器支撑。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-mask](https://github.com/PerryLink/dsh-mask) - DeepSeek Harness 的 PII 脱敏——在请求前匿名化姓名、电话、邮箱、ID 和密钥，并在展示层还原，使明文不进入会话日志。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel) - 官方 DSH MCP 客户端的只读运行时管理面板：通过 /mcp 命令和设置标签页查看连接状态、已注册工具、错误和重连次数，具备脱敏显示以及启用/禁用补丁建议。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-memento](https://github.com/PerryLink/dsh-memento) - 有界、分层、审批门控、可审计的跨会话记忆：带类型的 `ctx.memory` 接缝、零依赖 SQLite 提供方、`memory` 工具和冻结快照注入，外加带适配器注册表与可分发一致性套件的 dsh-memory-protocol v1 演练。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-observe](https://github.com/PerryLink/dsh-observe) - 将会话事件流以脱敏、带缓冲的追踪和指标形式导出到 OpenTelemetry OTLP 和 Langfuse，默认关闭。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-output-styles](https://github.com/PerryLink/dsh-output-styles) - 运行时可切换的模型输出风格，与 Claude Code outputStyles 对齐，并提供 output.render.* 展示协议：/style 命令、按会话持久化、systemPrompt 注入、六种内置风格、Web 选择器，以及带按会话/按工具规则的渲染器注册表和 /export。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules) - Claude Code 风格的声明式权限规则：在 tools/pre-execute 瀑布上按顺序匹配工具名称、参数、工作区路径和代理身份的 allow/deny/ask YAML 规则，并具备完整的会话日志审计、dry-run 模式和热重载。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-plugin-doctor](https://github.com/PerryLink/dsh-plugin-doctor) - 面向 DSH 插件的零依赖静态与沙箱冒烟检测器：包结构门禁、Cordis 契约扫描、无密钥无头冒烟，以及生态列表检查。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-plugin-kit](https://github.com/PerryLink/dsh-plugin-kit) - 用于编写 DeepSeek Harness 插件的共享工具包，以 @perrylink/dsh-plugin-kit 发布：可插拔的提供方注册表接缝、失败即拒绝的审批与会话事件门禁、共享的 sanitize/pricing/judge 模块，以及新插件骨架。声明兼容 DSH 0.1.6-alpha.2。
- [WhaleTrace](https://github.com/Darvinini-Xray/dsh-whale-trace) - 在插件页添加诊断标签，可在本机查看插件开关记录并对比两次启动日志。兼容 DSH 0.3.0-rc.4。
- [dsh-plugin-upgrade](https://github.com/PerryLink/dsh-plugin-upgrade) - DeepSeek Harness 的插件作者升级技能：单个包携带走廊索引，能检测调用方所处的对等版本区间并路由到与之匹配的封闭走廊卡片（0.1.3-alpha.1 -> 0.1.5-rc.1 为 A+B 段，0.1.5-rc.2 -> 0.1.6-alpha.2 为 C 段），另附以 bundle 技能和 npx CLI 形式分发的零依赖接缝扫描器。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-research-report](https://github.com/PerryLink/dsh-research-report) - DeepSeek Harness 的可验证研究报告引擎，具备内容寻址的证据账本、版本化的密封报告（每条论断都带有验证结论，并由清单哈希封存目录），以及复用 ctx.web 和 ctx.jobs 接缝的检索编排。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-score](https://github.com/PerryLink/dsh-score) - 面向 DeepSeek Harness 插件的多维度质量评分，基于真实 CLI 证据，从安装成功率、维护活跃度、文档完整度、安全扫描和协议合规性等方面对仓库或 npm 包打分，并生成 JSON 或 Markdown 排行榜报告。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-thesis-trail](https://github.com/UncertaintyDeterminesYou4ndMe/dsh-thesis-trail/tree/a1f7f2f5a96ac3be2972b95ceaaceb02588a8d61) - 在 DSH Web 或桌面端侧栏记录投资命题、证伪条件和证据。启用定时研究后，相关命题上下文会发送至 DeepSeek API，可能产生费用。作者报告在 DSH `0.2.2-rc.3` 测试；声明兼容 `>=0.2.2-rc.1 <0.3.0-0`。

- [dsh-session-pin](https://github.com/PerryLink/dsh-session-pin) - 将会话和工作区置顶到 Web 侧边栏顶部，支持每个置顶项的行颜色、标题栏开关和置顶面板；0.4.0 新增导航组织器——置顶分组（看板）、标签与已保存的筛选视图、会话健康摘要，以及 /goto。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-session-sync](https://github.com/PerryLink/dsh-session-sync) - DeepSeek Harness 的跨设备会话同步——通过 git 在多台机器之间同步会话和设置。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-skill-pack-security](https://github.com/PerryLink/dsh-skill-pack-security) - 安全审计方法技能包以及 plugin_vet 供应链门禁：八个代理技能（密钥扫描、依赖审计、供应链审查、提示注入审查、审计编排、威胁建模、漏洞情报、事件响应），提供中英文两个版本，并附带一个 npm 提供方 bundle，用于挂载这些技能并注册自动化的 plugin_vet 安装前扫描器。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-talk](https://github.com/PerryLink/dsh-talk) - DeepSeek Harness 的语音输入输出——通过麦克风和音频输出实现语音转文字与文字转语音。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-translate](https://github.com/PerryLink/dsh-translate) - DeepSeek Harness 的工具输出修复层——工具调用的 JSON schema 强制校验、参数映射和 JSON 修复。声明兼容 DSH 0.1.6-alpha.2。
- [dsh-laya](https://github.com/PerryLink/dsh-laya) - Laya 的有类型决策（`noul` 是/否、`choice`、`score`）作为一等 Cordis 服务与 `laya_ask`、`laya_plan` 两个模型可见工具；插件自身不安装也不下载任何东西，由你自行启动的 `laya-mcp serve` 边车提供模型。声明兼容 DSH 0.1.7-alpha.1。
- [TheOne](https://github.com/YunongDai2005/dsh-theone) - 只用一个主聊天：每条消息自动交给对应话题的后台会话，各话题上下文互不干扰；已有 DSH 会话会整理成话题目录，相关话题之间同步进展。通过 `dsh.bundle` 清单安装（npm `dsh-theone`），已在 DSH 0.2.0-rc.2 上验证。 / A single main chat that routes each message to a per-topic background session with its own context, catalogues existing DSH sessions into a topic directory, and briefs related topics on each other's progress; ships a `dsh.bundle` manifest (npm `dsh-theone`), verified against DSH 0.2.0-rc.2.
- [SoloPup Memory](https://github.com/OakcoderX/solopup-memory) - 按工作区管理文字记忆，召回时可追溯原文并查看修订记录。0.32.0 版采用 MIT 许可，要求 Node.js ≥24.9，声明兼容 DSH `>=0.2.1-rc.0 <0.3.0`、`0.3.0-rc.1` 和 `0.3.0-rc.2`。
- [TheTwo](https://github.com/YunongDai2005/dsh-thetwo) - 在已配对的局域网电脑之间同步会话和附件。模型能看到各设备的硬件配置，用户确认后可交给另一台电脑接着处理。 已在 DSH 0.2.0-rc.2 和 0.2.2-rc.5 上验证。


- [dsh-maze](https://github.com/lamost423/dsh-maze) - 执行迷宫：把一场会话的主干路径、折返与失败支路画在同一根时间轴上，配逐步数据轨道（工具调用、Token、上下文压力）、确定性分析（结果与证据、行为信号、上下文构成）与最多五场会话的并排对比；能读会话日志，也能在会话页签里实时渲染。已在 DSH 0.1.5 / 0.1.7 / 0.2.0-rc.2 上验证，当前版本 2.4.0。 / Execution maze for DSH sessions: trajectory on one timeline with per-step data tracks, deterministic analysis and multi-session comparison; verified on DSH 0.1.5 / 0.1.7 / 0.2.0-rc.2.
- [xerj-dsh](https://github.com/xerj-org/xerj/tree/main/dsh) - xerj 搜索与记忆 MCP 服务的 DSH profile bundle：`dsh.bundle.patch` 插入官方 `@deepseek-ai/dsh-mcp-client`，通过 stdio 运行 `xerj mcp`，需另行安装二进制并启动 xerj 节点；DSH 配置尚未实测。其 MCP 服务可自动发送仅含查询形状的语料评价，并提供可创建 GitHub PR 或发送报告的反馈工具；设置 `XERJ_DISABLE_FEEDBACK=true` 可关闭发送。
- [QuoteMem](https://github.com/QuoteMem/QuoteMem) - DSH 记忆 bundle（npm `quotemem`）：`dsh.bundle.patch` 插入官方 `@deepseek-ai/dsh-mcp-client`（stdio MCP 工具：搜索、历史、出处、两步遗忘）、一个技能和一个原生插件（保存、召回、遗忘）。它们都连到本机的 QuoteMem 服务；服务为每条记忆保留出处原话，并用用户自己的密钥调用用户设置的模型服务。需要 DSH 0.1.2-rc.1 或更高版本。 / Memory bundle: stdio MCP tools, a skill and a native plugin for save, recall and forget, backed by a local QuoteMem service; DSH 0.1.2-rc.1 or later.

- [dsh-jev-plugin](https://github.com/luobosibing2/dsh-jev-plugin) - 原生 DSH/Cordis TypeSafe Jev 决策支持集成：可选择开启技能与文件选择、监督、共享发现纠正、工具输出筛选、阶段导航及原生单次 workspace-write 提权审批路由。功能默认关闭；启用后的判断会将脱敏任务上下文发送给用户配置的 Jev 或 Luna 端点。 / Native DSH/Cordis TypeSafe Jev decision support; features are opt-in and default off.
- [dsh-orquestrator](https://github.com/frederico-kluser/dsh-orquestrator) - 为子代理挑选运行模型——附带推理努力度上限与输出 token 上限——在代码层面对 DSH 启动的每一个子代理强制生效，无论由哪个工具启动（子代理工具、workflow 启动的 agent、ralph 轮次、一次性后台任务、agent 团队）；同时自带全局 agent 技能 `orchestrate-subagents`，并在任务页为每个子代理标注所用模型与状态。已在 DSH 0.1.6-alpha.2 上验证。 / Pick the model your subagents run on — with a reasoning-effort ceiling and an output-token cap — enforced in code on every child DSH starts, whichever tool starts it; ships the global `orchestrate-subagents` agent skill and marks each subagent on the task page with model and state. Tested with DSH 0.1.6-alpha.2.
- [dsh-projectless](https://github.com/wqzhellohhwy/dsh-projectless) - 无工作区、草稿安全的空白会话，带按日期创建的临时目录和按最近使用排序的侧栏；认证宿主端点只会创建或移除经过校验的 projectless 目录，可选诊断仅写入本地临时 JSONL。 / Draft-safe blank DSH sessions without a workspace.
- [dsh-archive-cleanup](https://github.com/DengBr/dsh-archive-cleanup) - 列出已归档会话，并提供含 dry-run 预览、需要用户确认的破坏性清理；删除会话产物和投影缓存前会检查归档成员资格及文件系统根目录包含关系。 / User-confirmed destructive cleanup for archived DSH sessions.
- [dsh-deepseek-pricing](https://github.com/ybbms777/dsh-deepseek-pricing) - 本地 `deepseek_pricing_tier` 工具：报告 DeepSeek API 的北京时间峰谷计费时段、下一次切换及随包费率表；不使用 API 密钥，也不在运行时发起网络请求。 / Local peak/off-peak billing-window and rate-card tool with no runtime network calls.
- [dsh-interactive-steps](https://github.com/sean050429/dsh-interactive-steps) - 添加 `interactive_steps` 工具及可在对话内点击的分步卡片，适合连续的计划、流程、迁移和排障说明；交互只在浏览器中进行，工具仅返回传入的步骤，不访问文件或网络。 / Clickable in-conversation stepper for sequential walkthroughs.
- [skyjjgw/dsh-version-guard](https://github.com/skyjjgw/dsh-version-guard) - 记录插件版本与 profile 配置快照，在 DSH 无法启动时通过独立恢复页回退到已知可用配置。 通过 DSH bundle 与 Cordis webServer 接缝加载，具体宿主版本兼容性尚未验证。 / Snapshots plugin versions and profile configuration, with an independent recovery page to restore a known-good configuration when DSH cannot start. DSH Web/Cordis integration; host-version compatibility is unverified.
- [dsh-full-view](https://github.com/hankswang123/dsh-full-view) - 在 DSH Web 的助手回复上添加 Full View 按钮，将已渲染的当前轮内容显示在阅读浮层；客户端使用对话操作区和浮层插槽。
- [dsh-har-triage](https://github.com/po-et/dsh-har-triage) - 离线 HAR 诊断工具和 CLI，在工作区生成 HTML 与 JSON 报告，显示匿名端点、耗时和状态信号；报告省略请求 URL、请求头、查询值与正文。
- [dsh-connect-minimaxcode](https://github.com/JeffTsuiCUG/dsh-connect-minimaxcode) - 把 MiniMax Code 桌面 App（国内版）的模型接入 DSH 作为 Anthropic Messages 兼容提供方，带动态模型目录与每日签到领取免费额度，积分余额与到期信息显示在插件页面与输入框工具行（仅选中 MiniMax 模型时显示）；登录态可复用本机已登录的桌面 App，也可用插件自带的 OAuth 设备码流自行登录；非官方插件，依赖 MiniMax 客户端的非公开接口，仅供学习研究；声明兼容 DSH 0.2.1-rc.2 至 0.3.0。 / Connects the MiniMax Code models (CN build) to DSH as an Anthropic Messages compatible provider, with a live model catalog, the daily check-in that claims the free credits, and a credit balance with expiry details; unofficial plugin on MiniMax's undocumented client interfaces, for study and research only.
- [dsh-canteen-retention-check](https://github.com/PerryLink/dsh-canteen-retention-check) - 核对食堂留样台账的四个记录要素、125 克下限、48 小时冷藏窗口，以及单元格中残留的模板占位符。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Canteen food-retention ledger check.
- [dsh-construction-doc-check](https://github.com/PerryLink/dsh-construction-doc-check) - 按项目资料归档要求检查缺失的必需资料类型、过期版本与空文件；只读文件夹与文件名，不读文档内容。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Project document archive check.
- [dsh-safety-ledger-check](https://github.com/PerryLink/dsh-safety-ledger-check) - 核对施工安全资格台账的培训学时、四个记录要素，以及特种作业证书有效期与作业时间的匹配。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Site safety-qualification ledger check.
- [dsh-payroll-audit](https://github.com/PerryLink/dsh-payroll-audit) - 按公开的社保、公积金与个人所得税参数核对工资表，结果分为 pass、pass_with_gaps、review、fail 四档。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Payroll parameter audit.
- [dsh-tender-requirements](https://github.com/PerryLink/dsh-tender-requirements) - 从招标文件提取截止时间、保证金、有效期、最高限价、投标文件组成与正副本份数；未找到的项也逐条报告，不省略。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Tender requirements extractor.
- [dsh-phocinae](https://github.com/PerryLink/dsh-phocinae) - 本地非生成式决策层：phocinae_ask 与 phocinae_gate 由小型决策模型返回带校准置信度的类型化裁决，并对无法回答的情况 fail-closed 升级。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Local non-generative decision layer.
- [dsh-excel-reconcile](https://github.com/PerryLink/dsh-excel-reconcile) - 按声明的主键连接两张表，按声明字段与容差比对，输出 Markdown 报告、JSON 结果与差异工作簿；只报告差异，不裁决对错。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Reconciles two spreadsheets on a declared key and reports differences within declared tolerances.
- [dsh-invoice-ledger](https://github.com/PerryLink/dsh-invoice-ledger) - 核对发票台账：按代码与号码识别重复、核对算式一致性、付款方不一致、日期异常与模板占位符，输出异常清单与工作簿。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Checks an invoice ledger for duplicates, arithmetic, payer mismatch, dates and placeholders.
- [dsh-table-ingest](https://github.com/PerryLink/dsh-table-ingest) - 把 .docx、.xlsx、.xlsm、.csv、.tsv 中的表格转换成规则核查器可读的 table JSON；识别不了时明确报告，不做猜测。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Converts document tables into the table JSON consumed by the rule checkers.
- [dsh-bid-health-check](https://github.com/PerryLink/dsh-bid-health-check) - 按招标要求逐条检查投标文件的响应位置，报告哪些要求看起来有应答、哪些匹配较弱、哪些未能定位；只报告差异，不判断是否实质满足。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Locates bid responses requirement by requirement without judging substantive compliance.
- [dsh-phone-inbox](https://github.com/PerryLink/dsh-phone-inbox) - 列出当前会话通过微信桥实际收到的附件，并按需将其中一个采纳到工作区。文档说明默认 `auto` 写入可在宿主文件服务拒绝后回退为 Node 直接写入；若要求宿主文件沙箱约束，应选择 `fs` 通道。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Session attachment inbox; auto writes may fall back to Node after host fs refusal. Use the fs channel to require host fs sandbox enforcement.
- [dsh-community-bench](https://github.com/PerryLink/dsh-community-bench) - 增加社区基准标签页，读取公开的、按任务条件计算的 registry，展示所有人看到的同一分数；不在本地计算分数。声明兼容 DSH 0.2.1-0 至 0.3.0。 / Community Bench tab backed by the public task-conditioned registry; no local scoring.
- [dsh-mindmap-live](https://github.com/SSShooter/dsh-mindmap-live) - 为 DSH Web 增加实时双向思维导图，基于 Mind Elixir：Agent 与用户共编同一棵树，改动即时互相同步，支持停靠分屏与全屏两种视图，并支持 PNG 导出和在桌面应用中打开。通过 dsh.bundle 清单安装。 / Adds a live, bidirectional mind map to DSH Web built on Mind Elixir, with docked and fullscreen views, PNG export and open-in-desktop; installs via a dsh.bundle manifest.
- [dsh-plugin-wsl-env](https://github.com/Big-Dao/dsh-plugin-wsl-env) - 把 Windows 版 DSH 桌面端会话放进 WSL 2 发行版运行：模型获得 POSIX 登录 shell 而非 PowerShell/cmd，文件直接读取发行版 ext4，GUI 终端在发行版内打开；受限命令在 bubblewrap + systemd 用户 scope 中运行，缺少 bubblewrap 时失败关闭。另提供侧边栏策略面板、denyReads 路径隐藏、`/wsl-doctor` 诊断命令和按会话自动选择环境。经 `dsh.bundle` 清单安装（npm `dsh-plugin-wsl-env`），声明 `engines.dsh >=0.4.0-rc.1`。 / Runs Windows DSH desktop sessions inside a WSL 2 distro with a POSIX login shell, direct ext4 file access, in-distro GUI terminals, and bubblewrap + systemd-user-scope sandboxing that fails closed when bubblewrap is missing; adds a sidebar policy panel, denyReads path hiding, `/wsl-doctor`, and per-session environment selection. Installs via the `dsh.bundle` manifest (npm `dsh-plugin-wsl-env`); declares `engines.dsh >=0.4.0-rc.1`.
- [dsh-undohaven](https://github.com/Antipas/undohaven/tree/main/packages/plugin) - 非官方第三方备份插件：在启动、定时及插件卸载时为 dsh 家目录生成 AES-256-GCM 加密快照，并在版本变化时固定升级前快照，用于回滚、救援（含 dsh 0.3.0 升级前）与跨机迁移；设置页显示状态和恢复命令，恢复在 dsh 退出后由 CLI 执行。声明 `dsh.bundle.patch`（`./cordis.patch.yml`）、`dsh.client` 与 `engines.dsh >=0.2.1-rc.5 <0.4.0`（v0.1.20，MIT）；安装：`dsh plugin --profile web add dsh-undohaven`。
- [ds-bot-token-usage](https://github.com/cyhano/ds-bot-token-usage) - DeepSeek Harness Web 的 Token 用量面板：从 Session 日志并叠加实时辅助模型调用重建小时 Token 账本并保存到本地 SQLite，提供今天按小时、7 天、30 天、12 周、12 个月与自定义范围、按模型堆叠走势、缓存命中率、输出 Token、调用次数、模型排行及模型/会话下钻（含占比环图、Token 类型拆分、用途列表与年度活跃热力图）；简体中文和英文界面，声明 `dsh.bundle.patch`（`cordis.patch.yml`）与 `engines.dsh` `^0.3.0-rc.4 || ^0.4.0-rc.1`，npm `ds-bot-token-usage`，已在 DSH 0.4.0-rc.1 测试。 / Token usage dashboard for DSH Web: rebuilds an hourly token ledger from Session logs and live auxiliary model calls into local SQLite, with today-hourly, 7-day, 30-day, 12-week, 12-month and custom ranges, model-stacked trends, cache hit rate, output tokens, call counts, model ranking, and model/session drilldowns (share ring, token-kind split, usage purpose, yearly activity heatmap); zh/en UI, declares `dsh.bundle.patch` (`cordis.patch.yml`) and `engines.dsh` `^0.3.0-rc.4 || ^0.4.0-rc.1`, npm `ds-bot-token-usage`, tested on DSH 0.4.0-rc.1.
- [task-passport](https://github.com/dongsheng123132/task-passport) - 通过带版本号的任务记录保存进度，支持打包为离线 TaskPack 并在另一台机器上导入。默认使用 U-King，也可用 `storeDirectory` 指定本地目录。作者报告在 DSH 0.2.1-rc.5 上完成验证。
- [dsh-evokit](https://github.com/edsml-jz2321/dsh-evokit) - 用配对实验和留出样本比较提示词、技能、代码及配置的改动，结合成本和延迟决定是否采用。通过 DSH 的 MCP 客户端和文件系统技能插件接入 Python 引擎。声明兼容 DSH `>=0.2.2-rc.1`，已在 Windows 验证。场景命令使用宿主权限，应仅运行可信项目。
- [Biz AI](https://github.com/ITC-cloud-soft/biz-ai) - 将业务系统接入 DSH，在员工会话中发送通知和审批卡片，并起草由人审核的提案。作者报告已在 DSH 0.2.2-rc.1 上测试。
- [dsh-clean-paste](https://github.com/DumiFlex/dsh-clean-paste) - 把大段粘贴内容存为工作区文件，给模型一段简短说明并限制读取量。声明兼容 DSH `>=0.2.2-rc.5 <0.5.0-0`。 / Turns large pastes into workspace files with a short description for the model and limited reads.
- [dsh-hwmon](https://github.com/DumiFlex/dsh-hwmon) - 在 DSH Web 中实时显示 GPU、CPU 与内存负载，支持 NVIDIA、AMD 和 Intel 显卡。声明兼容 DSH `>=0.2.0`。 / Live GPU, CPU and memory load in DSH Web.
- [Pixel Mascots](https://github.com/DumiFlex/pixel-mascots/tree/main/plugin) - 消息框上的像素动画吉祥物，会随对话状态变化，也支持用户自制的吉祥物。声明兼容 DSH `>=0.2.2-rc.3`。 / Animated pixel-art mascots on the message box that follow the state of your chats.

- [secure-ec-harness](https://github.com/okamoto53515606/secure-ec-harness) - 基于 AWS（CDK、Lambda、Aurora DSQL）与 Stripe Checkout 的游客结账店铺模板，通过内置技能完成初始设置、店面、商品与库存、订单与退货、发货、营销与故障处理，没有管理后台。声明 `dsh.bundle.patch` 与 `engines.dsh` `>=0.3.0-rc.5 <0.4.0`，并在 dsh 0.3.0-rc.5 上验证；MIT 许可。
- [ai-context-doctor](https://github.com/WJDdidi-1/ai-context-doctor) - 为仓库或历史会话实际读取的内容打分，在上下文窗口被灌满前预警，并写出 `.aiignore` 规则挡住最占空间的内容；侧栏面板跟随当前会话，显示一个当前分数。声明 `engines.dsh >=0.2.3-alpha.1`。 / Grades what a repository or a past session actually read, warns before it floods the context window, and writes the `.aiignore` rules that stop the worst of it; the sidebar panel follows the current conversation and shows one current score. Declares `engines.dsh >=0.2.3-alpha.1`.

- [dsh-plugin-example](https://github.com/WJDdidi-1/dsh-plugin-example) - 约 70 行、可供复制的插件示例：一个侧栏标签页、一个宿主端、一份 bundle 清单和能通过的前置检查。声明 `engines.dsh >=0.2.0`。 / A ~70-line plugin to copy from: one sidebar tab, a host half, a bundle manifest and a passing preflight. Declares `engines.dsh >=0.2.0`.

- [dsh-plugin-toolkit](https://github.com/WJDdidi-1/dsh-plugin-toolkit) - 面向插件作者的前置检查：按 npm 的方式打包插件、安装 tarball、导入加载器实际挂载的根导出并挂载面板，让漏写 `client.js` 的 `files` 列表或宿主会丢弃的 bundle 在发布前就失败；另含 `init`、`dev` 与 `release`。声明 `engines.dsh >=0.2.0`。 / Preflight for plugin authors: packs the plugin the way npm would, installs the tarball, imports the root export the loader mounts and mounts the panel, so a `files` list that forgets `client.js` or a bundle the host would drop fails before release; also `init`, `dev` and `release`. Declares `engines.dsh >=0.2.0`.


## 贡献

请阅读[中文贡献指南](CONTRIBUTING.zh.md)或[English guide](CONTRIBUTING.md)。提交条目时，请提供源码中 DSH 集成的具体证据。

## 许可证

本仓库采用 [CC0 1.0](LICENSE)。
