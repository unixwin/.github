<div align="center">

<img src="https://github.com/unixwin.png?size=200" width="96" alt="unixwin logo" />

# unixwin

### Real Bash and Unix commands — native on Windows, Linux, macOS & Android

**No WSL · No MSYS · No POSIX emulation layer**

<p>
  <a href="https://unixwin.dev"><img src="https://img.shields.io/badge/website-unixwin.dev-2ea44f" alt="Website: unixwin.dev" /></a>
  <a href="https://github.com/unixwin/niubash/releases"><img src="https://img.shields.io/github/v/release/unixwin/niubash?label=niubash" alt="Latest niubash release" /></a>
  <a href="https://github.com/unixwin/rubash/releases"><img src="https://img.shields.io/github/v/release/unixwin/rubash?label=rubash" alt="Latest rubash release" /></a>
  <a href="https://github.com/unixwin/WinuxCmd/releases"><img src="https://img.shields.io/github/v/release/unixwin/WinuxCmd?label=WinuxCmd" alt="Latest WinuxCmd release" /></a>
  <a href="https://github.com/unixwin/niu-git/releases"><img src="https://img.shields.io/github/v/release/unixwin/niu-git?label=niu-git" alt="Latest niu-git release" /></a>
  <a href="https://github.com/orgs/unixwin/followers"><img src="https://img.shields.io/github/followers/unixwin" alt="GitHub followers" /></a>
</p>

<p>
  <a href="https://unixwin.dev"><strong>🌐 Website</strong></a> ·
  <a href="https://github.com/unixwin/niubash/releases"><strong>📥 Downloads</strong></a> ·
  <a href="https://unixwin.dev"><strong>📚 Docs</strong></a> ·
  <a href="https://github.com/unixwin/.github/blob/main/CONTRIBUTING.md"><strong>🤝 Contributing</strong></a>
</p>

</div>

**unixwin** builds a native Unix command stack for developers and AI agents, with Windows as the flagship platform and native shell builds across Linux, macOS, and Android: a real Bash shell, the engine and line editor behind it, native Unix coreutils, a native Git distribution, a package manager, and a plugin framework — composable Unix workflows with no WSL and no MSYS emulation layer in between.

## The family

```mermaid
flowchart TD
    U["You — or your AI agent"] --> NB["<b>niubash</b><br/>the shell"]
    NB --> RB["<b>rubash</b><br/>Bash 5.3 engine · Rust"]
    NB --> RL["<b>ruline</b><br/>readline editor · Rust"]
    NB --> WC["<b>WinuxCmd</b><br/>native Unix commands"]
    NB --> NG["<b>niu-git</b><br/>Git without MSYS"]
    NB --> OMN["<b>oh-my-niu</b><br/>plugins &amp; themes"]
    WC --> WPM["<b>wpm</b><br/>package manager"]
```

<table>
  <tr>
    <th align="left" width="190">Project</th>
    <th align="left">What it is</th>
    <th align="left" width="190">Get it</th>
  </tr>
  <tr>
    <td>
      🐂 <a href="https://github.com/unixwin/niubash"><strong>niubash</strong></a><br/>
      <img src="https://img.shields.io/github/stars/unixwin/niubash" alt="niubash stars" />
    </td>
    <td>
      <strong>The shell.</strong> Real Bash for humans and AI agents — REPL, completion, prompt, history, and agent-friendly execution (<code>--ec</code>) on top of the family stack.<br/>
      <sub>Rust · Windows (x64 &amp; ARM64), Linux, macOS &amp; Android (Termux) · no WSL, no MSYS</sub>
    </td>
    <td>
      <a href="https://github.com/unixwin/niubash/releases">Releases</a> ·
      <a href="https://unixwin.dev">Docs</a>
    </td>
  </tr>
  <tr>
    <td>
      🧰 <a href="https://github.com/unixwin/WinuxCmd"><strong>WinuxCmd</strong></a><br/>
      <img src="https://img.shields.io/github/stars/unixwin/WinuxCmd" alt="WinuxCmd stars" />
    </td>
    <td>
      <strong>The commands.</strong> 176 Unix commands in one native Windows executable — real Windows paths, no path-translation pain. Usable standalone today; also serves as niubash's Windows coreutils layer.<br/>
      <sub>C++ &amp; Rust · Windows x64 &amp; ARM64</sub>
    </td>
    <td>
      <a href="https://github.com/unixwin/WinuxCmd/releases">Releases</a> ·
      <a href="https://unixwin.dev">Docs</a>
    </td>
  </tr>
  <tr>
    <td>
      🦀 <a href="https://github.com/unixwin/rubash"><strong>rubash</strong></a><br/>
      <img src="https://img.shields.io/github/stars/unixwin/rubash" alt="rubash stars" />
    </td>
    <td>
      <strong>The engine.</strong> A from-scratch, embeddable GNU Bash 5.3-compatible shell engine in Rust — parser, executor, builtins and all. Compatibility is measured against GNU Bash's upstream corpus.<br/>
      <sub>Rust · embeddable library · Windows, Linux &amp; macOS (Android CI-checked)</sub>
    </td>
    <td>
      <a href="https://github.com/unixwin/rubash/releases">Releases</a> ·
      <a href="https://github.com/unixwin/rubash">Repository</a> ·
      <a href="https://unixwin.dev">Docs</a>
    </td>
  </tr>
  <tr>
    <td>
      ⌨️ <a href="https://github.com/unixwin/ruline"><strong>ruline</strong></a><br/>
      <img src="https://img.shields.io/github/stars/unixwin/ruline" alt="ruline stars" />
    </td>
    <td>
      <strong>The line editor.</strong> A GNU readline 8.x-compatible interactive editor in Rust (including a clean-room <code>readline-abi</code> C layer) powering niubash's REPL, keybindings, and history.<br/>
      <sub>Rust · Windows, Linux, macOS &amp; Android</sub>
    </td>
    <td>
      <a href="https://github.com/unixwin/ruline">Repository</a>
    </td>
  </tr>
  <tr>
    <td>
      🔀 <a href="https://github.com/unixwin/niu-git"><strong>niu-git</strong></a><br/>
      <img src="https://img.shields.io/github/stars/unixwin/niu-git" alt="niu-git stars" />
    </td>
    <td>
      <strong>The Git.</strong> A native Windows Git distribution without MSYS — built with MSVC and schannel TLS, no bash/perl/MSYS2 bundled. Bundled by niubash and installable via <code>wpm</code>; shell-scripted subcommands run through <code>sh</code> on <code>PATH</code>.<br/>
      <sub>MSVC + CMake · Windows x64 &amp; ARM64</sub>
    </td>
    <td>
      <a href="https://github.com/unixwin/niu-git/releases">Releases</a> ·
      <a href="https://github.com/unixwin/niu-git">Repository</a>
    </td>
  </tr>
  <tr>
    <td>
      🎨 <a href="https://github.com/unixwin/oh-my-niu"><strong>oh-my-niu</strong></a><br/>
      <img src="https://img.shields.io/github/stars/unixwin/oh-my-niu" alt="oh-my-niu stars" />
    </td>
    <td>
      <strong>The customization.</strong> The official Oh My-style plugin framework and bundled plugin distribution for niubash — plugins, themes, completions, and prompt customization.<br/>
      <sub>Bash / niubash scripts · plugins are directories, themes are plugins</sub>
    </td>
    <td>
      <a href="https://github.com/unixwin/oh-my-niu/releases">Releases</a> ·
      <a href="https://github.com/unixwin/oh-my-niu">Repository</a>
    </td>
  </tr>
  <tr>
    <td>
      🌐 <a href="https://github.com/unixwin/unixwin.dev"><strong>unixwin.dev</strong></a><br/>
      <img src="https://img.shields.io/github/stars/unixwin/unixwin.dev" alt="unixwin.dev stars" />
    </td>
    <td>
      <strong>The website.</strong> Docs, downloads, and live changelogs for the whole family — the source of <a href="https://unixwin.dev">unixwin.dev</a>.<br/>
      <sub>Astro · day/night themes</sub>
    </td>
    <td>
      <a href="https://unixwin.dev">Visit site</a> ·
      <a href="https://github.com/unixwin/unixwin.dev">Repository</a>
    </td>
  </tr>
</table>

## MSYS-free scope & platforms

- **No MSYS runtime in the core stack:** On Windows, **niubash** (with **rubash** and **ruline**), **WinuxCmd** coreutils, and **niu-git** are native binaries built without MSYS2, Cygwin, or a POSIX emulation DLL.
- **External tools resolve on system `PATH`:** Commands and toolchains outside WinuxCmd (language runtimes, compilers, third-party CLIs, and optional `wpm` packages) resolve through `PATH`. Some `wpm` packages use native forwarding executables.
- **Cross-platform shell availability:** While Windows (x64 & ARM64) carries the full native stack (`niubash` + `WinuxCmd` + `niu-git`), **niubash** also ships native builds for **Linux** (`x86_64` / `aarch64`, including signed `apt` packages), **macOS** (see the release assets for available architectures), and **Android** (`aarch64` / `armv7` `.zip` assets for Termux) using each platform's own system tools.

## Start here

| If you want… | Start with |
| --- | --- |
| A Unix-style shell on Windows, Linux, macOS, or Android | [niubash](https://github.com/unixwin/niubash) — the user-facing shell ([Releases](https://github.com/unixwin/niubash/releases)) |
| Unix commands on Windows, today | [WinuxCmd](https://github.com/unixwin/WinuxCmd) — standalone, one small executable ([Releases](https://github.com/unixwin/WinuxCmd/releases)) |
| A Bash-compatible engine to embed | [rubash](https://github.com/unixwin/rubash) — the shell language engine ([Releases](https://github.com/unixwin/rubash/releases)) |
| A GNU readline-compatible Rust editor | [ruline](https://github.com/unixwin/ruline) — line editor and `readline-abi` |
| Git on Windows without MSYS | [niu-git](https://github.com/unixwin/niu-git) — native Windows Git ([Releases](https://github.com/unixwin/niu-git/releases)) |
| Themes, plugins, prompt customization | [oh-my-niu](https://github.com/unixwin/oh-my-niu) — the configuration ecosystem ([Releases](https://github.com/unixwin/oh-my-niu/releases)) |
| Docs, downloads, changelogs | [unixwin.dev](https://unixwin.dev) — the family portal |

## Why unixwin exists

AI agents, CI jobs, documentation, and developers constantly produce Unix-style commands — `grep`, `find`, `xargs`, `sed`, shell pipelines. On Windows those workflows usually detour through WSL, Git Bash, or per-shell workarounds, and the emulation layer leaks quirks into every script.

unixwin makes that layer native instead: real Bash semantics from a from-scratch engine, real Unix commands built for Windows paths, and predictable behavior for both humans and agents — the shell your fingers already know, and the one your AI agent actually speaks.

## Get involved

- 📖 Read the [contributing guide](https://github.com/unixwin/.github/blob/main/CONTRIBUTING.md) — it covers how work is organized across the family.
- 🐛 Found a bug or a compatibility gap? File it in the repo it belongs to — compatibility reports with a GNU Bash comparison are gold.
- 💬 Questions and ideas are welcome in the relevant repo's issues.

<details>
<summary><strong>Supporting repositories</strong> — the WPM ecosystem and more</summary>

<br/>

| Repository | Role |
| --- | --- |
| [wpm-source](https://github.com/unixwin/wpm-source) | Curated WPM index for standalone Windows command-line binaries |
| [wpm-artifacts](https://github.com/unixwin/wpm-artifacts) | Self-hosted portable binary artifacts for WPM (mirrors + CI builds, sha256 manifests) |
| [wpm-gui](https://github.com/unixwin/wpm-gui) | GUI front-end for the wpm package manager |
| [apt](https://github.com/unixwin/apt) | Signed APT repository for `niubash` on Debian/Ubuntu |
| [winuxcmd-i18n](https://github.com/unixwin/winuxcmd-i18n) | Optional WinuxCmd language catalogs |
| [winuxsh-profiles](https://github.com/unixwin/winuxsh-profiles) | Example configuration profiles and WPM package presets |
| [codex](https://github.com/unixwin/codex) | Lightweight coding agent that runs in your terminal (fork) |

</details>

## 中文简介

**unixwin** 面向开发者与 AI agent 构建原生 Unix 命令行基础设施，以 **Windows（x64 与 ARM64）** 为核心旗舰平台，同时在 **Linux**、**macOS** 与 **Android（Termux）** 上提供原生 shell 构建——无需 WSL，无需 MSYS，也没有 POSIX 仿真层。

- **核心家族成员**：
  - **[niubash](https://github.com/unixwin/niubash)**（用户入口）：原生 Rust 实现的真实 Bash，覆盖 REPL、补全、提示符、历史记录与面向 agent 的 `--ec` 执行模式；支持 Windows（x64/ARM64）、Linux（含签名 `apt` 仓库）、macOS 与 Android（`aarch64`/`armv7` Termux `.zip`）。
  - **[WinuxCmd](https://github.com/unixwin/WinuxCmd)**（原生命令集）：将 176 个常见 Unix 命令集成在单个原生可执行文件中（C++ & Rust，支持 Windows x64 与 ARM64），直接使用真实 Windows 路径，既可独立使用，也作为 niubash 的 Windows 核心工具层（内含 `wpm` 包管理器）。
  - **[rubash](https://github.com/unixwin/rubash)**（语言引擎）：从零用 Rust 实现的可嵌入 GNU Bash 5.3 兼容引擎，直接对照 GNU Bash 上游测试集验证兼容性，支持 Windows、Linux 与 macOS（并在 CI 中验证 Android 交叉编译）。
  - **[ruline](https://github.com/unixwin/ruline)**（行编辑器）：用 Rust 实现的 GNU readline 8.x 兼容交互式编辑器（提供干净实现的 `readline-abi` C 层），为 niubash 提供编辑、键位与历史能力，支持 Windows、Linux、macOS 与 Android。
  - **[niu-git](https://github.com/unixwin/niu-git)**（无 MSYS 的 Git）：基于 MSVC + CMake 构建的原生 Windows Git 发行版（x64 & ARM64，schannel TLS），不捆绑 bash、perl 或 MSYS2；随 niubash 捆绑并通过 `wpm` 分发，脚本类子命令通过 `PATH` 上的 `sh` 执行。
  - **[oh-my-niu](https://github.com/unixwin/oh-my-niu)**（插件与主题）：niubash 的官方插件框架与默认插件包（Bash / niubash 脚本实现，目录即插件、主题即插件）。
  - **[unixwin.dev](https://unixwin.dev)**（官方网站）：集中提供文档、下载与实时更新日志；另有多项配套仓库（`wpm-source`、`wpm-artifacts`、`wpm-gui`、`apt`、`winuxcmd-i18n` 等）支撑分发与生态。
- **无 MSYS 边界说明**：在 Windows 上，**niubash** 核心栈（含 `rubash`、`ruline`）、**WinuxCmd** coreutils 与 **niu-git** 本身均不依赖 MSYS/Cygwin 运行时或 POSIX 仿真 DLL；非 WinuxCmd 工具（编译器、语言工具链、第三方 CLI 及可选 `wpm` 包）按系统 `PATH` 解析，部分 `wpm` 包使用原生转发程序。在 Linux、macOS 与 Android 上，`niubash` 直接调用各自系统的原生工具。
- **参与贡献**：欢迎阅读[贡献指南](https://github.com/unixwin/.github/blob/main/CONTRIBUTING.md)，或在对应仓库提交带有 GNU Bash 对比的兼容性报告与建议。

<div align="center">
  <sub>unixwin — real Unix tooling, native across platforms · <a href="https://unixwin.dev">unixwin.dev</a></sub>
</div>
