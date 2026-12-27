# 任务清单 — 版本更新 0.4.0（011-version-0.4.0）

> 基线 `dsh-v0.4.0-rc.1`，应用版本 0.4.0。tag v0.4.0 当前不存在，完成后新打。用户已确认全自动连续执行。

## 准备
- [x] P0 四个技能确认（git-commit / requesting-code-review / receiving-code-review / specs-based-devflow）
- [x] P1 rc.5→rc.1 增量冲突复核：6825 文件；desktop 4/7、hos 13/23 补丁目标漂移；壳代码 18 项破坏性 API 零命中；dsh-market 兼容；CUA/Node engines 无变化
- [x] P2 spec/plan/test-cases 创建；日志目录 logs/20261227-1
- [x] P3 specs 改号：101-version-0.3.0 → 011-version-0.3.0（git mv）
- [ ] P4 specs/README.md 索引更新（0.3.0 改号 + 0.4.0 新增）
- [ ] P5 上游 `pnpm install --frozen-lockfile`（rc.1 依赖同步）

## deepseek-harness（上游基线）
- [x] U0 确认 Branch_dsh-v0.4.0-rc.1 工作树干净、HEAD==tag dsh-v0.4.0-rc.1（a27af8b272）

## dsh-desktop
- [ ] D1 清理中间文件（out/dsh-dist/runtime/.vite）
- [ ] D2 补丁必要性分析 + 重建 patches/dsh-v0.4.0-rc.1/（重点：welcome-notice 是否仍必要、sandbox-local、profile-context）
- [ ] D3 build-dsh.mjs patchDir + package.json version 0.4.0 + README/CI pin → rc.1
- [ ] D4 build:dsh + collect:dsh + fetch:runtime
- [ ] D5 package/make 产出安装包；核对 exe 0.4.0 / dsh-dist 0.4.0-rc.1 / dshmarket 1.88.11
- [ ] D6 中风险核实（runProfile 入口、agent/error 事件、readSecret 接口）
- [ ] D7 提交 + 打 tag v0.4.0

## dsh-desktop-hos
- [ ] H1 清理中间文件（build/.hvigor/oh_modules/dsh-dist/tar）
- [ ] H2 补丁必要性分析 + 重建 patches/dsh-v0.4.0-rc.1/（重点：fs 原语类、session-persistence-jsonl、webserver、rebrand）
- [ ] H3 build-dsh.mjs pin + version 0.4.0/versionCode 1300 + README/CI/AGENTS pin 更新
- [ ] H4 collect-runtime → build-dsh → collect-dsh → tar → ohpm install → HAP（0.4.0 / 1300）
- [ ] H5 中风险核实（preset YAML 缩进、admission 接口、assertClientCopyPatched、workspace-picker slot）
- [ ] H6 提交（排除本地 bundleName 适配）+ 打 tag v0.4.0

## dsh-desktop-ark
- [ ] A1 清理中间文件（build/oh_modules/.hvigor/entry/build）
- [ ] A2 verify-upstream EXPECTED_TAG + assemble-payload pin/文案 → rc.1；versionCode 400/versionName 0.4.0
- [ ] A3 重置上游 lib → assemble-payload --deploy --apply（锚点命中验证，重点 attachment-local/fs-sandbox）
- [ ] A4 build-hap.sh --debug → HAP（0.4.0 / 400）
- [ ] A5 提交（排除 build-profile.json5 签名改动）+ 打 tag v0.4.0

## dsh-desktop-android
- [ ] AN1 清理中间文件（build/.gradle/.kotlin/app/build/.cxx）
- [ ] AN2 assemble-payload pin + README/workflow → rc.1
- [ ] AN3 字符串锚点核实/重建（T-001 / INTL-SEGMENTER llm+terminal / T-004 fs-local+fs-sandbox）
- [ ] AN4 assemble-payload --deploy --apply + package-payload
- [ ] AN5 gradlew :app:assembleFullRelease -PappVersionName=0.4.0 -PappVersionCode=400 → APK
- [ ] AN6 提交 + 打 tag v0.4.0

## website 与父工程
- [ ] W1 dsh-desktop-website README/index.html/index_zh.html 版本串 → 0.4.0/rc.1；提交 → 打 tag v0.4.0
- [ ] PARENT README.md/README_zh.md 版本信息更新；子模块指针 + specs 收尾提交
- [ ] PARENT-TAG 打 tag v0.4.0

## CI 更新
- [ ] CI1 dsh-desktop ci.yml/release.yml → dsh-v0.4.0-rc.1
- [ ] CI2 dsh-desktop-android android-build.yml DSH_HARNESS_REF → dsh-v0.4.0-rc.1

## 代码审查
- [ ] R1 requesting-code-review 发起多仓库 diff 审查
- [ ] R2 receiving-code-review 处理反馈（Critical/Important 必修）
- [ ] R3 复审确认闭环

## 测试（5 端）
- [ ] T1 Windows x64 本机：四项基本功能 + 能力矩阵
- [ ] T2 Debian 12 x64（192.168.0.112）：四项 + 能力矩阵 + dsh 终端命令菜单新特性
- [ ] T3 Ubuntu 22.04.5 arm64（192.168.0.119）：三仓对齐 + make 全量 + Xvfb/Playwright + 四项
- [ ] T4 安卓真机：APK 安装 + 四项 + 能力矩阵抽样
- [ ] T5 鸿蒙真机：HAP 安装 + 四项 + 能力矩阵抽样
- [ ] T6 测试报告（敏感信息零落盘，占位符）

## Bug 修复 / 回归（如有）
- [ ] B1 修复 + 回归测试
- [ ] B2 REPORT/DEV_CHECKLIST/TEST_REPORT 更新；最终父工程提交与 tag