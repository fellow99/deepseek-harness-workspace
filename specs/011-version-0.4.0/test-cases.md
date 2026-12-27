# 测试用例 — 版本更新 0.4.0（011-version-0.4.0）

> 依据 `docs/能力对照清单.md`（42 行矩阵 × 4 壳）与用户指定测试项。执行环境（**本轮 5 端全测**）：Windows x64 本机、Debian 12 x64（192.168.0.112）、Ubuntu 22.04.5 arm64（192.168.0.119）、安卓真机（已连数据线）、鸿蒙真机（已连数据线）。
> 敏感信息规则：测试 URL/用户/密码/凭证/API KEY 一律不落盘，报告用占位符（如 `<API_KEY>`、`<HOST>`）。

## A. 基本功能四项（每端必测）

| # | 用例 | 步骤 | 预期 | 环境 |
|---|---|---|---|---|
| A1 | API KEY 设置 | 设置 → 模型 → 填入 DeepSeek API KEY（界面回填，零落盘） | 保存成功；对话可用 | 全部 5 端 |
| A2 | 创建工作区 | 新建工作区（沙箱内测试目录，如 `dsh-func-test-0.4.0`） | 工作区创建成功、会话可发起 | 全部 5 端 |
| A3 | 对话 | 发送"介绍一下你自己" | DeepSeek 模型真实应答，无报错 | 全部 5 端 |
| A4 | 图片分析 | 上传测试图（红圆/绿正方形/蓝三角）发起分析 | 多模态识别正确 | 全部 5 端 |

## B. 版本与产物核对

| # | 用例 | 步骤 | 预期 | 环境 |
|---|---|---|---|---|
| B1 | 应用版本 | 安装包/APK/HAP 版本元数据 | 0.4.0（android/ark versionCode 400，hos versionCode 1300） | 全部 |
| B2 | dsh 基线 | 产物内 dsh-dist/node_modules/@deepseek-ai/dsh version | 0.4.0-rc.1 | desktop/hos/ark/android |
| B3 | 补丁生效 | 启动后无欢迎引导页；目录选择走 browse/选择器；无 HMR 报错 | 补丁行为保持 | desktop/hos |
| B4 | 无旧版本串 | grep 产物与仓库文档 0.3.0 / dsh-v0.3.0-rc.5 残留（排除历史日志/specs 历史记录） | 仅历史记录保留 | 全部 |
| B5 | dsh-market | 产物内 dshmarket 版本 | 1.88.11 | 全部 |

## C. 端侧环境能力矩阵抽查（对照能力对照清单，移动端抽样）

| # | 能力 | desktop 专项 | 移动端抽样 |
|---|---|---|---|
| C1 | 文件读写（工作区内） | 创建/编辑/读取 | 安卓/鸿蒙同 |
| C2 | 列目录 / grep / glob | tool-fs-search（打包 rg） | 安卓 rg-emulation / 鸿蒙 fs-search |
| C3 | 命令执行 | tool-bash（Windows PowerShell / Linux bash） | 安卓 mksh 白名单 / 鸿蒙 sh 哨兵 |
| C4 | web_fetch | 真实请求 | — |
| C5 | 子 agent / todo / ask | 预设全挂载 | 安卓/鸿蒙抽 |
| C6 | 图片 read_image + 缩略图 | sharp 原生 | 安卓 JNI / 鸿蒙 sharp stub |
| C7 | 文件围栏 + 提权审批 | fs-sandbox + approval | — |
| C8 | 插件市场 | dshmarket 随包安装/卸载 | 安卓/鸿蒙 E2E 抽（如可） |
| C9 | GIT 工具 | 系统 git | 安卓 isomorphic 抽 |
| C10 | 通知/托盘/窗口状态 | 桌面三项 | 安卓通知 / 鸿蒙通知 |
| C11 | PTY/终端面板 | 真 PTY（Linux/mac） | 安卓 PTY（111）/ 鸿蒙无 |
| C12 | 单实例锁 | requestSingleInstanceLock | 安卓 singleTask / 鸿蒙 multiInstance |

## D. 平台专项

| # | 用例 | 预期 | 环境 |
|---|---|---|---|
| D1 | 三仓对齐（dsh-desktop @main / upstream dsh dsh-v0.4.0-rc.1 / dsh-market v1.88.11） | 检出成功 | Ubuntu arm64 |
| D2 | electron-forge make 全量（deb/rpm/zip） | MAKE_EXIT=0，产物 aarch64 | Ubuntu arm64 |
| D3 | Xvfb（:99 无 root）+ Playwright arm64 Chromium | 自动化通路可用 | Ubuntu arm64 |
| D4 | A1-A4 四项端到端 | 全部 PASS | Ubuntu arm64 |
| D5 | deb 安装/卸载 + dsh 终端命令菜单（rc.1 新特性：从应用菜单安装/修复/移除 dsh 终端命令） | 安装成功、菜单项可用 | Debian 12 |
| D6 | A1-A4 四项端到端 | 全部 PASS | Debian 12 |
| D7 | APK 安装 + 启动 + 四项 | 全部 PASS | 安卓真机 |
| D8 | HAP 安装 + 启动 + 四项 | 全部 PASS | 鸿蒙真机 |

## E. 安全检查

| # | 用例 | 预期 |
|---|---|---|
| E1 | 文档/日志中敏感信息扫描（IP、SSH 密码、API KEY、签名口令） | 零落盘；报告一律占位符 |
| E2 | git 提交内容扫描（.env/keystore/signing.*/凭证） | 无敏感文件暂存 |
| E3 | 测试后清理（远程机器测试目录、临时文件） | 无残留 |