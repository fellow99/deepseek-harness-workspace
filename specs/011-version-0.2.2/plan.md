# 实施计划 — 版本更新 0.2.2（rc.1 → rc.3 基线升级）

需求编号：011-version-0.2.2 ｜ 分支：不改动（各壳回移 v0.2.2 tag 除外）｜ 全自动执行 specs-based-devflow（无阶段间暂停）

## 执行顺序（严格串行，依赖关系）

```
[deepseek-harness] 确认 rc.3 分支/tag 就位
        ▼
[补丁重锚] desktop(5) + hos(13) 建 patches/dsh-v0.2.2-rc.3 + --check 校验
        ▼（并行推进，按壳串行构建）
[dsh-desktop] 清理 → 引脚 rc.3 → pnpm i + build:dsh + package → 本地功能测试 → 回移 tag v0.2.2
        ▼
[dsh-desktop-hos] 清理 → 引脚 rc.3 → build-dsh/collect-dsh → HAP 构建（accept engines 风险）→ 真机待次日 → 回移 tag
        ▼
[dsh-desktop-ark] 清理 → 引脚 rc.3 → assemble-payload → package-payload → build-hap → 真机待次日 → 回移 tag
        ▼
[dsh-desktop-android] 清理 → 引脚 rc.3 → 引擎投放 → assemble-payload → package-payload → gradle assemble → 真机待次日 → 回移 tag
        ▼
[dsh-desktop-website] 版本串 rc.1→rc.3 + 回移 tag
        ▼
[代码审查] requesting-code-review + receiving-code-review
        ▼
[收尾] 父 README 版本表 + git 提交（git-commit 前缀）+ 回归确认 + 回移父 tag
```

> 真机测试（android/ark/hos）按用户口径**延后次日**，本计划只做构建 + 桌面本地测试。

## 阶段 0 — deepseek-harness 基线
- [x] 本地分支 `Branch_dsh-v0.2.2-rc.3`（tag `dsh-v0.2.2-rc.3`，HEAD 38a6a5c965）就位，工作树干净。

## 阶段 1 — 补丁重锚（rc.1 → rc.3）
- [x] desktop：新建 `patches/dsh-v0.2.2-rc.3/`（5 补丁复制，`--check` 全过）。
- [x] hos：新建 `patches/dsh-v0.2.2-rc.3/`（13 补丁，3 重锚：extra-writable-roots / fs-write-bytes / rebrand，`--check` 全过）。

## 阶段 2 — dsh-desktop
1. 清理 `out/ dsh-dist/ runtime/ .vite/`。
2. build-dsh.mjs patchDir → `patches/dsh-v0.2.2-rc.3`。
3. `pnpm i && npm run package`（build:dsh 自动 apply rc.3 补丁 + collect + fetch-runtime + forge）。
4. 本地功能测试：API KEY → 工作区 → 对话 → 图片分析。
5. 端侧能力测试（对照 `docs/能力对照清单.md` desktop 列）。
6. 回移 tag `v0.2.2`。

## 阶段 3 — dsh-desktop-hos
1. 清理 `.hvigor/ oh_modules/ dsh-dist/ build/`。
2. build-dsh.mjs patchDir → rc.3。
3. ohpm/pnpm 依赖恢复 → build-dsh（13 补丁）→ collect-dsh → 打 tar → HAP build（deveco-studio-6）。
4. 真机测试 ⏭️ 延后次日；回移 tag `v0.2.2`。

## 阶段 4 — dsh-desktop-ark
1. 清理 `build/ oh_modules/ .hvigor/ payload-stage/`。
2. 上游 pin：verify-upstream.mjs / assemble-payload.mjs → rc.3。
3. assemble-payload --deploy --apply → package-payload → build-hap.sh。
4. 真机测试 ⏭️ 延后次日；回移 tag `v0.2.2`。

## 阶段 5 — dsh-desktop-android
1. 清理 `build/ .gradle/ .kotlin/ app/build/ payload-stage/`。
2. 上游/工程 pin：assemble/package-payload + workflow DSH_HARNESS_REF → rc.3。
3. 引擎投放（node 26.13.0）→ assemble-payload → package-payload → gradlew :app:assembleFullRelease。
4. 真机测试 ⛔ 延后次日；回移 tag `v0.2.2`。

## 阶段 6 — dsh-desktop-website
1. 版本串 rc.1→rc.3（index.html / index_zh.html / README）。

## 阶段 7 — 代码审查
- requesting-code-review：审查本轮 pin/补丁/市场版本变更（Critical/Important/Minor）。
- receiving-code-review：逐条验证，修复 Critical/Important。

## 阶段 8 — 收尾
- 父工程 README / README_zh 版本表更新。
- 各子仓库按 git-commit Conventional Commits 提交。
- 回归确认：产物版本 / 无残留 rc.1 / 无 API KEY。
- 父工程回移 `v0.2.2` tag。

## 工件
- 规格：`specs/011-version-0.2.2/{spec,plan,tasks,test-cases}.md`
- 日志：各壳 `logs/<YYYYMMDD>-<N>/`
