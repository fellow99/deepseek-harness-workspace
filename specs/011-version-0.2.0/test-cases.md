# 测试用例 — 版本更新 0.2.0

需求编号：011-version-0.2.0

## 一、dsh-desktop（本地功能测试）

| ID | 用例 | 步骤 | 预期 |
|---|---|---|---|
| D1 | 打包成功 | `pnpm i && npm run package` | exit 0，产出 out/DSH Desktop-win32-x64/ |
| D2 | 补丁全部应用 | build:dsh 阶段 git apply | 3 补丁均 apply，无冲突 |
| D3 | 版本正确 | 打包产物内 dsh 版本/包版本 | package.json version=0.2.0 |
| D4 | 设置 API KEY | 启动 exe → 设置 → DeepSeek API KEY 填入 | 保存成功，无报错 |
| D5 | 创建工作区 | 新建一个工作区 | 工作区创建成功，列表可见 |
| D6 | 一次对话 | 在工作区发起一次对话并发送消息 | 收到模型回复，对话正常渲染 |

## 二、dsh-desktop-website

| ID | 用例 | 预期 |
|---|---|---|
| W1 | 版本展示 | index.html/index_zh.html/README.md 均为 0.2.0/dsh-v0.2.0-rc.2，无 0.1.7/0.1.5 残留 |

## 三、回归（收尾）

| ID | 用例 | 预期 |
|---|---|---|
| R1 | dsh-desktop 产物版本 | 0.2.0 |
| R3 | 父 README 版本表 | dsh-desktop 0.2.0/dsh-v0.2.0-rc.2 |
| R4 | git 提交前缀 | 全部符合 Conventional Commits（git-commit 技能） |
| R5 | 无敏感信息 | 补丁/提交/文档无 API KEY |
