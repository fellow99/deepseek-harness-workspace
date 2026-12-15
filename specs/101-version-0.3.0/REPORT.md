# 101-version-0.3.0（rc.2 轮）执行成果报告

> 生成：2026-12-15（夜间连续执行）｜ 流程：specs-based-devflow 连续模式
> 状态：**主流程全部完成；3 项测试因环境事件阻塞（网络/USB），待条件恢复补测**

## 一、交付总览

| 工程 | 版本 | dsh 基线 | tag v0.3.0 | 产物 |
|---|---|---|---|---|
| deepseek-harness | — | `dsh-v0.3.0-rc.2`（3c8592f541，用户手工分支） | —（上游 tag） | 各壳构建验证通过 |
| dsh-desktop | 0.3.0 | `dsh-v0.3.0-rc.2` | `b58ba51` | Windows x64 安装目录包（exe 0.3.0 / dsh 0.3.0-rc.2） |
| dsh-desktop-hos | 0.3.0 | `dsh-v0.3.0-rc.2` | `98df77d` | 签名 HAP 402MB（versionName 0.3.0 / versionCode 1200） |
| dsh-desktop-ark | 0.3.0 | `dsh-v0.3.0-rc.2` | `9ae2386` | 签名 HAP 106MB（0.3.0 / 300） |
| dsh-desktop-android | 0.3.0 | `dsh-v0.3.0-rc.2` | `ac71ca4` | APK full-release（0.3.0 / 300），已真机覆盖安装 |
| dsh-desktop-website | — | — | `d1581c9` | 页面/README 版本串 rc.2 |
| 父工程 | — | — | `8ba23bd` | README ×2 + 全部子模块指针与 tag 精确对齐 + specs 入库 |

CI：desktop `ci.yml`/`release.yml` → `dsh-v0.3.0-rc.2`；android `android-build.yml` → `DSH_HARNESS_REF=rc.2`、`DSH_MARKET_REF=4c6728e`。

各工程 tag 均为「删旧 v0.3.0 → 新提交重打」；**所有提交未 push**（需求未要求推送）。

## 二、上游 rc.1→rc.2 冲突评估结论（需求要求的汇报项）

- 68 提交 / 4112 文件，剔除 docs/snapshots 后与各壳补丁位点**唯一交集为根 package.json**（版本串、CI 脚本、devDep 清理），`postinstall` 补丁上下文未变 → **补丁零重锚，无破坏性冲突**。
- 实测新增要点：Computer Use 插件页开关、cua-mcp 模板、legacy `agents` 配置兼容修复、会话面板修复。
- 无与各壳架构冲突的变化。

## 三、审查轮（requesting / receiving code review）

- **首审**：1 Critical + 5 Important + 5 Minor（总体 Not ready）。
- **全部处置**：C-1 父指针滞后→对齐提交；I-1 desktop README 滞后→rc.2/4c6728e；I-2 hos `dsh-fs-hardlink-fallback.patch` 为被取代的旧实现且干净基线上无法 apply→移除并干净快照回放验证；I-3 specs 入库；I-4 dsh-market 三方版本不一致→统一 build-tested `4c6728e`；Minor 1/2 文档滞后→已修；新发现 Minor A/B（desktop 补丁计数、android README 头）→已修。
- **复审**：5 项验证全 PASS（指针==tag、补丁序列干净重放、版本串一致、openharmony.ts 自愈、提交规范+敏感信息零命中）。
- 测试阶段还发现并修复了一个真实功能 bug：**「添加工作区」点击无响应**（native-picker 补丁的 Electron 判据在子进程 Node Host 架构下失效）→ `DSH_DESKTOP_SHELL=1` 环境标记方案，Windows 实测通过。

## 四、测试结果（详见 logs/20261215-1/TEST_REPORT.md）

- ✅ **Windows x64 全过**：API KEY 已配置（设置页证实）、工作区创建（browse 对话框）、对话、图片分析（红圆/绿方/蓝三角全部识别正确）、产物版本核对、最小窗口 400x300 钳制验证。
- ⏸ **安卓真机**：APK 已覆盖安装（`adb install -r` Success，未卸载）；系统死机后 USB 断连，四项功能实测待重连。
- ⏸ **Debian x64 / Ubuntu arm64**：本机有线网口掉线（APIPA），两机不可达（WOL 无效）；119 机上已完成三仓对齐 + 依赖安装 + 反向隧道打通，网络恢复后可直接续跑 `make` 与 Playwright 四项。
- ✅ 安全检查：全部提交零密钥值、API KEY 零落盘；hos 签名凭据仅存工作树未提交。

## 五、留待用户决策 / 待办

1. **hos bundleName**：本地签名证书绑定 `top.fellow99.dsh.DshDesktop`，已提交仓库值为 `top.fellow99.dsh.DshDesktopHos`。当前按 rc.1 轮先例保持本地适配；是否长期统一（涉及证书重签）待定。
2. **推送**：所有仓库提交与 tag 均未 push，确认后即可推送。
3. **补测**：安卓真机四项、Debian/arm64 打包与测试（环境恢复后按 tasks.md T2/T3/T4 续跑）。
4. dsh-market 若后续打 `v1.88.2` 发布 tag，可将各处 `4c6728e` ref 换成 tag 以便维护。

## 六、过程事件（透明记录）

- 本机有线网掉线（唯一 WLAN 热点接口存活）→ 用 SSH 反向隧道共享本机代理完成 119 的仓库同步与依赖安装。
- 约 10:10 系统死机一次，重启后重新打包，无数据损失。
- 工作区遗留本地态（有意不提交）：hos `AppScope/app.json5`（签名适配）；dsh-market / harmonypc-electron 未跟踪内容（进入本需求前即存在）。
