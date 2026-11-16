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
- [ ] T9 Debian 12 x64（192.168.0.134）装 Xvfb + 复用 Playwright 套件跑相同四项（进行中：环境/CI 产物/四项已 PASS，子进程能力暴露 T13 缺陷）
- [ ] T10 Android 真机深度 GUI 自动化（当前仅启动级 DSH_READY/loopback 证据）

## Linux/macOS 子进程 runner 缺陷修复（2026-11-16，Debian x64 真机发现）
- [x] T13a 根因定位（systematic-debugging，strace 铁证）：Electron 打包态 `RunAsNode fuse=false`，`spawnRunnerInvocation()` 仍用 `process.execPath`（Electron 二进制）重入跑 runner，RunAsNode 被禁 → runner 段错误（139）/零输出，未消费 launch-request → `LinuxScopeNotStartedError`；所有子进程类工具（tool-bash、tool-fs-search/ripgrep、glob、PTY）失败，fs 读写不受影响（不走 scope）。Windows 早有 `DSH_SANDBOX_NODE_EXECUTABLE` 兜底但仅 win32 分支，Linux/macOS 无等价处理。
- [x] T13b 修复（方案 A，用户批准）：① `src/main/host.ts` 把 `DSH_SANDBOX_NODE_EXECUTABLE` 设置去掉 win32 限定，三平台指向随包真实 Node（`runtime/node/bin/node`，win 为 `node.exe`），`existsSync` 守卫；② 新增 dsh 补丁 `dsh-subprocess-electron-node.patch`：`subprocess-local/runner-launch.ts` 的 `spawnRunnerInvocation` 在 Electron 环境（`'electron' in process.versions`）优先读该 env、缺失回退 execPath，runner entry 契约不变；③ build-dsh.mjs 注册补丁（第 6 个）。
- [x] T13c 验证：补丁干净基线可 apply 且幂等（reverse-check）；tsx 三场景（Electron+覆盖 / Electron 无覆盖回退 / 普通 node 不受影响）全 PASS；spawn-runner.spec.ts 36 passed（2 失败为 Windows 非管理员 symlink EPERM，与本改动无关）；无 as any/@ts-ignore/空 catch；DSH_ 前缀变量经 scrubbedParentEnv 不泄漏子进程 envp，仅主进程 argv 解析。
- [x] T13d 重新构建 dsh-desktop + CI 全绿，并在 Debian x64 真机复测 bash/ripgrep 子进程能力闭环。
  - 提交 `6f45d3f`（3 文件 +42/-5）；CI run **43798948393** 四平台全 success（windows/ubuntu-x64/macos/ubuntu-arm64），x64 日志证实 6 补丁全 apply（含新 dsh-subprocess-electron-node.patch）、`build:native-system` 产 linux-x64 system.node。
  - 新 x64 artifact id 14195708669（1066497194B，SHA256 a8906304…298d），8 连接并行 4 分钟下载；deb 静态核验产物 `runner-launch-DTSKa8a8.js` 含 DSH_SANDBOX_NODE_EXECUTABLE、随包 node v24.11.1。
  - 升级安装后 app 日志 `[dsh-desktop] 子进程 runner Node → …/runtime/node/bin/node`；Playwright 回归：Bash 工具 `uname -m`→x86_64、`BASH_MARKER_5`、Exit 0；Grep 专用工具（非 shell grep）调用成功；两项 scope错误=false、danger提权=false、PAGE_ERRORS=0 → **SUBPROCESS_REGRESSION_PASS**。
  - strace 机制铁证：runner execve argv0=随包 node 且 =0，启动链零 Electron 重入（修复前为 Electron 路径段错误）。
- 备注（YAGNI，本次不扩范围）：ptc-runtime-node `launch.ts:28` 同源硬编码 process.execPath，但 desktop standard preset 默认 `tool-executor-ptc` disabled、strace 中 ptc 特征 0 次，默认形态不可达；如未来启用 ptc preset 需同源修复。

## v0.2.2 tag 全量回移与正式发布触发（2026-11-16，方案②，用户批准）
- [x] T14a 推送 main：父工程 c159757、hos 7791116、ark 7773f54、android c1dbfb8、website 04c0850 全部 fast-forward（desktop 6f45d3f 已同步）；6 仓库 HEAD==origin/main。
- [x] T14b v0.2.2 tag（均 lightweight）force 回移到各自最新 HEAD 并 force push，远端 tag 与 HEAD 逐仓校验完全一致：父 c159757 / desktop 6f45d3f / hos 7791116 / ark 7773f54 / android c1dbfb8 / website 04c0850。
- [x] T14c 发布工作流触发确认：dsh-desktop Release run **43815119242**（push v* tag → 四平台 build + softprops 自动创建首个公开正式 v0.2.2 Release，非 draft/prerelease）；dsh-desktop-android android-build run **43815173511**（云构建 release 签名 APK + gh release 重建现有 v0.2.2）。
- 风险备注（用户已接受）：tag push 即正式发布，与早期“只产 artifact”约束不同；本次按用户明确授权的方案②执行。hos/ark/website/父工程无 tag 触发型发布 workflow，仅移 tag。
- [x] T14d 发布结果验收（均 success）：
  - dsh-desktop Release run **43815119242**（headSha=6f45d3f）：四平台 build + release 全绿，创建正式 **v0.2.2 Latest Release**（非 draft/prerelease，published 2026-11-16T07:04Z），11 个全平台资产（exe/nupkg/2×deb/2×rpm/dmg/4×zip）；x64 日志证实含 dsh-subprocess-electron-node.patch 与 linux-x64 system.node。
  - dsh-desktop-android run **43815173511**：release 签名 APK 云构建成功，重建 v0.2.2 Release（published 2026-11-16T06:21Z，APK 226229255 B）。

## 待用户次日裁决
1. android / ark / hos 真机安装与功能测试（hdc/adb 设备状态）。
2. HOS engines 风险（Node 22.17 < 24.9）如果运行时出现异常的处理口径。
3. HOS HAP 工具链：DevEco 对 harmonypc-electron inversify/DI 层报 126 处 ArkTS 严格性错误（pre-existing），需指定与 rc.1 一致的工具链或授权外壳适配。
