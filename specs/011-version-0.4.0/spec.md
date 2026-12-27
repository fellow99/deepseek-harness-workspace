# 规格说明 — 版本更新 0.4.0（需求 011-version-0.4.0）

> **需求编号**：011-version-0.4.0
> **需求名称**：版本更新：0.4.0（deepseek-harness 更新到 dsh-v0.4.0-rc.1）
> **日期**：2026-12-27
> **分支**：不改动（deepseek-harness 已由用户手工切换 `Branch_dsh-v0.4.0-rc.1`，HEAD==tag `dsh-v0.4.0-rc.1`）
> **编号说明**：按 constitution C5，版本需求使用 `011-version-*`；原 `101-version-0.3.0` 已改号 `011-version-0.3.0`。

## 1. 背景

deepseek-harness 上游自 `dsh-v0.3.0-rc.5` 之后发布：

`dsh-v0.4.0-alpha.1`（12-23）→ `dsh-v0.4.0-alpha.2`（12-26）→ `dsh-v0.4.0-alpha.3`（12-26）→ **`dsh-v0.4.0-rc.1`（12-26，本次基线，当前最新版）**

各壳工程（desktop / hos / ark / android / website）当前版本 0.3.0，基线 `dsh-v0.3.0-rc.5`。本次需求：**基线升级到 `dsh-v0.4.0-rc.1`，应用版本升 0.4.0，完成后打 tag=v0.4.0**。

> 注：用户原描述"之前已打 tag=v0.4.0，现移除再重打"——经核查本地与远程均不存在 v0.4.0 tag（最新为 v0.3.0），移除步骤为空操作，直接新打。

上游 v0.4.0-rc.1 主要变化（摘自官方 release notes，覆盖 0.3.0-rc.5 以来全部变更）：

- **新增**：会话全文搜索（侧边栏，接入模型搜索工具）；辅助模型配置（标题/翻译/时间线/自动审查按任务选模型）；工作区支持配置多个本地目录
- **体验优化**：长会话流畅度、停止后排队消息恢复、后台任务列表、聊天引用、CUA 键鼠改进、插件管理双栏导航、MCP 导入来源扩展、侧栏 PDF/Office 预览、CodeMirror 文件预览等
- **修复**：Fork 子代理上下文、DeepSeek 低像素预算图片画质、Windows CUA 多显示器偏移、Windows 并发 Session 创建、桌面端更新重启超时/渠道订阅丢失、Windows Python SDK 非系统盘启动等
- **开发者破坏性变更（18 项）**：Cordis 服务键分隔符 `.`→`:`（兼容旧写法）；`ctx.on()/once()` 第三参仅接受 EventOptions 对象（布尔简写移除，两参回调不受影响）；`agents.create` 代 `AgentLoop.create`；Agent 启动接口 → `AgentFactory.start`；移除 `agentCarrier`/`parentAgentOptionsForDelegation`；`agent/request-finish` 代 `agent/request-error`；Session fork 接口重构；`workspace/session-stop` 参数调整；移除 workflow/Ralph 工具；移除子代理结构化输出协议；移除 `@deepseek-ai/dsh-agent-tool-presentation`；MessageSourceMap 来源调整；Forge 拆六子服务；桌面凭据文件无效处理；PTC 统一 `scoped-repl`；SessionPersistence 新增 capabilities/reserveDeletion；压缩/输出上限调整；默认 TS 编译器 7.1
- **vendor**：cordis 4.3.0、pi-ai 1.11.0 等
- **Node engines**：维持 `^24.22.3 || >=26.13.1`（与 0.3.0 轮相同）

## 2. 冲突评估（rc.5 → rc.1，2026-12-27）

### C0 上游变更规模 vs 各壳补丁/垫片位点交集

上游 `dsh-v0.3.0-rc.5..dsh-v0.4.0-rc.1` 共 **6825 文件变更**。与补丁目标文件精确交集：

- **dsh-desktop（6 补丁 / 7 目标文件）**：**4 个目标文件被上游变更**——`packages/boot/app-boot/src/profile-context.ts`、`packages/client/ui-settings-models/src/client/index.ts`、`packages/client/ui-settings-models/tests/apply.client.spec.ts`、`packages/sandbox/sandbox-local/src/index.ts` → 需重建 `patches/dsh-v0.4.0-rc.1/`（重锚）。
- **dsh-desktop-hos（10 补丁 / 23 目标文件）**：**13 个目标文件被上游变更**——根 `package.json`、`attachment-local/src/store.ts`、`ui-conversation`×2、`ui-primitives/src/client/index.ts`、`ui-settings-models`×2、`fs-exec-host/src/index.ts`、`fs-sandbox/src/index.ts`、`webserver/src/index.ts`、`sandbox/src/roots.ts`、`session-persistence-jsonl/src/index.ts`、`file-operations/src/index.ts` → 需重建 `patches/dsh-v0.4.0-rc.1/`（重锚工作量较大，含 fs 原语类与 session-persistence 补丁）。
- **dsh-desktop-ark / dsh-desktop-android（零源码补丁，运行时垫片 + 物化期字符串补丁）**：垫片目标包中 `attachment-local/src/store.ts`、`fs-sandbox/src/index.ts` 源码有变更；`fs-local` 仅 package.json/locale 变更；node-pty 无变更。字符串锚点（T-001 plugin-manager feature-detect、INTL-SEGMENTER llm/terminal、T-004 fs-local/fs-sandbox export 行）针对**构建产物**——源码未变但 rc.1 默认 TS 编译器换 7.1，产物格式可能漂移；构建期断言会显式报错（"断言先红，不会静默出包"），届时修锚点。

### C1 壳工程自有代码 vs 18 项破坏性变更（全量扫描结论）

四个壳工程自有代码（src/electron/entry/app/payload/plugins/profiles/scripts）对 18 项破坏性变更所列 API **全部零命中**：

- `AgentLoop.create`/`AgentFactory`/`agents.create`/`agentCarrier`/`parentAgentOptionsForDelegation`/`agent/request-error`/`dsh-agent-tool-presentation`/`MessageSourceMap`/`session-stop`/`fork`/`scoped-repl`/`reserveDeletion`/workflow/Ralph 工具调用：0 命中
- `ctx.on()` 调用全部为两参形式（无布尔第三参）→ cordis 4.3.0 EventOptions 变更**不影响**
- `remote.credentials` 点分服务键：历史写法兼容（上游明确）
- hos 禁用表 `workflow-ptc`/`tool-workflow`：按 id 文本禁用机制，上游移除后自动 no-op（安全，建议清理死条目）
- 壳插件工具注册一律走 `defineTool` + `ctx.tools.register` 原生路径，不依赖被移除的 tool-presentation 包

**结论：无"直接坏"的破坏性冲突。**

### C2 dsh-market 插件兼容性

- 运行时零 `@deepseek-ai/dsh-*` 硬依赖（全部 peer/dev + 结构化类型 `ctx.get()` 可选获取，fail-open 降级）
- cordis 4.3.0 满足 peer `^4.0.1`；`engines.dsh >=0.1.0-rc.7` 覆盖 0.4.0-rc.1
- 客户端 `ctx.on('theme/change', cb)` / `ctx.on('command/executed', cb)` 均为两参形式 → 兼容
- **结论：兼容，无需改动**（dsh-market 不在本次涉及工程列表，维持 pin 1.88.11）

### C3 CUA 平台门 / Node engines / 配置适配

- **CUA 平台门**：rc.1 无变化（`ui-cua` 仍 `disabled: platform !== 'darwin' && !== 'win32'`）→ hos/ark/android 不挂载 CUA，无冲突；desktop Windows 按上游默认启用
- **Node engines**：无变化（`^24.22.3 || >=26.13.1`），维持 0.3.0 轮决策（各壳内嵌 Node 不满足声明要求但为进程内 Host 架构，engines 属声明性约束；维持现状构建，实测验证）
- **newFilePreview**：rc.1 起该字段不再生效（profile 仍可加载）——各壳 profiles **未使用**，无需适配
- **自定义压缩/输出上限配置**：各壳 profiles **无**自定义 compaction 配置，无需适配
- **workspace-client-environments**（多目录工作区）：hos `harmony-plugin-workspace-picker` 仅注入 `conversation.hero.workspace.directoryFlow` slot（目录流替换），未消费 `workspace/follow` 流、未实现 `IWorkspaces`/`UiWorkspace`、未注册 `workspace.rename` → 不受影响（构建期/运行期核实 slot 名未变）

### C4 中风险核实项（构建/运行期逐项验证）

1. 四壳 `runProfile`/`profile-boot` 薄入口启发式定位（对构建产物命名/体积/导出面的耦合）
2. hos `patchAgentPresetsRuntime()` preset YAML 精确缩进假设（**静默失配风险**——无构建期报错，运行期才暴露）
3. android `webserver/entry-url` 同步 emit 收集语义
4. hos `ctx.connection.authentication.authenticate` admission 接口
5. desktop/hos `dsh-host-authentication-desktop` 的 `readSecret` 选项接口（内存闭包，不落盘）
6. `agent/error`/`agent/status`/`session/event` 事件在 rc.1 仍保留（壳通知/状态转发依赖）
7. hos `assertClientCopyPatched()` 前端文案守卫的固定包路径
8. ark/android `assemble-payload`/`smoke-payload` 的固定 dsh 包路径

### C5 tag 处理

各工程 tag `v0.4.0` **当前不存在**（本地+远程核查），无需移除；完成提交后直接新打 tag `v0.4.0`（父工程 + 四壳 + website）。

## 3. 范围

| 工程 | 动作 |
|---|---|
| deepseek-harness | 确认 `Branch_dsh-v0.4.0-rc.1`（HEAD==tag）状态，无需改动代码 |
| dsh-desktop | 清理 → **补丁重建** `patches/dsh-v0.4.0-rc.1/`（4/7 目标文件漂移，重锚）→ build-dsh.mjs pin → 构建 → 版本 0.4.0 → 提交 → tag v0.4.0 |
| dsh-desktop-hos | 清理 → **补丁重建** `patches/dsh-v0.4.0-rc.1/`（13/23 目标文件漂移，重锚）→ pin 更新 → collect-dsh → HAP 构建（0.4.0 / versionCode 1300）→ 提交 → tag v0.4.0 |
| dsh-desktop-ark | 清理 → pin 更新（verify-upstream EXPECTED_TAG / assemble-payload）→ 锚点核实 → assemble-payload → HAP 构建（0.4.0 / versionCode 400）→ 提交 → tag v0.4.0 |
| dsh-desktop-android | 清理 → pin 更新（脚本 + workflow）→ 字符串锚点核实/重建 → assemble-payload → APK（0.4.0 / versionCode 400）→ 提交 → tag v0.4.0 |
| dsh-desktop-website | 各端构建完成后更新 index.html/index_zh.html/README.md 版本串 → 提交 → tag v0.4.0 |
| 父工程 | 更新 README.md/README_zh.md 版本信息 → specs 改号（101→011）→ 提交子模块指针与收尾 → tag v0.4.0 |
| CI | dsh-desktop ci.yml/release.yml、dsh-desktop-android android-build.yml 的 dsh ref 升 `dsh-v0.4.0-rc.1` |

## 4. 排除项

- harmonypc-electron / dsh-market / dsh-plugins 不动（dsh-market 兼容性已评估通过，维持 pin 1.88.11）。
- 不改动 Git 分支（deepseek-harness 分支由用户手工管理）。
- 本地签名适配（hos `AppScope/app.json5` bundleName、ark `build-profile.json5` signingConfigs）**不提交**（含敏感凭据，严禁入库）。

## 5. 验收标准

- 四个壳应用版本均为 0.4.0，dsh 基线均为 `dsh-v0.4.0-rc.1`。
- 各壳构建产物可产出（Electron 安装包 / HAP / APK），版本元数据正确（android/ark versionCode 400，hos versionCode 1300）。
- 基本功能四项通过：API KEY 设置、创建工作区、对话、图片分析（**全部 5 端**：Windows x64 / Debian 12 x64 / Ubuntu 22.04.5 arm64 / 安卓真机 / 鸿蒙真机）。
- 端侧环境能力按 `docs/能力对照清单.md` 矩阵测试。
- 文档（website/父 README）版本信息一致；无敏感信息落盘（测试 URL/用户/密码/凭证一律占位符）。
- 代码审查（requesting/receiving-code-review）Critical/Important 项闭环。