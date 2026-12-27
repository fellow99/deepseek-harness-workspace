# 任务清单 — 版本更新 0.3.0 rc.5 轮（101-version-0.3.0）

> 前轮 rc.2 已构建并打 tag=v0.3.0。本轮：移除 tag → 基线升级 `dsh-v0.3.0-rc.5` → 清理并重新构建 → 重打 tag=v0.3.0。

## 准备
- [x] P0 四个技能确认（git-commit / requesting-code-review / receiving-code-review / specs-based-devflow）
- [x] P1 rc.5 增量冲突复核：109 提交 vs 补丁/垫片位点，desktop 零交集、hos 仅根 package.json version、垫片目标无实质变更、CUA 平台门已核实
- [x] P2 spec/plan/test-cases 更新 rc.5；创建日志目录 logs/20261225-1
- [x] P3 删除各工程旧 tag v0.3.0（父工程 + 四壳 + website）

## deepseek-harness（上游基线）
- [x] U0 确认 Branch_dsh-v0.3.0-rc.5 工作树干净、HEAD==tag dsh-v0.3.0-rc.5

## dsh-desktop
- [x] D1 清理中间文件（out/dsh-dist/runtime/.vite）
- [x] D2 复制 patches/dsh-v0.3.0-rc.2/ → patches/dsh-v0.3.0-rc.5/
- [x] D3 build-dsh.mjs patchDir/package.json/README/CI pin → rc.5
- [x] D4 build:dsh + collect:dsh + fetch:runtime
- [x] D5 package/make 产出安装包；核对 dsh-dist 版本 0.3.0-rc.5
- [x] D6 提交 + 重打 tag v0.3.0

## dsh-desktop-hos
- [x] H1 清理中间文件（build/.hvigor/oh_modules/dsh-dist/tar）
- [x] H2 复制补丁目录 → dsh-v0.3.0-rc.5/
- [x] H3 build-dsh.mjs/README/CI/AGENTS pin 更新；依赖恢复
- [x] H4 build-dsh → collect-dsh → tar → HAP（0.3.0 / versionCode 1200）
- [x] H5 提交 + 重打 tag v0.3.0

## dsh-desktop-ark
- [x] A1 清理中间文件（build/oh_modules/.hvigor/payload-stage）
- [x] A2 verify-upstream.mjs / assemble-payload.mjs / README/AGENTS/workflow pin → rc.5
- [x] A3 assemble-payload --deploy --apply（垫片命中性验证）
- [x] A4 build-hap.sh → HAP（0.3.0 / versionCode 300）
- [x] A5 提交 + 重打 tag v0.3.0

## dsh-desktop-android
- [x] AN1 清理中间文件（build/.gradle/.kotlin/app/build/payload-stage）
- [x] AN2 assemble-payload pin + README/workflow → rc.5
- [x] AN3 assemble-payload --deploy --apply
- [x] AN4 package-payload
- [x] AN5 gradlew :app:assembleFullRelease -PappVersionName=0.3.0 -PappVersionCode=300
- [x] AN6 提交 + 重打 tag v0.3.0

## website 与父工程
- [x] W1 dsh-desktop-website README/两页版本串 rc.5 → 提交 → 重打 tag v0.3.0
- [x] PARENT README.md/README_zh.md 版本信息更新；子模块指针 + 收尾提交
- [x] PARENT-TAG 重打 v0.3.0

## CI 更新
- [x] CI1 dsh-desktop ci.yml/release.yml → rc.5
- [x] CI2 dsh-desktop-android android-build.yml → rc.5
- [x] CI3 dsh-desktop-hos/ark build-hap.yml DSH_TAG → rc.5

## 调试/测试
- [x] T1 Windows x64 本机：基本功能四项 + 端侧环境能力测试
- [ ] T2 Debian 12 x64：暂缓（用户要求）
- [ ] T3 Ubuntu 22.04.5 arm64：暂缓（用户要求）
- [ ] T4 安卓真机：暂缓（用户要求）
- [ ] T5 鸿蒙真机：暂缓（用户要求）

## 审查与收尾
- [x] R1 requesting-code-review
- [x] R2 receiving-code-review 处理反馈并修复
- [x] R3 回归：产物版本一致（0.3.0-rc.5）、无旧版本串残留、无敏感信息落盘
- [x] R4 specs/101 文档提交；最终成果报告
