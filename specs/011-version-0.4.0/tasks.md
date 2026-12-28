# 任务清单 — 版本更新 0.4.0（011-version-0.4.0）

> 基线 `dsh-v0.4.0-rc.1`，应用版本 0.4.0。tag v0.4.0 原本不存在，完成后新打。用户已确认全自动连续执行。

## 准备
- [x] P0 四个技能确认（git-commit / requesting-code-review / receiving-code-review / specs-based-devflow）
- [x] P1 rc.5→rc.1 增量冲突复核：6825 文件；desktop 4/7、hos 13/23 补丁目标漂移；壳代码 18 项破坏性 API 零命中；dsh-market 兼容；CUA/Node engines 无变化
- [x] P2 spec/plan/test-cases 创建；日志目录 logs/20261227-1
- [x] P3 specs 改号：101-version-0.3.0 → 011-version-0.3.0（git mv）
- [x] P4 specs/README.md 索引更新（0.3.0 改号 + 0.4.0 新增；计数与版本表对齐，审查修复）
- [x] P5 上游依赖同步（rc.1 node_modules 由 build:dsh 自动安装）

## deepseek-harness（上游基线）
- [x] U0 确认 Branch_dsh-v0.4.0-rc.1 工作树干净、HEAD==tag dsh-v0.4.0-rc.1（a27af8b272）

## dsh-desktop
- [x] D1 清理中间文件（out/dsh-dist/runtime/.vite）
- [x] D2 补丁必要性分析 + 重建 patches/dsh-v0.4.0-rc.1/（6 补丁；disable-hmr、disable-welcome-notice 重锚；其余 4 个原样迁移）
- [x] D3 build-dsh.mjs patchDir + package.json version 0.4.0 + package-lock 0.4.0 + README/CI pin → rc.1
- [x] D4 build:dsh + collect:dsh + fetch:runtime（CUA helper 0.4.0-rc.1 已物化）
- [x] D5 package 产出；核对 exe 0.4.0 / dsh-dist 0.4.0-rc.1 / dshmarket 1.88.11
- [x] D6 中风险核实（runProfile 薄入口 351B 有效、agent/error 事件保留、readSecret 接口保留）
- [x] D7 提交 20703d6（含审查修复 2f07417）+ 打 tag v0.4.0

## dsh-desktop-hos
- [x] H1 清理中间文件（build/.hvigor/oh_modules/dsh-dist/tar）
- [x] H2 补丁重建 patches/dsh-v0.4.0-rc.1/（10 补丁：welcome-notice 复用 desktop；fs-primitives/hardlink-to-rename/rebrand 重锚；其余 6 原样）
- [x] H3 build-dsh.mjs pin + AppScope version 0.4.0/versionCode 1300 + README/README_zh/AGENTS/CI pin
- [x] H4 collect-runtime → build-dsh → collect-dsh → tar(--format=ustar) → ohpm install → HAP（0.4.0 / 1300 / 450.9MB）
- [x] H5 中风险核实（preset/collect-dsh 构建通过；assertClientCopyPatched 守卫通过；workspace-picker 实测可用）
- [x] H6 提交 e7f1a0e（含审查修复 3ea2d04）+ 打 tag v0.4.0（本地 bundleName 适配未提交）

## dsh-desktop-ark
- [x] A1 清理中间文件（build/oh_modules/.hvigor/entry/build）
- [x] A2 verify-upstream EXPECTED_TAG + assemble-payload 提示串 → rc.1；AppScope versionCode 400/versionName 0.4.0；README/README_zh/AGENTS/CI
- [x] A3 上游干净重建（未打补丁 lib: build:lib:host/build:lib:client/build:web）→ assemble-payload --deploy --apply（垫片/锚点全部命中性通过）
- [x] A4 package-payload + build-hap.sh --debug → HAP（0.4.0 / 400 / 113MB）
- [x] A5 提交 5d12244 + 打 tag v0.4.0（build-profile.json5 本地签名改动未提交）

## dsh-desktop-android
- [x] AN1 清理中间文件（build/.gradle/.kotlin/app/build/.cxx）
- [x] AN2 assemble-payload 提示串 + README/README_zh/AGENTS/workflow → rc.1
- [x] AN3 字符串锚点核实（T-001 / INTL-SEGMENTER llm+terminal / T-004 fs-local+fs-sandbox 全部命中）
- [x] AN4 provision-cli 重投放（12 .so + 数据资产）+ assemble-payload --deploy --apply + package-payload
- [x] AN5 gradlew :app:assembleFullRelease -PappVersionName=0.4.0 -PappVersionCode=400 → APK 0.4.0/400（191MB）
- [x] AN6 提交 3110f6e + 打 tag v0.4.0

## website 与父工程
- [x] W1 dsh-desktop-website README/index.html/index_zh.html → 0.4.0/rc.1；提交 c7fbbff（含审查修复 68a6ad9）→ 打 tag v0.4.0
- [x] PARENT README.md/README_zh.md 版本表/状态行更新；子模块指针 + specs 收尾提交（8354028 / 58a1d6c）
- [x] PARENT-TAG 打 tag v0.4.0（审查修复后重打）

## CI 更新
- [x] CI1 dsh-desktop ci.yml/release.yml → dsh-v0.4.0-rc.1
- [x] CI2 dsh-desktop-android android-build.yml DSH_HARNESS_REF → dsh-v0.4.0-rc.1（hos/ark workflow 同步更新）

## 代码审查
- [x] R1 requesting-code-review 发起多仓库 diff 审查（2C+5I+3M）
- [x] R2 receiving-code-review 逐项核实并修复（Critical/Important 全部闭环）
- [x] R3 重打各仓库 tag v0.4.0；REVIEW_REPORT.md 记录

## 测试
- [x] T1 Windows x64 本机：四项基本功能 + 能力矩阵 ✅ 全部通过
- [ ] T2 Debian 12 x64（192.168.0.112）：⛔ 阻塞（测试机网络不可达，SSH 22 不通，本机网段 192.168.137.x）
- [ ] T3 Ubuntu 22.04.5 arm64（192.168.0.119）：⛔ 阻塞（同上）
- [x] T4 安卓真机：APK 安装 + 四项 + 能力矩阵 6/6 ✅（测试用同版本 fullDebug，结束恢复安装 release APK）
- [x] T5 鸿蒙真机：HOS（HAP 0.4.0/1300）+ ARK（HAP 0.4.0/400）四项 + 能力自检 ✅（ARK shell/grep 按已知边界）
- [x] T6 测试报告（TEST_REPORT.md / TEST_CHECKLIST.md；敏感信息零落盘）

## Bug 修复 / 回归
- [x] B1 构建期问题修复（hos ArkTS ohpm install、hardlink 补丁 import 修复、android CLI 资产重投放等，见 DEV_CHECKLIST）
- [x] B2 REPORT/DEV_CHECKLIST/TEST_REPORT 更新；最终父工程提交与 tag
