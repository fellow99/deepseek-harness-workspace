# 实施计划 — 版本更新 0.4.0（需求 011-version-0.4.0）

> 配套 `spec.md`。执行顺序：上游确认 → desktop → hos → ark → android → website → 父工程 → CI → 测试（5 端）→ 审查 → 收尾。本轮基线 `dsh-v0.4.0-rc.1`，应用版本 0.4.0。用户已确认**全自动连续执行所有阶段**。

## 阶段一：准备与上游确认
- 确认 deepseek-harness `Branch_dsh-v0.4.0-rc.1` 工作树干净、HEAD 即 tag `dsh-v0.4.0-rc.1`（a27af8b272）。✅（已核实）
- rc.5→rc.1 增量冲突复核：6825 文件；desktop 4/7、hos 13/23 补丁目标漂移；壳代码 18 项破坏性 API 零命中；dsh-market 兼容；CUA 平台门/Node engines 无变化。✅（已核实，见 spec.md C0-C5）
- tag v0.4.0 不存在，无需移除。✅
- specs 改号：`101-version-0.3.0` → `011-version-0.3.0`（git mv）；更新 specs/README.md 索引。
- 依赖同步：上游 `pnpm install --frozen-lockfile`；dsh-market 维持 1.88.11。

## 阶段二：dsh-desktop（Windows Electron）
1. 清理中间文件：`out/`、`dsh-dist/`、`runtime/`、`.vite/`。
2. **补丁重建**：分析 `patches/dsh-v0.3.0-rc.5/` 6 补丁必要性（必要则重锚 / 无必要则删除）→ 新建 `patches/dsh-v0.4.0-rc.1/`。重点：`ui-settings-models`（welcome-notice 相关，上游 rc.1 有 "remove hardcoded 0.2 version from welcome notice" 提交，需评估补丁是否仍必要）、`sandbox-local`、`profile-context`（app-boot）。
3. `scripts/build-dsh.mjs` patchDir → `dsh-v0.4.0-rc.1`；package.json version → 0.4.0；README/CI pin 更新。
4. `npm run build:dsh` → `collect:dsh` → `fetch:runtime` → `npm run package`（或 make）；核对 exe 0.4.0 / dsh-dist 0.4.0-rc.1 / dshmarket 1.88.11。
5. 中风险核实：runProfile 薄入口定位、`agent/error` 事件保留、readSecret 接口。
6. 提交（Conventional Commits）→ tag v0.4.0。

## 阶段三：dsh-desktop-hos（Electron on HarmonyOS）
1. 清理中间文件：`build/`、`.hvigor/`、`oh_modules/`、`dsh-dist/`、旧 `dsh-dist.tar.gz`。
2. **补丁重建**：分析 `patches/dsh-v0.3.0-rc.5/` 10 补丁必要性 → 新建 `patches/dsh-v0.4.0-rc.1/`。重点：fs 原语类（fs-local/fs-sandbox/fs/file-operations）、session-persistence-jsonl（上游 SessionPersistence 接口变更）、webserver、sandbox/roots、rebrand、locale。
3. `collect-runtime` → `build-dsh` → `collect-dsh`（DSH_MARKET_VERSION 1.88.11）→ tar（`--format=ustar`）→ ohpm install → DevEco 6 debug 签名 HAP（0.4.0 / versionCode 1300）。
4. 中风险核实：preset YAML 缩进假设（静默失配）、admission 接口、assertClientCopyPatched 路径、workspace-picker slot 名。
5. 本地适配不提交：`AppScope/app.json5` bundleName（保持工作区现状，仅提交 versionCode/versionName 变更——注意拆分暂存）。
6. 提交 → tag v0.4.0。

## 阶段四：dsh-desktop-ark（ArkWeb + Node）
1. 清理中间文件：`build/`、`oh_modules/`、`.hvigor/`、`entry/build/`。
2. `verify-upstream.mjs` EXPECTED_TAG → `dsh-v0.4.0-rc.1`；`assemble-payload.mjs` pin/文案 → rc.1；DSH_MARKET_VERSION 维持 1.88.11。
3. 重置并构建未打补丁的上游 lib → `assemble-payload --deploy --apply`（垫片/物化期补丁锚点命中验证；attachment-local/fs-sandbox 源码已变，重点核实）→ `OHOS_CLT=D:/oh-workspace/deveco-studio-6 bash scripts/build-hap.sh --debug` → HAP（0.4.0 / versionCode 400）。
4. 签名：build-profile.json5 工作区已有 DevEco 自动签名材料（**不提交**）；如守卫要求 signing.debug.local.json 则按 0.3.0 先例处理。
5. 提交（排除 build-profile.json5 签名改动）→ tag v0.4.0。

## 阶段五：dsh-desktop-android（WebView + Node）
1. 清理中间文件：`build/`、`.gradle/`、`.kotlin/`、`app/build/`、`.cxx/`。
2. `assemble-payload.mjs` pin/文案 → rc.1；README/workflow → rc.1；market ref 维持 v1.88.11。
3. **字符串锚点核实/重建**：T-001（plugin-manager feature-detect）、INTL-SEGMENTER（llm-deepseek GRAPHEMES / terminal graphemes——源码未变但 TS 7.1 产物格式可能漂移）、T-004（fs-local/fs-sandbox export 行）。构建期断言先红即修。
4. `assemble-payload --deploy --apply` → `package-payload` → `gradlew :app:assembleFullRelease -PappVersionName=0.4.0 -PappVersionCode=400`（Android Studio JBR：d:\android-workspace\android-studio\）→ APK 0.4.0 / 400。
5. 提交 → tag v0.4.0。

## 阶段六：website 与父工程
1. website：index.html / index_zh.html / README.md 版本串 → 0.4.0 / dsh-v0.4.0-rc.1；提交 → tag v0.4.0。
2. 父工程：README.md / README_zh.md 版本表与状态行 → 0.4.0；specs/README.md 索引更新（011-version-0.3.0 改号 + 011-version-0.4.0 新增）；提交子模块指针（含 deepseek-harness rc.1、四壳、website）与 specs 收尾 → tag v0.4.0。

## 阶段七：CI 更新
- dsh-desktop `.github/workflows/ci.yml`（L46 clone tag）、`release.yml`（L11/L54/L56 默认 ref）→ `dsh-v0.4.0-rc.1`。
- dsh-desktop-android `.github/workflows/android-build.yml`（L52 DSH_HARNESS_REF + 注释）→ `dsh-v0.4.0-rc.1`。
- 随各壳提交一并入库（ci type 或 build type，按 git-commit 技能判定）。

## 阶段八：调试/测试（5 端全测）
- **Windows x64 本机**：安装/启动 → API KEY 设置（界面回填，零落盘）→ 创建工作区（沙箱内测试目录）→ 对话"介绍一下你自己" → 图片分析（红圆/绿方/蓝三角）→ 端侧能力自检（对照 `docs/能力对照清单.md`）。
- **Debian 12 x64（192.168.0.112）**：SSH 部署 deb 产物 → 同上四项 + 能力矩阵（Linux 桌面端新增"从应用菜单安装/修复/移除 dsh 终端命令"为 rc.1 新特性，纳入验证）。
- **Ubuntu 22.04.5 arm64（192.168.0.119）**：三仓对齐 → electron-forge make 全量（deb/rpm/zip aarch64）→ Xvfb + Playwright 自动化 → 四项端到端。
- **安卓真机**（已连数据线）：APK 安装 → 四项 + 能力矩阵（rg-emulation/mksh/PTY/JNI sharp 抽样）。
- **鸿蒙真机**（已连数据线）：HAP 安装 → 四项 + 能力矩阵（harmony 插件抽样）。
- Linux 登录方法：`D:\knowledge-base\机器\Windows+SSH+文件传输.md`。
- **安全检查**：测试 URL/用户/密码/凭证/API KEY 零落盘（报告一律占位符）；git 提交无敏感文件。

## 阶段九：代码审查与收尾
- `requesting-code-review` 提交多仓库 diff 审查 → `receiving-code-review` 逐项核实修复（Critical/Important 必修，Minor 记录）→ 复审。
- 回归确认产物版本、tag 对齐、无旧版本串残留、无敏感信息。
- 更新 REPORT/DEV_CHECKLIST/TEST_REPORT/tasks，最终父工程提交与 tag。

## 质量门禁

- 每次提交经 git-commit 技能（仅规定 type 前缀，Conventional Commits，≤72 字符祈使句）。
- 每工程完成后自审（构建脚本语法、产物元数据、补丁 apply、lsp_diagnostics）。
- 敏感信息（API KEY、签名凭据、机器凭证）零落盘；报告用占位符。
- 严禁 `--no-verify`；post-commit 钩子自动 codegraph sync。