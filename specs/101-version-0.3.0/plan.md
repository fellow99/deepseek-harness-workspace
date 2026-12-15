# 实施计划 — 版本更新 0.3.0

> 配套 `spec.md`。执行顺序：先上游确认 → desktop → hos → ark → android → CI → website → 父工程 → 多平台测试 → 审查。

## 阶段划分

### 阶段一：准备与上游确认
- 确认 deepseek-harness `Branch_dsh-v0.3.0-rc.2` 工作树干净、HEAD 即 tag `dsh-v0.3.0-rc.2`。
- 冲突汇报与用户确认（C1 Node 决策 / C3 CI 对象 / 其余按先例）。

### 阶段二：dsh-desktop（桌面 Electron）
1. 清理中间文件：`out/`、`dsh-dist/`、`runtime/`、`.vite/`（gitignore 覆盖，但需物理删除）。
2. 补丁重锚：复制 `patches/dsh-v0.2.2-rc.3/` → `patches/dsh-v0.3.0-rc.2/`，对漂移文件重新生成补丁（`git diff` 手工重锚），`--reverse --check` 验证幂等。
3. `scripts/build-dsh.mjs` patchDir 更新为 `dsh-v0.3.0-rc.2`。
4. `package.json` version → 0.3.0。
5. `npm run build:dsh`（apply 6 补丁 + 构建）+ `collect-dsh` + `fetch-runtime`。
6. `npm run package` 产出安装包；核对 dsh-dist `@deepseek-ai/dsh` 版本 0.3.0-rc.2。
7. CI workflow（ci.yml/release.yml）dsh clone ref 更新。
8. 提交（git-commit 技能，Conventional Commits）→ 回移 tag v0.3.0。

### 阶段三：dsh-desktop-hos（Electron on HarmonyOS）
1. 清理中间文件：`build/`、`.hvigor/`、`oh_modules/`、`dsh-dist/`。
2. 补丁重锚（14 补丁，17 位点漂移；fs 原语/webserver 类逐个人工重锚）。
3. `build-dsh.mjs` patchDir 更新；`ohpm install` + pnpm 依赖恢复。
4. `build:dsh` → `collect-dsh` → 打 tar → DevEco 构建 HAP（版本 0.3.0 / versionCode 按既有公式）。
5. 提交 → tag v0.3.0。

### 阶段四：dsh-desktop-ark（ArkWeb + Node）
1. 清理中间文件：`build/`、`oh_modules/`、`.hvigor/`、`payload-stage`。
2. `verify-upstream.mjs` EXPECTED_TAG、`assemble-payload.mjs` 内 pin/提示文案 → rc.1。
3. `assemble-payload --deploy --apply`（验证运行时垫片命中）→ `package-payload`。
4. 构建 HAP（版本 0.3.0）→ 提交 → tag v0.3.0。

### 阶段五：dsh-desktop-android（WebView + Node）
1. 清理中间文件：`build/`、`.gradle/`、`.kotlin/`、`app/build/`、`payload-stage`。
2. `assemble-payload.mjs` / `package-payload.mjs` pin 与提示文案 → rc.1；android-build.yml `DSH_HARNESS_REF` → rc.1。
3. 引擎投放（维持 26.13.0，除非 C1 决策升级）。
4. `assemble-payload --deploy --apply` → `package-payload` → `gradlew :app:assembleFullRelease -PappVersionName=0.3.0 -PappVersionCode=300`。
5. 提交 → tag v0.3.0。

### 阶段六：website 与父工程
1. website：index.html / index_zh.html / README.md 版本串 0.2.2→0.3.0、dsh-v0.2.2-rc.3→dsh-v0.3.0-rc.2 → 提交 → tag v0.3.0。
2. 父工程：README.md / README_zh.md 版本表与状态行更新；子模块指针提交 → `git tag -d v0.2.2` → 重打 v0.2.2。

### 阶段七：多平台测试（Windows x64 本机 / Debian x64 / Ubuntu arm64 / 安卓真机）
- 基本功能四项：API KEY（零落盘）、创建工作区、对话、图片分析。
- 端侧能力按 `docs/能力对照清单.md` 矩阵（desktop 列为主，移动端抽样）。
- Linux arm64：192.168.0.119 `/data/pi-workspace` 打部署包 + Xvfb + Playwright 自动化（沿用 011 T3-T5 先例）。

### 阶段八：代码审查与收尾
- requesting-code-review（补丁重锚 / pin 更新 / README 变更）→ receiving-code-review 处理 → 修复提交。
- 回归确认：产物版本、无残留旧版本串、无 API KEY 落盘。
- specs/101 文档提交。

## 风险与对策

| 风险 | 对策 |
|---|---|
| hos fs 原语补丁重锚失败 | 逐补丁人工分析；必要时按上游新 fs API 重新实现，先汇报 |
| 补丁重锚引入行为回归 | 构建后先跑本地四项功能再提交 |
| Node engines 告警/失败 | C1 决策；若仅告警则记录 |
| arm64 构建内存不足 | 沿用 NODE_OPTIONS=8192 与 Xvfb 无头流程 |
| 远端测试机不可达 | 测试前 ping/ssh 探测，不通则记录并跳过 |

## 质量门禁

- 每次提交经 git-commit 技能（仅规定 type 前缀，Conventional Commits）。
- 每工程完成后自审（lsp_diagnostics / tsc --noEmit / gradlew lint 等按需）。
- 敏感信息（机器 IP 凭证、API KEY）零落盘；报告用占位符。
