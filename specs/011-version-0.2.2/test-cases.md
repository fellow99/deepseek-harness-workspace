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
