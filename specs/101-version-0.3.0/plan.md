# 实施计划 — 版本更新 0.3.0（rc.5 轮，需求 101-version-0.3.0）

> 配套 `spec.md`。执行顺序：上游确认 → 清理旧 tag → desktop → hos → ark → android → website → 父工程 → 测试 → 审查 → 收尾。本轮基线 `dsh-v0.3.0-rc.5`，应用版本维持 0.3.0。

## 阶段一：准备与上游确认
- 确认 deepseek-harness `Branch_dsh-v0.3.0-rc.5` 工作树干净、HEAD 即 tag `dsh-v0.3.0-rc.5`（42235f1263）。
- rc.2→rc.5 增量冲突复核：109 提交；desktop 6 补丁目标文件零变更、HOS 仅根 package.json version 变化、垫片锚点目标无实质变化；CUA 默认启用的平台门已核实。
- 删除父工程 + 四壳 + website 的旧本地 tag `v0.3.0`。
- 依赖同步：上游 `pnpm install --frozen-lockfile`；工作区 dsh-market=1.88.11，各端 market pin/CI 统一到 1.88.11。

## 阶段二：dsh-desktop（Windows Electron）
1. 清理中间文件：`out/`、`dsh-dist/`、`runtime/`、`.vite/`。
2. 复制 `patches/dsh-v0.3.0-rc.2/` → `patches/dsh-v0.3.0-rc.5/`（6 补丁，无需重锚）。
3. `scripts/build-dsh.mjs` patchDir → rc.5；新增 `scripts/stage-cua-windows.mjs`（从官方 npm `@deepseek-ai/dsh-cua-windows@<上游版本>` 校验并物化 Windows helper，避免 CUA 默认启用后 `cua-windows` 激活失败）并在 build:dsh 中调用；`mkdirSync(dsh-dist)` 修复干净检出复制 host-launcher 失败。
4. `npm run build:dsh` → `collect:dsh` → `fetch:runtime`（pnpm 经 npm `@pnpm/win-x64@9.15.9` 恢复）→ `npm run package`；核对 exe 0.3.0 / dsh-dist 0.3.0-rc.5 / dshmarket 1.88.11。
5. CI/workflows + profiles + README pin 更新到 rc.5 / market 1.88.11；提交（Conventional Commits）→ tag v0.3.0。

## 阶段三：dsh-desktop-hos（Electron on HarmonyOS）
1. 清理中间文件：`build/`、`.hvigor/`、`oh_modules/`、`dsh-dist/`、旧 `dsh-dist.tar.gz`。
2. 复制补丁目录 → `dsh-v0.3.0-rc.5/`（10 补丁，无需重锚）。
3. `collect-runtime`（临时还原本地签名 bundleName 以过守卫，随后恢复本地未提交签名适配）→ `build-dsh` → `collect-dsh`（DSH_MARKET_VERSION 1.88.11）→ tar（`--format=ustar`）→ ohpm install → DevEco 6 debug 签名 HAP（0.3.0 / versionCode 1200）。
4. 提交（不含本地 AppScope/app.json5）→ tag v0.3.0。

## 阶段四：dsh-desktop-ark（ArkWeb + Node）
1. 清理中间文件：`build/`、`oh_modules/`、`.hvigor/`、`entry/build/`。
2. `verify-upstream.mjs` EXPECTED_TAG / `assemble-payload.mjs` 提示文案 / workflow → rc.5；DSH_MARKET_VERSION → 1.88.11。
3. 重置并构建未打补丁的上游 lib（避免 HOS patch 污染零补丁壳）→ `assemble-payload --deploy --apply`（垫片/物化期补丁锚点命中）→ `OHOS_CLT=D:/oh-workspace/deveco-studio-6 bash scripts/build-hap.sh --debug` → HAP（0.3.0 / versionCode 300；本机无 ark 签名材料，产出 unsigned HAP）。
4. 提交 → tag v0.3.0。

## 阶段五：dsh-desktop-android（WebView + Node）
1. 清理中间文件：`build/`、`.gradle/`、`.kotlin/`、`app/build/`、`.cxx/`。
2. `assemble-payload.mjs` / README / workflow pin → rc.5，market ref → v1.88.11；`provision-cli --check` 校验 12 .so + CLI 数据资产（从上一版载荷恢复 build/cli-assets）。
3. `assemble-payload --deploy --apply` → `package-payload` → `gradlew :app:assembleFullRelease -PappVersionName=0.3.0 -PappVersionCode=300`（Android Studio JBR）→ APK 0.3.0 / 300。
4. 提交 → tag v0.3.0。

## 阶段六：website 与父工程
1. website：index.html / index_zh.html / README.md → rc.5；纠正 Android 摘要与延后验证状态；提交 → tag v0.3.0。
2. 父工程：README.md / README_zh.md 版本表与状态行 → rc.5；提交子模块指针（含 dsh-market b18dda7、deepseek-harness rc.5）与 specs 收尾 → 重打 tag v0.3.0。

## 阶段七：调试/测试
- Windows x64 本机：API KEY 设置（界面回填，零落盘）、创建工作区（browse 选择测试目录）、对话、图片分析（红圆/绿方/蓝三角）、端侧能力自检（文件创建/读取/列目录/shell/搜索/删除）。
- Debian 12 x64 / Ubuntu 22.04.5 arm64 / 安卓真机 / 鸿蒙真机：按用户要求暂缓。
- 安全检查：文档/日志/提交中零密钥值与凭证落盘。

## 阶段八：代码审查与收尾
- `requesting-code-review` 提交多仓库 diff 审查 → `receiving-code-review` 逐项核实修复（Critical/Important 必修）→ 复审。
- 回归确认产物版本、tag 对齐、无旧版本串、无敏感信息。
- 更新 REPORT/DEV_CHECKLIST/TEST_REPORT/tasks，最终父工程提交与 tag。

## 质量门禁

- 每次提交经 git-commit 技能（仅规定 type 前缀，Conventional Commits）。
- 每工程完成后自审（构建脚本语法、产物元数据、补丁 apply）。
- 敏感信息（API KEY、签名凭据、机器凭证）零落盘；报告用占位符。
