# 规格说明 — 版本更新 0.3.0（需求 101-version-0.3.0）

> **需求编号**：101-version-0.3.0
> **需求名称**：版本更新：0.3.0
> **日期**：2026-12-13（首版，基线 rc.1）；2026-12-15 修订：基线 `dsh-v0.3.0-rc.2`；**2026-12-25 修订：基线升级为 `dsh-v0.3.0-rc.5`**
> **分支**：不改动（各壳工程回移 tag 除外；deepseek-harness 已由用户手工创建 `Branch_dsh-v0.3.0-rc.5`）

## 1. 背景

deepseek-harness 上游自 `dsh-v0.2.1-rc.3` 之后连续发布：

`dsh-v0.2.1-rc.4` → `dsh-v0.2.1-rc.5` → `dsh-v0.2.2-alpha.2/3` → `dsh-v0.2.2-rc.1..rc.5` → `dsh-v0.2.3-alpha.1..4` → `dsh-v0.3.0-alpha.1` → `dsh-v0.3.0-rc.1` → **`dsh-v0.3.0-rc.2`（本次基线）**

各壳工程（desktop / hos / ark / android / website）在 rc.1 轮已完成升级并打 tag=v0.3.0。本次需求：**移除各工程 tag=v0.3.0，将基线升级到 `dsh-v0.3.0-rc.2` 后重新打 tag=v0.3.0**。

上游 v0.3.0-rc.2 变化（rc.1 → rc.2，共 68 提交，摘自官方 release notes）：

- 新增：Computer Use（自动电脑操作）可在插件页「内置插件配置」中开启；提供 cua-mcp 官方模板（`dsh --profile cua-mcp` 直接启动）
- 修复：npm 发布的 Computer Use 辅助程序签名；兼容旧版 profile 中弃用的 `agents` 配置导致启动失败；会话面板展开行为非预期
- 其余为文档/CI/快照基线维护（无功能面变化）

上游 v0.3.0-rc.1 主要变化（摘自官方 release notes）：

- 新增：代码审阅页面、MCP/CLI 连接器（Linear/Notion/腾讯文档/飞书/企业微信/腾讯会议/钉钉）、Web 远程连接设置（二维码/登录链接/设备配对）、会话状态面板、会话已读/未读、DeepSeek 会话导入、语音输入、插件市场 Git 仓库来源、语音朗读/会话续跑/时间线/侧栏对话/IM（QQ/Telegram/飞书/Lark）实验插件
- 体验优化若干（会话面板、终端、搜索、性能等）
- 修复若干（ACP 诊断、LiveShare、配置保存、Windows 更新等）
- **Node.js 引擎要求提升为 `^24.22.3 || >=26.13.1`**（v0.2.3-alpha.2 起；exec-host 实验 daemon 硬编码 24.22.3）

## 2. 冲突评估（rc.5 增量复核，2026-12-25）

### C5 rc.2 → rc.5 变更 vs 各壳补丁/垫片位点交集

- 上游范围：`dsh-v0.3.0-rc.2..dsh-v0.3.0-rc.5` 共 109 提交 / 742 文件（含 docs/snapshots）；剔除文档/测试/快照后实质变更如下：
  - **rc.3**：Computer Use（CUA）插件默认启用（`cua/src/index.ts` `enabled` 默认 false→true、`offerSkill` 默认 true），CUA 预览虚拟指针与 macOS/Windows CUA 修复；Chat 模式限定 web_search/web_fetch（`chat.patch.yml` 新增 `working-directory-context`、`tool-registry-native` 行，web-app 依赖新增 `@deepseek-ai/dsh-working-directory-context`）；user-questions/approval 超时交互；vendor 版本维护。
  - **rc.4**：Bash 工具执行时接受省略 `description`（模型 schema 仍必填）。
  - **rc.5**：pwsh 工具执行时接受省略 `description`，改进前台命令超时转后台的状态显示。
- **desktop 6 个补丁目标文件**在 rc.2→rc.5 **零变更** → 复制 `patches/dsh-v0.3.0-rc.2/` → `patches/dsh-v0.3.0-rc.5/`，无需重锚。
- **hos 10 个补丁目标文件**唯一交集为根 `package.json`，仅 version 串 rc.2→rc.5，`postinstall` 行上下文未变 → 复制补丁目录，无需重锚。
- **ark/android 零源码补丁**：垫片/物化期补丁目标包（`fs-local`/`fs-sandbox`/`plugin-manager`/`attachment-local`/`node-pty`）源文件在 rc.2→rc.5 仅 package.json 版本串或零变更 → 构建期锚点断言兜底验证。
- **CUA 默认启用平台门**（已核对源码）：`cua.patch.yml` 中 `ui-cua` 行 `disabled: process.platform !== 'darwin' && process.platform !== 'win32'`；`cuaEnabled` 仅由 `ui-cua` 提供，`runtime-group` 在无 `cuaEnabled` 时过滤所有 inject 该服务的行。android/ark/hos 的非 darwin/win32 平台不挂载 CUA，无冲突；desktop Windows 按上游默认启用 CUA。
- **Node engines 要求**：rc.2→rc.5 未变化（`^24.22.3 || >=26.13.1`），维持 rc.1 轮决策（维持现状，实测）。
- **HOS preset 行补丁**（collect-dsh 按行 id 禁用/补齐）与 `src-main/main.js` 运行期行表不依赖 rc.3 新增行，`chat.patch.yml` 新行在 HOS 上保留（`tool-registry-native` 依赖已随 web-app dependencies 物化）。
- **结论：无破坏性冲突，无需上报阻断；补丁零重锚。**

## 2. 冲突评估（rc.2 增量复核，2026-12-15）

### C0 rc.1 → rc.2 变更 vs 各壳补丁位点交集（本次关键复核）

对 `dsh-v0.3.0-rc.1..dsh-v0.3.0-rc.2`（68 提交、4112 文件，剔除 docs/snapshots/.agents 后 1892 文件）与 dsh-desktop/dsh-desktop-hos 全部补丁目标文件求精确交集：

- **唯一交集为根 `package.json`**：变更内容为 version 串 0.3.0-rc.1→rc.2、`test:approval-policy` 脚本扩充、删除 3 个 verify 脚本与 `dsh-cua-bundle` devDep。hos 的 `dsh-disable-lefthook-postinstall.patch` 修改的 `postinstall` 行上下文**未变，补丁可原样应用**；desktop 的 6 个补丁目标文件在 rc.2 **零变更**。
- **结论：补丁无需重锚**。流程：复制 `patches/dsh-v0.3.0-rc.1/` → `patches/dsh-v0.3.0-rc.2/`，更新构建脚本 patchDir/pin，构建期 `git apply` 幂等校验兜底。
- C1（Node engines）：rc.2 未变更 engines 要求，维持 rc.1 轮决策（维持现状，实测）。
- C3（CI 对象）：与 rc.1 轮相同，仅 ref 值升 rc.2。
- C2a 补丁必要性决策：rc.2 下所有补丁仍然必要（目标文件零变更），全部保留。

### C1 Node 引擎要求 vs 各壳内嵌 Node（rc.1 轮已决策：维持现状）

上游 engines 要求 `^24.22.3 || >=26.13.1`，各壳内嵌运行时现状：

| 壳 | 内嵌 Node | 满足要求？ |
|---|---|---|
| dsh-desktop | Electron 43 内置 Node 24.17.0 | ❌（差 24.22.3） |
| dsh-desktop-hos | harmonypc-electron（Electron 37）Node 22.17 | ❌（远低于；且 harmonypc-electron 不在本次涉及工程） |
| dsh-desktop-ark | 进程内 libnode v24.2.0 | ❌（远低于） |
| dsh-desktop-android | 进程内 libnode v26.13.0 small-icu | ❌（差 26.13.1 一个补丁） |

- 该要求主要服务于 exec-host 实验 daemon；各壳均为进程内 Host 架构，engines 为声明性约束，实际功能影响预计有限，但 pnpm install 阶段可能告警。
- 决策选项：① 维持现状构建，实测后再定是否升级内嵌 Node；② 升级各壳内嵌 Node（android 引擎需 26.13.1+ 新归档、ark 需 libnode 24.22.3+、hos 需动 harmonypc-electron——超出本次范围）。

### C2 补丁漂移（流程性，工作量已知）

- dsh-desktop：6 个补丁中 5 个目标文件在 rc.1 已变更（仅 `runner-launch.ts` 未变）→ 新建 `patches/dsh-v0.3.0-rc.2/` 重新锚定。
- dsh-desktop-hos：14 个补丁覆盖 17 个文件位点已变更（fs/session/webserver/sandbox/locale 等）→ 重锚工作量大，个别补丁（fs 原语类）可能需重新设计。
- dsh-desktop-android / dsh-desktop-ark：无源码补丁，改用运行时垫片与字符串补丁（flock/sharp/fs 原语/undici/cordis 覆盖层），需在构建期逐验命中性。

### C3 CI 更新对象确认

用户原文称 "pi-desktop、pi-desktop-android 子工程"。本工作区对应 `dsh-desktop`（ci.yml/release.yml）与 `dsh-desktop-android`（android-build.yml），二者为仅有的带 GitHub Actions workflow 的壳工程。按 dsh-* 处理，workflow 中 `DSH_HARNESS_REF`：`dsh-v0.2.2-rc.3` → `dsh-v0.3.0-rc.2`。

### C2a 补丁必要性决策（用户 2026-12-13 确认）

补丁漂移处理原则：**先分析补丁是否仍有存在必要——必要则修复漂移（重新锚定），无必要则删除**。

### C4 父工程 tag 重打

各工程 tag `v0.3.0`（父工程 + 四壳 + website）在 rc.1 轮已打。本次流程：更新前 `git tag -d v0.3.0`，完成提交后在**新提交**重打 tag `v0.3.0`。

## 3. 范围

| 工程 | 动作 |
|---|---|
| deepseek-harness | 确认 `Branch_dsh-v0.3.0-rc.5`（tag 已存在）状态，无需改动代码 |
| dsh-desktop | 清理 → **补丁必要性分析**（必要则重锚 / 无必要则删除）→ build-dsh.mjs pin → 构建 → 版本 0.3.0 → tag v0.3.0 |
| dsh-desktop-hos | 清理 → **补丁必要性分析**（必要则重锚 / 无必要则删除）→ build-dsh.mjs pin → 依赖恢复 → collect-dsh → HAP 构建 → 版本 0.3.0 → tag v0.3.0 |
| dsh-desktop-ark | 清理 → pin 更新（verify-upstream/assemble-payload）→ assemble-payload → package-payload → HAP 构建 → 版本 0.3.0 → tag v0.3.0 |
| dsh-desktop-android | 清理 → pin 更新（脚本 + workflow）→ assemble-payload → package-payload → assembleFullRelease（versionCode 300）→ tag v0.3.0 |
| dsh-desktop-website | 各端构建完成后更新 index.html/index_zh.html/README.md 版本串 → 提交 → tag v0.3.0 |
| 父工程 | 更新 README.md/README_zh.md 版本信息 → 提交子模块指针与收尾 → 删除并重打 tag v0.3.0 |
| CI | dsh-desktop ci.yml/release.yml、dsh-desktop-android android-build.yml 的 dsh ref 升 `dsh-v0.3.0-rc.2` |

## 4. 排除项

- 鸿蒙真机测试暂缓（用户明确）。
- harmonypc-electron / dsh-market / dsh-plugins 不动（除非 C1 决策触及其升级）。
- 不改动 Git 分支（除各壳回移 tag 所需的 tag 操作）。

## 5. 验收标准

- 四个壳应用版本均为 0.3.0，dsh 基线均为 `dsh-v0.3.0-rc.5`。
- 各壳构建产物可产出（Electron 安装包 / HAP / APK），版本元数据正确。
- 基本功能四项通过：API KEY 设置、创建工作区、对话、图片分析（Windows x64 / Debian x64 / Ubuntu arm64 / 安卓真机）。
- 端侧环境能力按 `docs/能力对照清单.md` 矩阵测试。
- 文档（website/父 README）版本信息一致；无敏感信息落盘。
