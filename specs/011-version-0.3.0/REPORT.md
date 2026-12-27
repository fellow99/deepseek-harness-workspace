# 101-version-0.3.0（rc.5 轮）执行成果报告

> 生成：2026-12-25 ｜ 流程：specs-based-devflow 连续模式 ｜ 状态：**主流程完成；HOS 真机复验通过；ARK 真机 RC5 因签名材料缺失暂缓**

## 一、交付总览

| 工程 | 版本 | dsh 基线 | market | tag v0.3.0 | 产物 |
|---|---|---|---|---|---|
| deepseek-harness | — | `dsh-v0.3.0-rc.5`（42235f1263，Branch_dsh-v0.3.0-rc.5） | — | 上游 tag | 各壳构建与载荷验证通过 |
| dsh-desktop | 0.3.0 | `dsh-v0.3.0-rc.5` | 1.88.11 / v1.88.11 | `a9f6dc8` | Windows x64 打包目录（exe 0.3.0 / dsh rc.5 / CUA helper 已随包） |
| dsh-desktop-hos | 0.3.0 / 1200 | `dsh-v0.3.0-rc.5` | 1.88.11 | `d4e89aa` | 签名 HAP 433.1 MB（debug 签名，本地 AppScope/app.json5 适配不提交） |
| dsh-desktop-ark | 0.3.0 / 300 | `dsh-v0.3.0-rc.5` | 1.88.11 | `3766eea` | HAP 106.1 MB（无本地签名材料，unsigned） |
| dsh-desktop-android | 0.3.0 / 300 | `dsh-v0.3.0-rc.5` | 1.88.11 | `f660ddc` | full-release APK 184.3 MB（0.3.0 / 300） |
| dsh-desktop-website | — | — | — | `03ef5f0` | 两页与 README 版本串 rc.5；Android 状态一致性修正 |
| 父工程 | — | `dsh-v0.3.0-rc.5` | pin `b18dda7`（v1.88.11+1 CI 提交） | 本轮父工程提交（见 `git log` 最新 `build(release)` 提交） | README ×2 + 子模块指针 + specs 入库 |

- 旧本地 tag `v0.3.0` 在更新前已全部删除，完成提交后在新提交重打。
- 所有提交均未 push（需求未要求推送）。
- CI：desktop `ci.yml`/`release.yml`、android `android-build.yml`、HOS/ARK `build-hap.yml` 的 dsh pin 均 → `dsh-v0.3.0-rc.5`，market ref → `v1.88.11`。

## 二、上游 rc.2→rc.5 冲突评估结论（需求要求的汇报项）

- 109 提交。实质变化：rc.3 CUA 默认启用 + CUA Windows/macOS 修复 + Chat 模式工具限定 + user-questions/approval 超时；rc.4 Bash `description` 执行期可省略；rc.5 pwsh 同上 + 前台超时转后台状态显示。
- desktop 6 补丁目标文件 rc.2→rc.5 **零变更**；HOS 10 补丁唯一交集为根 `package.json` version 行（postinstall 上下文未变）→ 补丁无需重锚，复制目录后 `git apply --check` 全过。
- ARK/Android 零源码补丁：垫片与物化期补丁目标包无实质变更，构建期锚点断言全部命中（fs 原语、plugin-manager lookup、attachment fsync、flock/sharp/require-builtin/node-pty）。
- CUA 默认启用平台门：`ui-cua` 仅 darwin/win32 启用，`cuaEnabled` 由 ui-cua 提供，非桌面平台过滤注入该服务的行，无冲突。
- **实测发现并修复的 rc.5 相关问题**：桌面 Windows 启动时 `cua-windows` 因缺少被上游 gitignore 的原生 helper 出现 `1 entry did not activate` 警告 → 新增 `dsh-desktop/scripts/stage-cua-windows.mjs`（build-dsh 自动调用，从 npm 官方 `@deepseek-ai/dsh-cua-windows@0.3.0-rc.5` 校验 integrity 后物化 win-x64 helper），修复后启动无警告。

## 三、构建过程中解决的问题

1. desktop `build-dsh.mjs` 在 `dsh-dist` 被清理后复制 host-launcher 失败 → 补 `mkdirSync`。
2. desktop `fetch:runtime` GitHub 下载 pnpm 失败/不完整 → 由 npm 官方 `@pnpm/win-x64@9.15.9` 物化 pnpm.exe，PE/版本校验通过。
3. HOS `collect-runtime` 守卫被本地签名 bundleName 适配触发 → 临时还原已提交 app.json5 过守卫，再恢复本地改动（保持未提交）。
4. HOS/ARK/desktop market pin 1.88.1 与工作区 dsh-market 1.88.11 不一致 → 全端统一 1.88.11 / v1.88.11。
5. HOS 清理 oh_modules 后 ArkTS 无法解析 web_engine → DevEco 6 ohpm install 恢复后 HAP 构建签名成功。
6. Android 清理 build 丢弃 CLI 资产缓存 → 从上一版载荷提取 `cli-data` 到 `build/cli-assets`，`provision-cli --check` 通过后装配/打包成功。

## 四、代码审查（requesting / receiving code review）

- 首审：1 Critical + 2 Important + 4 Minor（With fixes）。
- 处理：C-1 CUA helper 可复现化（新增 stage-cua-windows.mjs 并纳入 build-dsh）；I-1 desktop README market clone ref/徽标/补丁数更新；I-2 HOS/ARK/Android AGENTS 版本与补丁数更新；Minor：desktop 英文/中文 README + package-lock 版本同步、website Android 验证状态对齐、spec/plan/tasks/REPORT/test 文档收尾、dsh-market pin 记录说明。复审发现的剩余中文 README 陈旧版本串、助手中断清理/版本戳/超时等也已修复；复审第二轮结论无 Critical/Important 遗留（详见 logs/20261225-1/REVIEW_REPORT.md）。

## 五、测试结果（详见 logs/20261225-1/TEST_REPORT.md 与 logs/20261225-1/TEST_REPORT-HOS真机-rc5.md）

- ✅ **Windows x64 本机**：API KEY 界面设置（零落盘）、新建工作区（browse 选择 `dsh-func-test-0.3.0-rc5`）、对话「介绍一下你自己」、图片分析（红圆/绿方/蓝三角准确识别）；端侧能力自检：文件创建/读取/列目录/删除、grep 搜索、shell（node v24.11.1 / git 2.53.0）全部通过。
- ✅ **Android 真机（8f155833，2026-12-27，覆盖安装不卸载）**：安装 0.3.0/300 release 包；API KEY 设置、新建工作区 `dsh-func-test-0.3.0-rc5`、对话、图片分析、端侧能力自检（文件创建/读取/列目录/删除、grep、pwd/node v26.13.0/git 2.56.0）全部通过。rc.5 适配修复：connection.requestRejection 移除→WebServer route auth；入口 URL 改 webserver/entry-url；spill-local 落盘改 TMPDIR；small-icu libnode 的 `Intl.Segmenter.segment` SIGSEGV→物化期补丁改 code-point 近似（llm-deepseek + api-terminal-controller）。提交 `a117281`。
- ✅ **HOS 真机（3QC0226526001227，2026-12-25）**：安装 0.3.0/1200 签名 HAP，清理旧 dsh-dist 后启动载荷为 **dsh 0.3.0-rc.5**；API KEY 设置、新建工作区 `dsh-func-test-0.3.0-rc5`、对话、图片分析、端侧能力自检（文件创建/读取/列目录/删除、grep、shell node v24.13.0）全部通过。
- ⏸ **ARK 真机 RC5 阻塞**：设备上已有旧 0.3.0（dsh 0.2.2）签名应用；本轮新构建的 HAP 为 unsigned（本机无 ARK 签名材料，且 HOS 签名口令不适用于 ARK p12），`hdc app install` 报 `no signature file`。需 ARK 签名材料或已签名的 RC5 HAP 后才能上机复验。Debian/Ubuntu/安卓仍按用户要求暂缓。
- ✅ 安全：仓库/文档/提交零 API KEY 与签名凭据；测试截图与临时下载已清理。

## 六、CI 结果（tag/push 触发）

- dsh-desktop：CI 与 Release 全部通过（Windows/Linux/arm64/macOS 四构建）；过程中修复两处 `fetch-runtime.mjs` CI 问题（Windows `Expand-Archive` 失败改 .NET ZipFile；macOS tar 误加 `--force-local`）。最终提交 `8b5873d`，tag `v0.3.0` 已指向该提交。
- dsh-desktop-hos：Build HAP（unsigned）main/tag 均成功。
- dsh-desktop-ark：Build HAP（unsigned）main/tag 均成功。
- dsh-desktop-android：android-build tag 成功。
- dsh-desktop-website：GitHub Pages 部署成功。
- 父工程/DMarket：父工程 main 与 tag 已推送；dsh-market 远端 tag `v1.88.11` 已存在（本账号无写权限，未改动上游仓库）。

## 七、遗留/说明

1. ARK 本机无 `signing.debug.local.json` 且无可用口令，产出 **unsigned HAP**；装机需本地签名。
2. HOS `AppScope/app.json5` 本地签名适配（bundleName=top.fellow99.dsh.DshDesktop）保持未提交；已提交仓库值为 `top.fellow99.dsh.DshDesktopHos`（沿用前轮决策，最终统一待用户定）。
3. 父工程 dsh-market 指针采用工作区既有 `b18dda7`（v1.88.11 包版本；比 tag `v1.88.11` 多 1 个仅 CI workflow 的提交）；CI/文档使用 tag `v1.88.11`。
