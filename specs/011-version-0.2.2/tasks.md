# 任务清单 — 版本更新 0.2.2（rc.1 → rc.3 基线升级）

需求编号：011-version-0.2.2 ｜ 日期：2026-11-15 ｜ 分支：不改动（各壳回移 tag 除外）

## deepseek-harness（上游基线）
- [x] D0 本地分支 `Branch_dsh-v0.2.2-rc.3`（tag `dsh-v0.2.2-rc.3`，HEAD 38a6a5c965）已就位，工作树干净

## 补丁重锚（rc.1 → rc.3）
- [x] PB1 desktop 建 `patches/dsh-v0.2.2-rc.3/`（5 补丁复制，--check 全过）
- [x] PB2 hos 建 `patches/dsh-v0.2.2-rc.3/`（13 补丁；3 重锚 extra-writable-roots/fs-write-bytes/rebrand；--check 全过）

## dsh-desktop
- [x] D1 清理中间文件（out/dsh-dist/runtime/.vite）
- [x] D2 build-dsh.mjs patchDir → rc.3（5 补丁）
- [x] D3 pnpm i 对齐 + build:dsh + package
- [x] D4 产物核对：app 0.2.2 / dsh-dist @deepseek-ai/dsh 0.2.2-rc.3
- [x] D5 本地功能测试：API KEY / 工作区 / 对话 / 图片分析
- [x] D6 端侧能力测试（对照 docs/能力对照清单.md desktop 列）
- [x] D7 回移 tag v0.2.2

## dsh-desktop-hos
- [x] H1 清理中间文件（build/.hvigor/oh_modules/dsh-dist）
- [x] H2 build-dsh.mjs patchDir → rc.3（13 补丁）
- [x] H3 依赖恢复（ohpm install + pnpm install）
- [x] H4 build-dsh（13 补丁）→ collect-dsh → 打 tar
- [x] H5 HAP 构建（deveco-studio-6；accept engines 风险）
- [ ] H6 真机测试 ⏭️ 延后次日 ／回移 tag v0.2.2

## dsh-desktop-ark
- [x] A1 清理中间文件（build/oh_modules/.hvigor/payload-stage）
- [x] A2 上游 pin rc.1→rc.3（verify-upstream.mjs / assemble-payload.mjs）
- [x] A3 assemble-payload --deploy --apply
- [x] A4 package-payload（dsh.tar → resfile）
- [x] A5 build-hap.sh（HAP）
- [x] A6 真机测试 ⏭️ 延后次日 ／回移 tag v0.2.2

## dsh-desktop-android
- [x] AN1 清理中间文件（build/.gradle/.kotlin/app/build/payload-stage）
- [x] AN2 上游/工程 pin rc.1→rc.3（assemble/package-payload + workflow DSH_HARNESS_REF）
- [x] AN3 引擎投放（node 26.13.0）
- [x] AN4 assemble-payload --deploy --apply
- [x] AN5 package-payload（dsh.tar → assets）
- [x] AN6 gradlew :app:assembleFullRelease（-PappVersionName=0.2.2 -PappVersionCode=202）
- [x] AN7 真机测试 ⛔ 延后次日 ／回移 tag v0.2.2

## dsh-desktop-website
- [x] W1 版本串 rc.1→rc.3（index.html/index_zh.html/README.md）
- [x] W2 提交 + 回移 tag v0.2.2

## 父工程
- [x] P1 父 README.md / README_zh.md 版本表 rc.1→rc.3
- [x] P2 specs/011-version-0.2.2/{spec,plan,tasks,test-cases}.md
- [x] P3 子模块指针提交 + 收尾提交 + 回移 tag v0.2.2

## 审查与收尾
- [ ] R1 requesting-code-review（pin/补丁/脚本变更）
- [ ] R2 receiving-code-review 处理反馈
- [ ] R3 回归确认：产物版本/无残留 rc.1/无 API KEY
- [ ] R4 回移：desktop/hos/ark/android/website v0.2.2

## 多平台测试与 arm64 原生构建（2026-11-15 第三轮）
- [x] T1 CI 增 linux arm64 原生 runner（`ubuntu-24.04-arm-arm64`→`dist-ubuntu-arm64`），ref 升 rc.3、market v1.73.19、NOOPTS 8192（提交 d9d5a81）
- [x] T2 x64 runner 钉 ubuntu-24.04 修 rpm6 兼容（提交 4db6d47；ubuntu-latest 漂移到 26.04/rpm6 致 MakerRpm 失败）
- [x] T3 Ubuntu arm64 真机（192.168.0.119）三仓对齐 rc.3/v1.73.19 + 全量 electron-forge make（deb/rpm/zip，均 aarch64，MAKE_EXIT=0）
- [x] T4 Xvfb（零 root 解包 :99）+ Playwright arm64 Chromium 直连 dsh web 自动化通路
- [x] T5 端到端四项：① API KEY（环境变量注入、零落盘）② 创建工作区 dsh-func-test ③ 对话（DeepSeek-V4.1-Flash 真实应答）④ 图片分析（红圆/绿正方形/蓝三角多模态识别）全部 PASS
- [x] T6 缺陷修复：build-dsh.mjs 步骤3补 `build:native-system`（全平台 flock system.node 缺失，workspace 空壳平台包所致；Windows 安全跳过、CI 无需 musl-gcc），真机空壳复现验证通过
- [x] T7 代码自审 0 Critical/0 Important；测试报告 `logs/20261115-1/TEST_REPORT-第三轮-arm64真机端到端.md`
- [x] T8 修复提交并 push：3160b12（flock）+ 93c1968（label）；CI run 43716608667 四 job 全 success，arm64 日志证实 `build:native-system` 产出 `linux-arm64/bin/glibc/system.node` 并随 dist-ubuntu-arm64 上传（SHA256 2f94ca58…fefc7）
- [x] T11 修复 arm64 runner label：`ubuntu-24.04-arm-arm64`（无此托管 runner，永久 queued 6h40m）→ 标准 label `ubuntu-24.04-arm`（ci.yml + release.yml，提交 93c1968）；对照 pi-desktop 已验证范本，修复后 arm64 秒调度、零排队
- [x] T12 CI 全绿验收：run 43716608667 windows/ubuntu-x64/macos/ubuntu-arm64 均 success；物理下载解包核验非必需（job 日志已是源头铁证），1GB artifact 下载过慢（~65KB/s）已停止
- [ ] T9 Debian 12 x64（192.168.0.134）装 Xvfb + 复用 Playwright 套件跑相同四项
- [ ] T10 Android 真机深度 GUI 自动化（当前仅启动级 DSH_READY/loopback 证据）

## 待用户次日裁决
1. android / ark / hos 真机安装与功能测试（hdc/adb 设备状态）。
2. HOS engines 风险（Node 22.17 < 24.9）如果运行时出现异常的处理口径。
3. HOS HAP 工具链：DevEco 对 harmonypc-electron inversify/DI 层报 126 处 ArkTS 严格性错误（pre-existing），需指定与 rc.1 一致的工具链或授权外壳适配。
