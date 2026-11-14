# 任务清单 — 版本更新 0.2.2（rc.1 → rc.3 基线升级）

需求编号：011-version-0.2.2 ｜ 日期：2026-11-15 ｜ 分支：不改动（各壳回移 tag 除外）

## deepseek-harness（上游基线）
- [x] D0 本地分支 `Branch_dsh-v0.2.2-rc.3`（tag `dsh-v0.2.2-rc.3`，HEAD 38a6a5c965）已就位，工作树干净

## 补丁重锚（rc.1 → rc.3）
- [x] PB1 desktop 建 `patches/dsh-v0.2.2-rc.3/`（5 补丁复制，--check 全过）
- [x] PB2 hos 建 `patches/dsh-v0.2.2-rc.3/`（13 补丁；3 重锚 extra-writable-roots/fs-write-bytes/rebrand；--check 全过）

## dsh-desktop
- [ ] D1 清理中间文件（out/dsh-dist/runtime/.vite）
- [ ] D2 build-dsh.mjs patchDir → rc.3（5 补丁）
- [ ] D3 pnpm i 对齐 + build:dsh + package
- [ ] D4 产物核对：app 0.2.2 / dsh-dist @deepseek-ai/dsh 0.2.2-rc.3
- [ ] D5 本地功能测试：API KEY / 工作区 / 对话 / 图片分析
- [ ] D6 端侧能力测试（对照 docs/能力对照清单.md desktop 列）
- [ ] D7 回移 tag v0.2.2

## dsh-desktop-hos
- [ ] H1 清理中间文件（build/.hvigor/oh_modules/dsh-dist）
- [ ] H2 build-dsh.mjs patchDir → rc.3（13 补丁）
- [ ] H3 依赖恢复（ohpm install + pnpm install）
- [ ] H4 build-dsh（13 补丁）→ collect-dsh → 打 tar
- [ ] H5 HAP 构建（deveco-studio-6；accept engines 风险）
- [ ] H6 真机测试 ⏭️ 延后次日 ／回移 tag v0.2.2

## dsh-desktop-ark
- [ ] A1 清理中间文件（build/oh_modules/.hvigor/payload-stage）
- [ ] A2 上游 pin rc.1→rc.3（verify-upstream.mjs / assemble-payload.mjs）
- [ ] A3 assemble-payload --deploy --apply
- [ ] A4 package-payload（dsh.tar → resfile）
- [ ] A5 build-hap.sh（HAP）
- [ ] A6 真机测试 ⏭️ 延后次日 ／回移 tag v0.2.2

## dsh-desktop-android
- [ ] AN1 清理中间文件（build/.gradle/.kotlin/app/build/payload-stage）
- [ ] AN2 上游/工程 pin rc.1→rc.3（assemble/package-payload + workflow DSH_HARNESS_REF）
- [ ] AN3 引擎投放（node 26.13.0）
- [ ] AN4 assemble-payload --deploy --apply
- [ ] AN5 package-payload（dsh.tar → assets）
- [ ] AN6 gradlew :app:assembleFullRelease（-PappVersionName=0.2.2 -PappVersionCode=202）
- [ ] AN7 真机测试 ⛔ 延后次日 ／回移 tag v0.2.2

## dsh-desktop-website
- [ ] W1 版本串 rc.1→rc.3（index.html/index_zh.html/README.md）
- [ ] W2 提交 + 回移 tag v0.2.2

## 父工程
- [ ] P1 父 README.md / README_zh.md 版本表 rc.1→rc.3
- [ ] P2 specs/011-version-0.2.2/{spec,plan,tasks,test-cases}.md
- [ ] P3 子模块指针提交 + 收尾提交 + 回移 tag v0.2.2

## 审查与收尾
- [ ] R1 requesting-code-review（pin/补丁/脚本变更）
- [ ] R2 receiving-code-review 处理反馈
- [ ] R3 回归确认：产物版本/无残留 rc.1/无 API KEY
- [ ] R4 回移：desktop/hos/ark/android/website v0.2.2

## 待用户次日裁决
1. android / ark / hos 真机安装与功能测试（hdc/adb 设备状态）。
2. HOS engines 风险（Node 22.17 < 24.9）如果运行时出现异常的处理口径。
