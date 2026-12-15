# 任务清单 — 版本更新 0.3.0 rc.2 轮（101-version-0.3.0）

> rc.1 轮已全部完成并打 tag=v0.3.0。本轮：移除 tag → 升级基线 `dsh-v0.3.0-rc.2` → 重新构建 → 重打 tag=v0.3.0。

## 准备
- [x] P0 四个技能确认（git-commit / requesting-code-review / receiving-code-review / specs-based-devflow）
- [x] P1 rc.2 增量冲突复核：68 提交 vs 补丁位点，唯一交集根 package.json（postinstall 上下文未变，补丁无需重锚）
- [x] P2 spec.md 修订 rc.2；plan/test-cases 版本串更新
- [x] P3 遗留状态清理：dsh-desktop 恢复误删 patch；hos 暂存区签名凭据退栈（不提交）

## deepseek-harness（上游基线）
- [x] U0 确认 Branch_dsh-v0.3.0-rc.2 工作树干净、HEAD==tag dsh-v0.3.0-rc.2（3c8592f541）

## dsh-desktop
- [x] D1 清理中间文件（out/dsh-dist/runtime/.vite）
- [x] D2 复制 patches/dsh-v0.3.0-rc.1/ → patches/dsh-v0.3.0-rc.2/（6 补丁，无需重锚）
- [x] D3 build-dsh.mjs patchDir → dsh-v0.3.0-rc.2；package.json 版本确认 0.3.0
- [x] D4 build:dsh + collect-dsh + fetch-runtime
- [x] D5 package 产出安装包；核对 dsh-dist 版本 0.3.0-rc.2
- [x] D6 ci.yml/release.yml dsh ref → dsh-v0.3.0-rc.2
- [ ] D7 本地四项功能测试
- [x] D8 提交 + 删旧 tag v0.3.0 → 重打 tag v0.3.0

## dsh-desktop-hos
- [x] H1 清理中间文件（build/.hvigor/oh_modules/dsh-dist）
- [x] H2 复制补丁目录 → dsh-v0.3.0-rc.2/（11 补丁，无需重锚；签名凭据仅本地不提交）
- [x] H3 build-dsh.mjs pin 更新；ohpm + pnpm 依赖恢复
- [x] H4 build:dsh → collect-dsh → tar → HAP（0.3.0 / versionCode 按公式）
- [x] H5 提交 + 重打 tag v0.3.0

## dsh-desktop-ark
- [x] A1 清理中间文件（build/oh_modules/.hvigor/payload-stage）
- [x] A2 verify-upstream.mjs / assemble-payload.mjs pin → dsh-v0.3.0-rc.2
- [x] A3 assemble-payload --deploy --apply（垫片命中性验证）
- [x] A4 package-payload → HAP（0.3.0）
- [x] A5 提交 + 重打 tag v0.3.0

## dsh-desktop-android
- [x] AN1 清理中间文件（build/.gradle/.kotlin/app/build/payload-stage）
- [x] AN2 assemble-payload/package-payload pin + android-build.yml DSH_HARNESS_REF → rc.2
- [x] AN3 assemble-payload --deploy --apply
- [x] AN4 package-payload
- [x] AN5 gradlew :app:assembleFullRelease -PappVersionName=0.3.0 -PappVersionCode=300
- [x] AN6 真机覆盖安装（adb install -r，不卸载）+ 提交 + 重打 tag v0.3.0

## website 与父工程
- [x] W1 dsh-desktop-website README/页面版本串核对（0.3.0 / dsh-v0.3.0-rc.2）→ 提交 → 重打 tag v0.3.0
- [x] PARENT README.md/README_zh.md 版本信息核对更新；子模块指针 + 收尾提交
- [x] PARENT-TAG 删旧 v0.3.0 → 重打 v0.3.0

## CI 更新
- [x] CI1 dsh-desktop ci.yml/release.yml → rc.2
- [x] CI2 dsh-desktop-android android-build.yml → rc.2

## Linux arm64 打包
- [ ] ARM1 192.168.0.119 /data/dsh-workspace 三仓对齐（dsh rc.2）
- [ ] ARM2 electron-forge make（deb/rpm/zip，aarch64）
- [ ] ARM3 Xvfb + Playwright 自动化通路

## 多平台测试
- [ ] T1 Windows x64 本机：四项功能（API KEY 零落盘）
- [ ] T2 Debian 12 x64（192.168.0.112）：四项功能
- [ ] T3 Ubuntu arm64（192.168.0.119）：部署包 + Xvfb + Playwright 四项
- [ ] T4 安卓真机：覆盖安装（install -r）+ 四项功能
- [ ] T5 端侧能力矩阵抽查（docs/能力对照清单.md）

## 审查与收尾
- [x] R1 requesting-code-review（pin/补丁/README/CI 变更）
- [x] R2 receiving-code-review 处理反馈并修复
- [x] R3 回归：产物版本一致（0.3.0-rc.2）、无旧版本串残留、无敏感信息落盘
- [x] R4 specs/101 文档提交；最终成果报告
