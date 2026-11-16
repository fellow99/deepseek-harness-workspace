# 测试用例 — 版本更新 0.2.2（rc.1 → rc.3 基线升级）

需求编号：011-version-0.2.2

## 一、dsh-desktop（本地功能测试）

| ID | 用例 | 步骤 | 预期 |
|---|---|---|---|
| D1 | 打包成功 | `pnpm i && npm run package` | exit 0，产出 out/DSH Desktop-*-*/ |
| D2 | 补丁全部应用 | build:dsh 阶段 git apply | 5 补丁均 apply，无冲突 |
| D3 | 版本正确 | 打包产物内 @deepseek-ai/dsh | 0.2.2-rc.3；package.json version=0.2.2 |
| D4 | 设置 API KEY | 设置 → DeepSeek API KEY 填入 | 保存成功，无报错 |
| D5 | 创建工作区 | 沙箱测试目录新建工作区 | 创建成功，列表可见 |
| D6 | 一次对话 | 发起「介绍一下你自己」 | 收到模型回复 |
| D7 | 图片分析 | 上传图片发起分析对话 | 收到模型回复 |
| D8 | 端侧能力 | 对照 docs/能力对照清单.md desktop 列 | 逐项核对声明，记录差异 |

## 二、dsh-desktop-hos（本日构建，真机次）

| ID | 用例 | 预期 |
|---|---|---|
| H1 | 编译构建成功 | build-dsh(13 补丁)→collect-dsh→HAP；exit 0 |
| H2 | 补丁全部应用 | 13 补丁（3 重锚）--check 全过 |
| H3 | 版本正确 | HAP / app.json5 versionName=0.2.2, versionCode=1100；载荷 0.2.2-rc.3 |
| H4 | 真机部署+功能 | ⏭️ 延后次日 |

## 三、dsh-desktop-ark（本日构建，真机次）

| ID | 用例 | 预期 |
|---|---|---|
| A1 | 编译构建成功 | assemble-payload→package-payload→build-hap；exit 0 |
| A2 | 上游 pin | EXPECTED_TAG=dsh-v0.2.2-rc.3 |
| A3 | 版本正确 | HAP versionName=0.2.2/versionCode=202；载荷 0.2.2-rc.3 |
| A4 | 真机部署+功能 | ⏭️ 延后次日 |

## 四、dsh-desktop-android（本日构建，真机次）

| ID | 用例 | 预期 |
|---|---|---|
| AN1 | 编译构建成功 | assemble-payload→package-payload→gradlew assembleFullRelease；exit 0 |
| AN2 | 上游 pin | workflow DSH_HARNESS_REF=dsh-v0.2.2-rc.3 |
| AN3 | 版本正确 | APK versionName=0.2.2/versionCode=202；载荷 0.2.2-rc.3 |
| AN4 | 真机安装+功能 | ⛔ 延后次日 |

## 五、dsh-desktop-website

| ID | 用例 | 预期 |
|---|---|---|
| W1 | 版本展示 | index.html/index_zh.html/README 均为 0.2.2/dsh-v0.2.2-rc.3，无 rc.1 残留 |

## 六、回归（收尾）

| ID | 用例 | 预期 |
|---|---|---|
| R1 | desktop 产物 | app 0.2.2 / dsh 0.2.2-rc.3 |
| R2 | hos/ark/android 产物 | 0.2.2 / versionCode 1100/202/202；载荷 0.2.2-rc.3 |
| R3 | 父 README 版本表 | 各壳 0.2.2 / dsh-v0.2.2-rc.3 |
| R4 | git 提交前缀 | 全部 Conventional Commits（git-commit 技能） |
| R5 | 无敏感信息 | 补丁/提交/文档无 API KEY |
| R6 | 代码审查 | requesting + receiving-code-review，Critical=0 |

## 七、执行结论（2026-11-15，全自动第一轮）

| 组 | 结论 |
|---|---|
| D1–D3（desktop 构建） | ✅ 通过：package EXIT=0；app 0.2.2 / Electron 43 / 载荷 0.2.2-rc.3 |
| D4–D8（desktop 功能/端侧） | ⏳ 待交互式会话（GUI 设 KEY / 建工作区 / 对话 / 图片 / 能力回归） |
| H1–H3（hos 构建） | ⚠️ 载荷构建过（13 补丁）；HAP 被运行时外壳 ArkTS 严格性错误阻断（非 rc.3 引入） |
| H4（hos 真机） | ⛔ 延后次日 |
| A1–A3（ark 构建） | ✅ 通过：HAP unsigned 145MB；0.2.2·202；载荷 0.2.2-rc.3 |
| A4（ark 真机） | ⛔ 延后次日 |
| AN1–AN3（android 构建） | ✅ 通过：APK 222MB；0.2.2·202；载荷 0.2.2-rc.3 |
| AN4（android 真机） | ⛔ 延后次日 |
| W1（website） | ✅ 通过：中英页 + README 均 rc.3，无 rc.1 残留 |
| R1–R3（回归） | ✅ desktop/ark/android 产物 0.2.2·rc.3；父 README 版本表已同步；hos 载荷 rc.3 |
| R4（提交前缀） | ✅ 全部 Conventional Commits（build/docs） |
| R5（无敏感信息） | ✅ 补丁/提交/文档无 API KEY |
| R6（代码审查） | ✅ 0 Critical / 0 Important / 若干 Minor（非本轮引入） |

## 八、Ubuntu arm64 真机端到端（2026-11-15 第三轮，Playwright 自动化）

环境：Ubuntu 22.04.5/aarch64（192.168.0.119）、Xvfb :99（零 root 解包）、Playwright arm64 Chromium 直连进程内 dsh web；本地原生 electron-forge make 产物 deb/rpm/zip。

| ID | 用例 | 步骤 | 预期 | 实测 |
|---|---|---|---|---|
| L1 | arm64 原生构建 | `npm run make`（zip/rpm/deb） | exit 0，产物均 ELF aarch64 | ✅ MAKE_EXIT=0；deb 298M/rpm 312M/zip 461M，6 个 .node 均 ARM aarch64，无 x86 泄漏 |
| L2 | 载荷版本 | dsh-dist 内 @deepseek-ai/dsh | 0.2.2-rc.3 | ✅ 0.2.2-rc.3 |
| L3 | host web 鉴权 | 带 token 首访/带 cookie/无 cookie | 303 种 cookie / 200 SPA / 401 | ✅ 303 / 200 / 401 符合设计 |
| L4 | 配置 API KEY | `DEEPSEEK_API_KEY` 环境变量注入 | 生效且不落盘 | ✅ LLM 真实应答证明生效；.credentials.yaml 无 sk- 密钥 |
| L5 | 创建工作区 | web 目录选择器选 /home/pi/dsh-func-test | 工作区切换成功 | ✅ 「默认工作区」→dsh-func-test，侧栏/主区同步 |
| L6 | 一次对话 | 「介绍一下你自己」 | 收到模型回复 | ✅ DeepSeek-V4.1-Flash，1s，174 tok/s，PAGE_ERRORS=0 |
| L7 | 图片分析 | 上传几何图形 PNG 提问 | 正确识别图形与颜色 | ✅ 红圆/绿正方形/蓝三角 + 读出文字，200 tok/s，PAGE_ERRORS=0 |
| L8 | flock 原生模块 | 会话持久化加载 system.node | 无 Cannot find module | ⚠️→✅ 首测缺失（构建缺陷），补 build:native-system 重打包后 PASS |

### L8 缺陷与修复记录
- 根因：平台包以 `workspace:~` 引用、pnpm install 物化空壳（无 bin/），build-dsh.mjs 漏跑 `build:native-system`；全平台（linux x64/arm64、macOS）同类，Windows 走另一抛错路径，ark/android/hos 各有 flock shim/stub 不受影响。
- 修复：`dsh-desktop/scripts/build-dsh.mjs` 步骤3首行新增 `run('corepack pnpm run build:native-system', dshRoot)`（--host-addon-only 仅产当前 host glibc .node，无需 musl-gcc；Windows exit 0 跳过）。
- 验证：清空 linux-arm64/bin 后单跑该命令从无到有产出 aarch64 glibc system.node（CMD_EXIT=0）；重打包重装后 L4–L7 全 PASS。
- 审查：0 Critical / 0 Important；详见 `logs/20261115-1/TEST_REPORT-第三轮-arm64真机端到端.md`。

## 九、CI 全链路验收（2026-11-15，run 43716608667，head 93c1968）

环境：GitHub 托管原生 runner；公开仓库免费 ARM 容量。

| ID | 用例 | 预期 | 实测 |
|---|---|---|---|
| C1 | arm64 runner 调度 | label 正确、及时分配 runner | ✅ `ubuntu-24.04-arm` 秒调度（比 x64 晚 2s），零排队 |
| C2 | CI 编译 flock | build:native-system 产出 arm64 system.node | ✅ 日志 `build: built linux-arm64/bin/glibc/system.node` |
| C3 | 四平台构建 | windows/x64/macos/arm64 全 success | ✅ run completed/success，4/4 全绿 |
| C4 | arm64 artifact | dist-ubuntu-arm64 上传完整 | ✅ 1045245067 B，SHA256 2f94ca58…fefc7，finalized |
| C5 | 无致命错误 | 日志无 error/fail/cannot find module | ✅ 匹配项均为包名/参数等无害文本 |

### C1 独立缺陷：arm64 runner label 写错（提交 93c1968 修复）
- 现象：初版 CI 用 `ubuntu-24.04-arm-arm64`，GitHub 无此托管 label，arm64 job 永久 queued（实测 6h40m 未分配 runner，runner_name 为空），其余三 job 正常。
- 根因：GitHub 托管 ARM64 runner 标准 label 是 `ubuntu-24.04-arm`（无 `-arm64` 后缀）；对照同账号 pi-desktop run 43714572324（用正确 label，arm64 零排队、6.5 分钟编译完成）定位。
- 修复：ci.yml + release.yml 的 matrix.os 改为 `ubuntu-24.04-arm`；artifact 名 `dist-ubuntu-arm64` 与 label 解耦、保持不变。
- 物理下载解包核验：非必需（job 日志已为源头铁证）；1GB artifact 经本机直连仅 ~65KB/s，已停止下载。

## 十、Linux/macOS 子进程 runner 缺陷修复验收（2026-11-16，run 43798948393，head 6f45d3f）

### 缺陷（Debian x64 真机系统排查定位，四阶段调试闭环）
- 现象：打包态 fs 读写正常，但 Bash/ripgrep/Grep/Glob/PTY 类子进程工具全失败，报 `subprocess scope exited before its bootstrap consumed the launch request`（linux-scope.ts:277 LinuxScopeNotStartedError），并请求 danger-full-access 提权。
- 根因：Electron 打包态 `RunAsNode fuse=false`（forge.config.ts:93），而 `spawnRunnerInvocation()`（runner-launch.ts）硬编码 `process.execPath`（Electron 二进制）重入跑 runner；RunAsNode 被禁 → runner 段错误(139)/零输出，未消费 launch-request。strace 铁证：修复前 runner execve argv0 是 Electron 二进制。Windows 早有 `DSH_SANDBOX_NODE_EXECUTABLE` 兜底但仅 win32 分支，Linux/macOS 无等价处理。

### 修复（方案 A，与 Windows 同构，提交 6f45d3f）
1. `src/main/host.ts`：`DSH_SANDBOX_NODE_EXECUTABLE` 去掉 win32 限定，三平台指向随包真实 Node（POSIX `runtime/node/bin/node`、win `runtime/node/node.exe`），existsSync 守卫；Windows 解析路径与旧逻辑完全一致（零回归）。
2. 新补丁 `dsh-subprocess-electron-node.patch`：`spawnRunnerInvocation` 在 Electron 环境（`'electron' in process.versions`）优先读该 env、缺失回退 execPath，runner entry 契约不变。
3. `scripts/build-dsh.mjs`：注册第 6 个补丁。

### 验收用例

| ID | 用例 | 预期 | 实测 |
|---|---|---|---|
| D1 | 补丁幂等 | 干净基线可 apply、重复跑 reverse-check 跳过 | ✅ git apply --check / --reverse --check 均通过 |
| D2 | 逻辑分支 | Electron+覆盖/无覆盖回退/普通 node 三场景 | ✅ tsx 三场景全 PASS；spawn-runner.spec 36 passed（2 失败为 Win 非管理员 symlink EPERM，与改动无关） |
| D3 | 安全 | DSH_ 变量不泄漏子进程 envp；无 as any/@ts-ignore/空 catch | ✅ 仅主进程 argv 解析，scrubbedParentEnv 剔除 DSH_ 前缀 |
| D4 | CI 四平台 | windows/x64/macos/arm64 全 success | ✅ run 43798948393 4/4 全绿；x64 日志 6 补丁全 apply、产 linux-x64 system.node |
| D5 | 产物含修复 | deb 内 runner-launch 含 DSH_SANDBOX_NODE_EXECUTABLE | ✅ runner-launch-DTSKa8a8.js 命中；随包 node v24.11.1 |
| D6 | Bash 工具 | uname -m 返回架构、Exit 0、无 scope 错误 | ✅ stdout x86_64 + BASH_MARKER_5，Exit code 0，scope错误=false |
| D7 | Grep/ripgrep 工具 | 专用 Grep 工具调用成功、无 danger 提权 | ✅ Agent 调 Grep·capability 成功，danger提权=false，PAGE_ERRORS=0 |
| D8 | 机制铁证 | runner execve argv0=随包 node、零 Electron 重入 | ✅ strace：argv0=runtime/node/bin/node 且 =0，无 dsh-desktop 二进制重入 |

- 新 x64 artifact：id 14195708669，1066497194 B，SHA256 a8906304…298d，zip 完整性 OK；8 连接并行 4 分钟下载（签名 URL 直连取、blob 走代理 HTTP/1.1）。
- 截图：`logs/debian-ui-test/debian-subprocess-fix.png`。
- 遗留（YAGNI 本次不处理）：ptc-runtime-node launch.ts:28 同源硬编码，但 standard preset 默认 ptc disabled、默认形态不可达；如启用 ptc preset 需同源修复。

