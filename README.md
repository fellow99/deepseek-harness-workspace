[中文](./README_zh.md) | English

---

# DeepSeek Harness Workspace

> A single-repo workspace aggregating every project required to ship [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) as a first-class desktop app — on Windows/Linux/macOS via an Electron shell, on HarmonyOS through **two independent editions** (**Electron on HarmonyOS Edition** `dsh-desktop-hos`, which keeps the Electron runtime, and **HarmonyOS Edition** `dsh-desktop-ark`, ArkWeb + an in-process Node runtime), and on **Android** via `dsh-desktop-android` (system WebView + an in-process Node runtime). All repositories are pinned as **git submodules** so the workspace layout reproduces the exact sibling-directory structure each wrapper's build scripts expect (`../deepseek-harness`, `../dsh-market`, `../harmonypc-electron`).

---

## What is this

DeepSeek Harness (`dsh`) is an open-source agent harness by DeepSeek AI, built on an "everything is a plugin" architecture; its native entry is `dsh web` (a browser Web UI). Four sibling wrapper projects turn that Web UI into native apps — fully reusing the dsh frontend and hosting the dsh Host in-process:

- **`dsh-desktop`** — an Electron desktop shell for Windows / Linux / macOS
- **`dsh-desktop-hos`** — **Electron on HarmonyOS Edition**: a HarmonyOS port (2in1 / tablet, packaged as a HAP) running on the Electron-on-HarmonyOS runtime
- **`dsh-desktop-ark`** — **HarmonyOS Edition**: the same dsh Host on an embedded Node runtime, rendered by the system ArkWeb (no Electron, no bundled Chromium)
- **`dsh-desktop-android`** — **Android Edition**: the same dsh Host on an embedded Node runtime (libnode v26.13.0), rendered by the system WebView (APK). Highlights: **full-featured PTY terminal (node-pty)**, a **bundled CLI** (node / python / git / uv / pnpm + npm / npx / corepack / pip), and **system built-ins** (toybox · awk/sed/tr · tar/gzip · sha256sum · curl · ping · pm · getprop · logcat); see [dsh-desktop-android/docs/安卓常规终端命令.md](dsh-desktop-android/docs/安卓常规终端命令.md)

The runtime plumbing behind the HarmonyOS Edition is published as **ohpm packages** on the OpenHarmony central repository: **`@fellow99/node-bridge`** is the ArkTS component library that embeds a real Node.js runtime (`NAPI bootstrap + dlopen + node::Start`) inside the app's own process, and **`@fellow99/node-runtime`** ships the `libnode.so` engine (versioned = Node version, SHA-256-locked); `dsh-desktop-ark` consumes both as regular ohpm dependencies. All wrappers consume the same upstream building blocks; this workspace is the container that keeps those building blocks (as submodules) side by side, so every wrapper can be cloned, built, and developed in one place — with their `../sibling` references resolving inside the workspace.

## Repository layout

```
deepseek-harness-workspace/            # this repo — submodule container
├── dsh-desktop/          # [submodule] Electron desktop wrapper (Windows/Linux/macOS)
├── dsh-desktop-hos/      # [submodule] Electron on HarmonyOS Edition (2in1/tablet, HAP)
├── dsh-desktop-ark/      # [submodule] HarmonyOS Edition — ArkWeb + in-process Node (HAP)
├── dsh-desktop-android/ # [submodule] Android Edition — system WebView + in-process Node (APK)
├── deepseek-harness/                  # [submodule] dsh — the wrapped agent host (upstream)
├── dsh-market/                        # [submodule] visual plugin marketplace (npm pkg "dshmarket")
├── dsh-plugins/                       # (plain dir) generic, shareable dsh plugins — one dir per plugin, named dsh-plugin-XXX
├── skills/                            # (plain dir) generic, shareable dsh tool skills — one dir per skill, kebab-case name
├── harmonypc-electron/                # [submodule] Electron-on-HarmonyOS runtime (Electron 37 / Node 22.17.0)
├── dsh-desktop-website/  # [submodule] product website for the four editions
└── harmonypc-electron-versions/       # (plain dir, not a submodule) runtime release archives + Electron header guides
```

### Roles at a glance

| Directory | Role | Consumed by |
|---|---|---|
| `dsh-desktop` | Electron desktop shell — the primary wrapper | — |
| `dsh-desktop-hos` | **Electron on HarmonyOS Edition** — HarmonyOS port on the Electron runtime | — |
| `dsh-desktop-ark` | **HarmonyOS Edition** — ArkWeb shell + in-process Node; no Electron | — |
| `dsh-desktop-android` | **Android Edition** — system WebView shell + in-process Node; no Electron | — |
| `deepseek-harness` | The wrapped agent host (`dsh`, upstream source reference) | all wrappers |
| `dsh-market` | Built-in visual plugin marketplace | all wrappers |
| `dsh-plugins` | **Generic, shareable** dsh plugins — one directory per plugin, named `dsh-plugin-XXX`. Currently empty but for its own README (see [`dsh-plugins/README.md`](dsh-plugins/README.md)); wrapper-specific plugins live inside their wrapper | any wrapper |
| `skills` | **Generic, shareable** dsh tool skills — one directory per skill, kebab-case name. Currently empty but for its own README (see [`skills/README.md`](skills/README.md)); wrapper-specific skills live inside their wrapper | any wrapper |
| `harmonypc-electron` | Electron-on-HarmonyOS runtime (native SOs + ArkTS bridge) | `dsh-desktop-hos` |
| `dsh-desktop-website` | Product website for the four editions | — |
| `harmonypc-electron-versions` | Electron-on-HarmonyOS release archives (v34/v37/v40) + Node-header guides for rebuilding native modules like `better-sqlite3` | harmony tooling |

### Plugin convention

First-party dsh plugins are split into **two tiers**, distinguished by who can consume them:

| Location | Tier | Naming |
|---|---|---|
| `dsh-plugins/` (this workspace) | **Generic / shareable** — depends on no wrapper-specific patch, so any shell can consume it | `dsh-plugin-XXX` |
| `<wrapper>/plugins/` (e.g. [`dsh-desktop-hos/plugins/`](dsh-desktop-hos/plugins/)) | **Wrapper-specific** — depends on that wrapper's own patch set / profile / runtime adaptations; baked into the package at build time and **all loaded by default** | `harmony-plugin-XXX` for the harmony wrapper |

In both tiers the directory name is also the package `name` (a bare, unscoped name), where `XXX` names the function the plugin adds. The test for which tier a plugin belongs to: *"would it still work if installed into another dsh shell?"* Yes → generic; no → wrapper-specific.

Plugins are plain ESM (`lib/index.js`, no build step). Each consuming wrapper materializes the plugins it wants into its own shipped `dsh-dist/node_modules/` at collect time, then mounts them from an agent-preset row.

> The only plugin written so far — the `delete`/`move` file tools — is **wrapper-specific**: it needs the harmony wrapper's `dsh-fs-remove-primitive` patch for `ctx.fs.remove`, so it lives at [`dsh-desktop-hos/plugins/harmony-plugin-fs-mutate/`](dsh-desktop-hos/plugins/harmony-plugin-fs-mutate/). That is also why `dsh-plugins/` is currently empty but for its own README. See [`dsh-plugins/README.md`](dsh-plugins/README.md) and [`dsh-desktop-hos/plugins/README.md`](dsh-desktop-hos/plugins/README.md).

### Skill convention

Tool skills follow the same **two-tier split** as plugins:

| Location | Tier | Consumed by |
|---|---|---|
| `skills/` (this workspace) | **Generic / shareable** — applies to any dsh shell | any wrapper |
| `<wrapper>/skills/` (e.g. [`dsh-desktop-hos/skills/`](dsh-desktop-hos/skills/)) | **Wrapper-specific** — describes that wrapper's own runtime (sandbox, packaging paths, capability gaps) | that wrapper only |

Unlike plugins, **skill names carry no prefix**: a skill is named by function in kebab-case, because its `name` is a *model-visible identifier* and the string a human types after `/name` — ownership is expressed by the **directory**, not the name. The convention is that the directory name equals the frontmatter `name`; note that dsh does **not** validate this.

A skill is either `<name>/SKILL.md` (directory bundle, may carry resources) or `<name>.md`, and only the **top level** of a skill root is scanned — a nested `**/SKILL.md` is not discovered. Frontmatter requires `name` + `description`, plus optional `whenToUse` / `metadata` / `disable-model-invocation` / `user-invocable` (the camelCase legacy keys are rejected).

**Loading semantics — do not describe this as "loaded at startup".** The model automatically sees only the skill **catalog** (name, plus a description truncated to 500 chars), injected as a durable user-role message before a session's **first request**. A skill **body** loads on demand — when the model calls the `skill` tool, or a human types `/name` — and bodies are never cached.

**Generic skills do not load themselves.** Each wrapper opts in; dsh's mechanism is `customSkillDirs`, which is how the shipped `cordis` preset points `skill-filesystem` at its own `skills/`.

> The only skill written so far — `harmony-runtime-capabilities` — is **wrapper-specific** (it documents the HarmonyOS HAP sandbox, `hmdfs`, and this build's capability gaps), so it lives at [`dsh-desktop-hos/skills/harmony-runtime-capabilities/`](dsh-desktop-hos/skills/harmony-runtime-capabilities/). That is why `skills/` is currently empty but for its own README. See [`skills/README.md`](skills/README.md) and [`dsh-desktop-hos/skills/README.md`](dsh-desktop-hos/skills/README.md).

### Current versions

| Project | Version | dsh version |
|---|---|---|
| `dsh-desktop` | **0.4.0** | `dsh-v0.4.0-rc.1` |
| `dsh-desktop-hos` | **0.4.0** | `dsh-v0.4.0-rc.1` |
| `dsh-desktop-ark` | **0.4.0** (built; on-device verification pending) | `dsh-v0.4.0-rc.1` |
| `dsh-desktop-android` | **0.4.0** (built; 0.4.0 on-device verification pending) | `dsh-v0.4.0-rc.1` |
| `deepseek-harness` (submodule pin) | — | `dsh-v0.4.0-rc.1` |

Each wrapper pins its own upstream dsh tag, which selects the matching `patches/<dsh-tag>/` in each project's
build script. When any wrapper advances, update this table together with the product READMEs.

## Shared architecture

`dsh` has completed its **Host/Client split**, and its webserver **serves both the SPA dist and `/api`**. All wrappers therefore use the same **in-process Host + webserver + same-origin data plane**:

- The wrapper hosts the dsh Host in-process (webserver + apiProxy + connection, all on one bound port): the Electron wrappers run it in the Electron Node-mode main process; the HarmonyOS and Android Editions run it on an embedded Node runtime inside the app process.
- Once ready, the view loads that webserver and runs the **standard, unmodified dsh Web UI**, reusing its existing `WebApiClient` (HTTP uplink + WebSocket downlink).
- Result: **zero CORS, zero auth, zero custom protocol, zero new IPC carrier — zero upstream changes**.

### Platform-specific adaptations

| Aspect | Desktop (Electron) | HarmonyOS · Electron on HarmonyOS Edition | HarmonyOS Edition (ArkWeb + Node) | Android Edition (WebView + Node) |
|---|---|---|---|---|
| Target platforms | Windows / Linux / macOS | HarmonyOS 2in1 / tablet (HAP) | HarmonyOS 2in1 / tablet (HAP) | Android phones/tablets (APK; arm64-v8a) |
| Runtime | Electron 43 (bundled) | Electron 37 on HarmonyOS (`harmonypc-electron`) | System ArkWeb + Node v26.13.0 (`@fellow99/node-runtime`, ohpm) | System WebView + Node v26.13.0 small-icu (sha256-locked `libnode.so`) |
| Webserver binding | `127.0.0.1:<free port>` | `0.0.0.0:<free port>` + LAN IP with `Host`/`Origin` rewrite (HarmonyOS loopback isolation) | `127.0.0.1:<free port>` (same-origin loopback) | `127.0.0.1:<free port>` + one-time `?token=` |
| dsh patches | 6 (HMR off · native picker off · welcome notice off · Electron subprocess/sandbox node bridges) | 10 (allow all interfaces · flock/hardlink/rename · `ctx.fs` primitives · extra writable roots · attachment fsync · rebrand) | 0 (profile/bundle + seam plugins + audited shims) | 0 (profile/bundle + seam plugins + materialize-time patches + audited shims) |
| Status | v0.4.0 — packaging works; tray / notifications / clipboard / window state | v0.4.0 — built and signed (HAP 0.4.0/1300; dsh rc.1); device re-verification for 0.4.0 pending (0.3.0 verified) | v0.4.0 — built (HAP 0.4.0/400, dsh rc.1); 0.3.0 device-verified on HarmonyOS 6.1.0.135 (API 24) | v0.4.0 — built (APK 0.4.0/400, dsh rc.1); 0.4.0 on-device verification pending (0.3.0 real-device verified) |

## Capability matrix

A simplified, icon-only view across the four editions. Every cell is verified
against each edition's source code. The full 42-row, source-anchored matrix
(with the discrepancy ledger) lives in [`docs/能力对照清单.md`](docs/能力对照清单.md).

**Legend**: ✅ verified available · 🟢 shipped in source, device/E2E verification pending · ⚠️ limited/partial · ❌ unavailable or intentionally not built · ⏸ deferred

| Capability | Desktop | Electron on HarmonyOS | HarmonyOS Edition | Android Edition |
|---|---|---|---|---|
| File read / list / write | ✅ | ✅ | ✅ | ✅ |
| Delete / move / copy / chmod | ✅ | ✅ | ❌ | 🟢 |
| Shell commands | ✅ | ✅ | ⚠️ | 🟢 |
| PTY / terminal panel | ✅ | ❌ | ❌ | ✅ |
| Terminal commands (usable CLI set) | ✅ (full host-OS CLI: bash/zsh/PowerShell, git/curl/python/…) | 🟢 (resident mksh + toybox set) | ⚠️ (exec in tree, EACCES pending) | 🟢 (resident mksh + bundled CLI git/node/npm/pnpm/python/pip/uv + built-in toybox/awk/curl/pm/getprop/logcat) |
| Search & glob (ripgrep) | ✅ | ✅ | ❌ | ✅ |
| web_search / web_fetch | ✅ | ✅ | ⚠️ | ✅ |
| File export / sharing | ✅ | ⚠️ | ⚠️ | 🟢 |
| Background jobs | ✅ | ⚠️ | ⚠️ | ✅ |
| Subagents | ✅ | ✅ | ⚠️ | ✅ |
| todo / goal / present / ask user | ✅ | ✅ | ✅ | ✅ |
| Skills | ✅ | ✅ | ⚠️ | ⚠️ |
| workflow / ralph | ✅ | ❌ | ❌ | ❌ |
| read_image | ✅ | ✅ | ✅ | ✅ |
| Plugin marketplace | ✅ | ✅ | ✅ | 🟢 |
| Git | ✅ | ✅ | ✅ | 🟢 |
| System notifications | ✅ | ❌ | ⚠️ | 🟢 |
| Clipboard image / text | ✅ | ⚠️ | ⚠️ | 🟢 |
| Open external links | ✅ | ❌ | ⚠️ | 🟢 |
| Workspace directory picker | ✅ | ⚠️ | ✅ | ✅ |
| Escalation approval | ✅ | ✅ | ⚠️ | ⚠️ |
| Background keep-alive | ✅ | ⚠️ | ⚠️ | 🟢 |
| Tray / status-bar icon | ✅ | ✅ | ❌ | ❌ |
| Single instance | ✅ | ❌ | ⚠️ | ✅ |
| Window state / fullscreen | ✅ | ✅ | ❌ | ❌ |
| Sandboxed process execution | 🟢 | ❌ | ❌ | ❌ |
| Launch at login | ⏸ | ❌ | ❌ | ❌ |
| DeepSeek Harness branding | ✅ | ⚠️ | ✅ | ✅ |

Notes:

- Android is v0.4.0: built (0.4.0 on-device verification pending; 0.3.0 real-device verified; functional + end-side capability self-checks passed); a few 🟢 cells (e.g. market E2E) still await closure.
- workflow/ralph is unavailable on the HarmonyOS ArkWeb and Android editions (no spawnable Node helper). The PTY terminal panel is unavailable on the two HarmonyOS editions (Electron-on-HarmonyOS: no node-pty; HarmonyOS ArkWeb: no terminal backend).
- The Electron on HarmonyOS Edition ships without DeepSeek Harness branding per AppGallery listing compliance.

## Specifications

The workspace keeps a two-level as-built specification set:

- **Parent** — [`specs/`](specs/): overall architecture, technology, constitution, overall spec/plan, plus shared `0XX` modules (`011-version-*`, `012-building-workflow`, `013-branding`).
- **Each edition** — `dsh-desktop/specs/`, `dsh-desktop-hos/specs/`, `dsh-desktop-ark/specs/`, `dsh-desktop-android/specs/`: edition-specific `1XX` base modules and `2XX` plugin modules.

Module numbers are contractual: `0XX` = shared requirements, `1XX` = edition base features aligned to the Android baseline, `2XX` = patches/plugins. See [`specs/constitution.md`](specs/constitution.md) for the rules and the parent/subproject documentation split.

## Getting started

```bash
git clone --recursive https://github.com/fellow99/deepseek-harness-workspace.git
cd deepseek-harness-workspace
git submodule update --init --recursive   # refresh all pinned submodules
```

The workspace layout already satisfies each wrapper's sibling prerequisites (`../deepseek-harness`, `../dsh-market`, `../harmonypc-electron`). Build and run instructions are maintained inside each wrapper and may drift from this overview:

- **Desktop**: see [`dsh-desktop/README.md`](dsh-desktop/README.md) (`npm run build:dsh` applies the patches and builds dsh + dsh-market, then `npm start` / `npm run package`).
- **Electron on HarmonyOS Edition**: see [`dsh-desktop-hos/README.md`](dsh-desktop-hos/README.md) (three-stage build `collect-runtime → build-dsh → collect-dsh`, then HAP build + signing via DevEco Studio / hvigor).
- **HarmonyOS Edition**: see [`dsh-desktop-ark/README.md`](dsh-desktop-ark/README.md) (ohpm install (`@fellow99/node-bridge` + `@fellow99/node-runtime`) → assemble the payload → `hvigorw assembleHap`; specifications live in [`dsh-desktop-ark/specs/`](dsh-desktop-ark/specs/)).

> The Electron-on-HarmonyOS build's first stage copies its runtime from `../harmonypc-electron`; the HarmonyOS Edition pulls `libnode.so` from the ohpm package `@fellow99/node-runtime@24.2.0`, SHA-256-locked by the bundled `runtime.lock.json`.

## Submodules

All entries are recorded in [`.gitmodules`](.gitmodules):

| Path | Remote |
|---|---|
| `dsh-desktop` | https://github.com/fellow99/dsh-desktop.git |
| `dsh-desktop-hos` | https://github.com/fellow99/dsh-desktop-hos.git |
| `dsh-desktop-ark` | https://github.com/fellow99/dsh-desktop-ark.git |
| `dsh-desktop-android` | https://github.com/fellow99/dsh-desktop-android.git |
| `deepseek-harness` | https://github.com/deepseek-ai/deepseek-harness.git |
| `dsh-market` | https://github.com/dsh-market/dsh-market.git |
| `harmonypc-electron` | https://atomgit.com/jianguoxu/harmonypc-electron.git |
| `dsh-desktop-website` | https://github.com/fellow99/dsh-desktop-website.git |

Advance the pinned commits (e.g. to pick up a new dsh release) with `git submodule update --remote`, then commit the new pointers.

## License

[MIT](LICENSE) © 2026 fellow99
