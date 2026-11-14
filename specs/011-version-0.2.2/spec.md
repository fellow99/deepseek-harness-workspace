# 规格说明 — 版本更新 0.2.2（rc.1 → rc.3 基线升级）

- **需求编号**：011-version-0.2.2（沿用 011 版本模块，不建新模块；用户口径笔误的 `101-version-0.2.2` 统一按工作区改号规范视为 `011-version-0.2.2`）
- **需求名称**：版本更新：0.2.2
- **日期**：2026-11-15
- **状态**：已确认

## 1. 概述

将 deepseek-harness 上游从 **`dsh-v0.2.2-rc.1`**（上一轮 v0.2.2 基线）升级到 **`dsh-v0.2.2-rc.3`**（最新
release，2026-11-13），并随之把四款封装壳 `dsh-desktop`、`dsh-desktop-hos`、`dsh-desktop-ark`、
`dsh-desktop-android` 的产品版本保持 **0.2.2**，基于 rc.3 重新制补丁 / 重建 / 重打 `v0.2.2` tag；
同步更新 `dsh-desktop-website` 版本展示与父工程 README 版本表。

deepseek-harness 已由用户手动切换到本地分支 `Branch_dsh-v0.2.2-rc.3`（tag `dsh-v0.2.2-rc.3`，
HEAD `38a6a5c965`，工作树干净）。**Git 分支不改动**（仅各壳按惯例重打 `v0.2.2` tag）。

## 2. 目标 / 非目标

### 目标
- dsh-desktop：基于 rc.3 重建 5 补丁、引脚 → `patches/dsh-v0.2.2-rc.3`、`pnpm i && npm run package` 重建、本地功能测试、回移 `v0.2.2` tag。
- dsh-desktop-hos：基于 rc.3 重建 13 补丁（3 个重锚）、引脚更新、重新编译构建（accept engines 告警/风险，用户确认 (a)）、回移 `v0.2.2` tag。
- dsh-desktop-ark / dsh-desktop-android：上游/工程引脚 rc.1→rc.3、清理中间产物、重打载荷、重新构建、回移 `v0.2.2` tag。
- dsh-desktop-website：版本展示同步 rc.3，回移 `v0.2.2` tag。
- 父工程 README / README_zh 版本表同步。

### 非目标
- 不改动 deepseek-harness 上游源码（只通过 patch 幂等适配）。
- 不新增功能、不重构壳工程逻辑。
- 不触网发布 / 不签名上传（用户确认，仅本地构建 + 本地 tag）。
- Android / 鸿蒙（ark、hos）**真机安装测试延后至次日**（用户确认）。

## 3. 发布要点评估与冲突结论（rc.1 之后 = rc.2 + rc.3）

- **rc.2（主力大版本，1568 提交）**：Git Worktree 审查、SubAgent/AgentTeam、Desktop 稳定/开发双通道；平台/插件层重构——`engines.node >= 24.9.0`（0.2.2 硬性要求）、Cordis Core 4.1.0、`apply_patch`、PTC 拆分、MCP 动态注册、Account/LiveShare/沙箱授权变更。
- **rc.3（6 提交 + 特性）**：实验性「DeepSeek 会话导入」插件 + Windows 桌面应用内更新修复。

### 冲突评估（已向用户汇报并确认）
| 编号 | 冲突/风险 | 结论 |
|---|---|---|
| 🔴 1 | `dsh-desktop-hos` 运行 Electron 37（Node ~22.17）< `engines.node >=24.9` | 用户选 **(a)** 按现状发，接受告警/兼容风险 |
| 🟠 2 | 插件生态（AgentTeam/tools/PTC/MCP）与 dsh-market 兼容 | 保留 market `1.73.14` 引脚，最小改动，待构建/测试验证 |
| 🟠 3 | Cordis Core 4.1.0 配置/持久化变化 | 壳嵌入层随构建回归验证 |
| 🟡 4 | ark 文档 Node v24.2.0 vs 实际 26.13.0；android stale 注释 v24.22.1 | 仅文档不一致，无碍构建 |
| 🟡 5 | 端侧能力受 0.2.2 工具/权限重构影响 | 按 `docs/能力对照清单.md` 回归 |

## 4. 补丁漂移与重锚结论（rc.1 → rc.3）

### 4.1 dsh-desktop（5 补丁）
| 补丁 | 目标文件 | rc.1→rc.3 漂移 | --check |
|---|---|---|---|
| dsh-disable-hmr | apps/cli/src/profile-boot.ts | DRIFT | OK（浮差，锚点仍匹配） |
| dsh-disable-native-picker | host/directory-picker-auto/src/resolve.ts | CLEAN | OK |
| dsh-disable-welcome-notice | ui-settings-models/{index,apply.client.spec}.ts | CLEAN | OK |
| dsh-sandbox-electron-node | sandbox/sandbox-local/src/index.ts | DRIFT | OK（浮差） |
| dsh-subprocess-electron-fallback | subprocess/subprocess-local/src/windows-job.ts | DRIFT | OK（浮差） |

> 5 个补丁全部 `git apply --check` 通过，未重写，仅目录复制到 `patches/dsh-v0.2.2-rc.3/`。

### 4.2 dsh-desktop-hos（13 补丁：10 沿用 + 3 重锚）
| 补丁 | 处置 | 说明 |
|---|---|---|
| dsh-extra-writable-roots | **重锚** | rc.3 重写：`import { relative }` → `{ delimiter, relative }`；`workspaceWritableRoots` 内联 `additional` 变量，追加 `...extraWritableRoots().map(canonicalPath)` |
| dsh-fs-write-bytes | **重锚** | rc.3 `fs/src/index.ts` 新增 `export { fsErrorFromErrno }`，hunk1 尾上下文改为此行 |
| dsh-rebrand | **重锚** | rc.3 `ui-conversation/locales.ts` 在 `hero.chooseWorkspace` 与 `session.hierarchy` 间新增 `header.more`，zh/en 两 hunk 补该上下文行 |
| 其余 10 个 | 沿用 | `--check` 全部通过（含漂移文件浮差应用） |

> 关键漂移点：rc.3 的 `fsio.ts` 引入 `fsErrorFromErrno` 统一错误转换并重构 `readFileAbortable`/`listingIoError`；`fs/src/index.ts` 新增 `fsErrorFromErrno` 导出；`fs/src/types.ts` 新增 `FS_ALREADY_EXISTS` 与 `FsError.name`。

## 5. 版本与引脚

| 工程 | 版本 | 本轮改动 |
|---|---|---|
| dsh-desktop | 0.2.2（沿用） | `build-dsh.mjs` patchDir → rc.3 |
| dsh-desktop-hos | 0.2.2 / versionCode 1100（沿用） | `build-dsh.mjs` patchDir → rc.3 |
| dsh-desktop-ark | 0.2.2 / versionCode 202（沿用） | `verify-upstream.mjs` EXPECTED_TAG、`assemble-payload.mjs` 提示 → rc.3 |
| dsh-desktop-android | 0.2.2 / versionCode 202（沿用） | `assemble-payload.mjs`、`package-payload.mjs`、workflow DSH_HARNESS_REF → rc.3 |
| dsh-desktop-website | 展示 0.2.2 / rc.3（沿用，仅 rc.1→rc.3 串） | index.html / index_zh.html / README |
| dsh-market | **1.73.14**（沿用，不升级） | — |

## 6. 验收标准（详见 test-cases.md）

- 四壳构建成功（desktop `npm run package`；hos/ark HAP 编译；android APK 编译），载荷 `@deepseek-ai/dsh` = 0.2.2-rc.3，产物版本 0.2.2。
- desktop 本地功能测试（API KEY / 工作区 / 对话 / 图片分析）通过；端侧能力按能力对照清单回归。
- android/ark/hos 真机测试延后。
- 各壳回移 `v0.2.2` tag；website/父 README 版本串同步 rc.3。
- 全部提交遵循 `git-commit` 技能 Conventional Commits；无 API KEY 落盘。

## 7. 风险与缓解

- **HOS engines 冲突**（Node 22.17 < 24.9）：用户确认接受；构建/启动若出现运行时异常则记录并上报，不强行掩盖。
- **补丁重锚风险**：3 个重锚补丁均以 `git apply --check` 校验；每个补丁应用后随构建验证，语义异常回查 rc.1 diff。
- **真机依赖**：android/ark/hos 真机测试延后，`hdc` / `adb` 设备状态次日确认。
- **market 兼容**：market 1.73.14 维持 rc.1 引脚，若构建/运行报不兼容再评估。
- **API KEY 安全**：仅用于本地功能测试，严禁写入任何提交/补丁/文档。
