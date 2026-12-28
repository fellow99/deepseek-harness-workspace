# 交付报告 — 版本更新 0.4.0（011-version-0.4.0）

> 日期：2026-12-28 ｜ 基线：deepseek-harness `dsh-v0.4.0-rc.1`（a27af8b272）｜ 应用版本：0.4.0

## 一、交付范围与结果

| 工程 | 交付物 | 版本/元数据 | 提交 | tag |
|---|---|---|---|---|
| 父工程 | README/README_zh、specs 011 改号与 0.4.0 规格、子模块指针 | 0.4.0 | `94dbab6` → `8354028` → `58a1d6c` | `v0.4.0`（指向 `58a1d6c`） |
| deepseek-harness | 子模块指针指向 `dsh-v0.4.0-rc.1`（a27af8b272）；无需改代码 | — | — | `dsh-v0.4.0-rc.1` |
| dsh-desktop | `out/DSH Desktop-win32-x64`（exe 0.4.0 / dsh 0.4.0-rc.1 / dshmarket 1.88.11） | 0.4.0 | `20703d6` + `2f07417` | `v0.4.0`（指向 `2f07417`） |
| dsh-desktop-hos | debug 签名 HAP（450.9MB） | 0.4.0 / versionCode 1300 | `e7f1a0e` + `3ea2d04` | `v0.4.0`（指向 `3ea2d04`） |
| dsh-desktop-ark | debug 签名 HAP（113MB） | 0.4.0 / versionCode 400 | `5d12244` | `v0.4.0` |
| dsh-desktop-android | release APK（191MB） | 0.4.0 / versionCode 400 | `3110f6e` | `v0.4.0` |
| dsh-desktop-website | index.html / index_zh.html / README.md 版本更新 | 0.4.0 | `c7fbbff` + `68a6ad9` | `v0.4.0`（指向 `68a6ad9`） |

## 二、上游冲突评估

- dsh-v0.4.0-rc.1 为当前最新版本；自 v0.3.0-rc.5 以来 6825 文件变更。
- 壳工程自有代码对 18 项破坏性 API 零命中；dsh-market 兼容（cordis 4.3.0 满足 peer `^4.0.1`，两参 `ctx.on` 兼容）；CUA 平台门/Node engines 无变化。
- 补丁漂移：desktop 重锚 2 个（disable-hmr、disable-welcome-notice）；hos 重锚 3 个（fs-primitives、hardlink-to-rename、rebrand）+ 复用 welcome-notice；其余原样。ark/android 垫片/物化期锚点全部命中。

## 三、代码审查

- 首审：`requesting-code-review` 子代理（2 Critical + 5 Important + 3 Minor）。
- 修复：`receiving-code-review` 逐项核实后全部闭环（hos README_zh/README 版本串、desktop README 版本串与验证口径、package-lock 版本、specs 索引计数、website 措辞），并重打各仓 `v0.4.0` tag。
- 审查记录：`logs/20261227-1/REVIEW_REPORT.md`。

## 四、测试结果（详见 `logs/20261227-1/TEST_REPORT.md`）

- ✅ Windows x64（本机打包版）：A1-A4 + 端侧能力自检 6/6。
- ✅ 安卓真机：A1-A4 + 端侧能力自检 6/6（release APK 已恢复安装）。
- ✅ 鸿蒙真机 HOS：A1-A4 + 文件/搜索/shell/删除通过（node 脚本限制备注）。
- ✅ 鸿蒙真机 ARK：A1-A4 + 文件读写删通过（shell/grep 按已知边界）。
- ⛔ Debian 12 x64 / Ubuntu 22.04.5 arm64：测试机网络不可达（本机当前网段 192.168.137.x，无法路由 192.168.0.0/24），待网络恢复后补测。

## 五、安全

- API KEY、测试账号/口令、签名凭据均未落盘到仓库/文档/日志；提交 diff 扫描无敏感文件。
- hos 本地 bundleName 适配与 ark build-profile.json5 签名材料保留在工作区未提交。
- 测试日志与报告使用占位符记述。
