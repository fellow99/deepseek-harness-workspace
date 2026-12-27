# 测试用例 — 版本更新 0.3.0（101-version-0.3.0）

> 依据 `docs/能力对照清单.md`（42 行矩阵 × 4 壳）与用户指定测试项。执行环境：Windows x64 本机、Debian 12 x64（192.168.0.112）、Ubuntu 22.04.5 arm64（192.168.0.119）、安卓真机（鸿蒙暂缓）。

## A. 基本功能四项（每端必测）

| # | 用例 | 步骤 | 预期 | 环境 |
|---|---|---|---|---|
| A1 | API KEY 设置 | 设置 → 模型 → 填入 DeepSeek API KEY（环境变量注入，不落盘） | 保存成功；对话可用 | 全部 |
| A2 | 创建工作区 | 新建工作区（沙箱内测试目录，如 `dsh-func-test-0.3.0-rc5`） | 工作区创建成功、会话可发起 | 全部 |
| A3 | 对话 | 发送"介绍一下你自己" | DeepSeek 模型真实应答，无报错 | 全部 |
| A4 | 图片分析 | 上传测试图（红圆/绿正方形/蓝三角）发起分析 | 多模态识别正确 | Windows / Debian / arm64 / 安卓 |

## B. 版本与产物核对

| # | 用例 | 步骤 | 预期 | 环境 |
|---|---|---|---|---|
| B1 | 应用版本 | 安装包/APK/HAP 版本元数据 | 0.3.0（android versionCode 300） | 全部 |
| B2 | dsh 基线 | 产物内 dsh-dist/node_modules/@deepseek-ai/dsh version | 0.3.0-rc.5 | desktop/hos |
| B3 | 补丁生效 | 启动后无欢迎引导页；目录选择走 browse；无 HMR 报错 | 补丁行为保持 | desktop/hos |
| B4 | 无旧版本串 | grep 产物与仓库文档 0.2.2 / dsh-v0.2.2-rc.3 残留（排除历史日志） | 仅历史记录保留 | 全部 |

## C. 端侧环境能力矩阵抽查（对照能力对照清单desktop 列，移动端抽样）

| # | 能力 | desktop 专项 | 移动端抽样 |
|---|---|---|---|
| C1 | 文件读写（工作区内） | 创建/编辑/读取 | 安卓同 |
| C2 | 列目录 / grep / glob | tool-fs-search（打包 rg） | 安卓 rg-emulation |
| C3 | 命令执行 | tool-bash（Windows PowerShell / Linux bash） | 安卓 mksh 白名单 |
| C4 | web_fetch | 真实请求 | — |
| C5 | 子 agent / todo / ask | 预设全挂载 | 安卓抽 |
| C6 | 图片 read_image + 缩略图 | sharp 原生 | 安卓 JNI |
| C7 | 文件围栏 + 提权审批 | fs-sandbox + approval | — |
| C8 | 插件市场 | dshmarket 随包安装/卸载 | 安卓 E2E 抽（如可） |
| C9 | GIT 工具 | 系统 git | 安卓 isomorphic 抽 |
| C10 | 通知/托盘/窗口状态 | 桌面三项 | 安卓通知 |
| C11 | PTY/终端面板 | 真 PTY（Linux/mac） | 安卓 PTY（111） |
| C12 | 单实例锁 | requestSingleInstanceLock | 安卓 singleTask |

## D. arm64 专项（Ubuntu 22.04.5 arm64 @192.168.0.119）

| # | 用例 | 预期 |
|---|---|---|
| D1 | 三仓对齐（dsh-desktop @main / upstream dsh dsh-v0.3.0-rc.5 / dsh-market v1.88.11） | 检出成功 |
| D2 | electron-forge make 全量（deb/rpm/zip） | MAKE_EXIT=0，产物 aarch64 |
| D3 | Xvfb（:99 无 root）+ Playwright arm64 Chromium | 自动化通路可用 |
| D4 | A1-A4四项端到端 | 全部 PASS |

## E. 安全检查

| # | 用例 | 预期 |
|---|---|---|
| E1 | 文档/日志中敏感信息扫描（IP、SSH 密码、API KEY） | 零落盘；报告一律占位符 |
| E2 | git 提交内容扫描（.env/keystore/凭证） | 无敏感文件暂存 |
