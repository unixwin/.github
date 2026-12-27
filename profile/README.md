<div align="center">

<img src="https://github.com/unixwin.png?size=200" width="96" alt="unixwin logo" />

# unixwin

### A Bash-compatible shell and native command-line tools for Windows

**Niubash is also available for Linux, macOS and Android.**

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

Use **Niubash** to run shell commands and edit them interactively. On Windows, **WinuxCmd** provides Unix commands and **niu-git** provides Git. You can also use either Windows tool on its own.

## The family

```mermaid
flowchart TD
    U["You — or your AI agent"] --> NB["<b>niubash</b><br/>the shell"]
    NB --> RB["<b>rubash</b><br/>shell engine · Rust"]
    NB --> RL["<b>ruline</b><br/>line editor · Rust"]
    NB --> WC["<b>WinuxCmd</b><br/>native Unix commands"]
    NB --> NG["<b>niu-git</b><br/>Windows Git"]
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
      <strong>The shell.</strong> Niubash uses Rubash to run commands and Ruline for interactive editing, completion and history. Use <code>-c</code> for a command string or <code>--ec</code> for a Base64-encoded command.<br/>
      <sub>Rust · Windows, Linux, macOS and Android</sub>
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
      <strong>Windows commands.</strong> WinuxCmd 1.2.10 bundles 176 commands, including <code>grep</code>, <code>find</code> and <code>sed</code>, in one executable. Run <code>winuxcmd --list-all</code> to see the names available in your build, including aliases.<br/>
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
      <strong>The shell engine.</strong> Rubash parses and runs shell code. It targets GNU Bash 5.3 compatibility and can be embedded in a Rust application.<br/>
      <sub>Rust · library and command-line shell</sub>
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
      <strong>The line editor.</strong> Ruline handles key bindings and history in Niubash. Its <code>readline-abi</code> C interface targets GNU Readline 8.x compatibility.<br/>
      <sub>Rust · interactive line editing</sub>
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
      <strong>Native Git.</strong> Use Git from a Windows terminal. Install the <code>niugit</code> package with WPM or use a standalone ZIP. Shell-scripted Git features need <code>sh</code> on <code>PATH</code>.<br/>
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
      <strong>Plugins and themes.</strong> Oh My Niu provides plugins, themes, completions and prompt customization for Niubash.<br/>
      <sub>Bash and Niubash scripts</sub>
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
      <strong>The website.</strong> Explore the projects, read documentation and find downloads at <a href="https://unixwin.dev">unixwin.dev</a>.<br/>
      <sub>Organization site</sub>
    </td>
    <td>
      <a href="https://unixwin.dev">Visit site</a> ·
      <a href="https://github.com/unixwin/unixwin.dev">Repository</a>
    </td>
  </tr>
</table>

## Choosing a build

- **Windows.** Niubash, WinuxCmd and niu-git publish x64 and ARM64 builds. WinuxCmd runs without WSL or MSYS2. External tools have their own dependencies. Some packages installed with WPM use a launcher on `PATH`.
- **Linux and Android.** Niubash provides Linux archives for x86_64 and aarch64, and Android ZIPs for aarch64 and armv7. See the Niubash README for Termux instructions.
- **macOS.** Check the assets for the specific Niubash release before downloading. Available architectures vary by release.

## Start here

| If you want… | Start with |
| --- | --- |
| A Unix-style shell on Windows, Linux, macOS, or Android | [niubash](https://github.com/unixwin/niubash) — the user-facing shell ([Releases](https://github.com/unixwin/niubash/releases)) |
| Unix commands on Windows | [WinuxCmd](https://github.com/unixwin/WinuxCmd) · [Releases](https://github.com/unixwin/WinuxCmd/releases) |
| An embeddable shell engine | [Rubash](https://github.com/unixwin/rubash) · [Releases](https://github.com/unixwin/rubash/releases) |
| Line editing and the Readline C interface | [Ruline](https://github.com/unixwin/ruline) |
| Native Git on Windows | [niu-git](https://github.com/unixwin/niu-git) · [Releases](https://github.com/unixwin/niu-git/releases) |
| Themes, plugins, prompt customization | [oh-my-niu](https://github.com/unixwin/oh-my-niu) — the configuration ecosystem ([Releases](https://github.com/unixwin/oh-my-niu/releases)) |
| Project guides and downloads | [unixwin.dev](https://unixwin.dev) |

## Try the shell

With `niu` on your `PATH`, run a command without loading your interactive configuration.

```sh
niu --norc -c "echo ready"
```

The command prints `ready`.

## Get involved

- Read the [contributing guide](https://github.com/unixwin/.github/blob/main/CONTRIBUTING.md) and the project README before opening a pull request.
- Report bugs in the affected repository. Include your OS, the program version, steps to reproduce and the expected and actual output.
- For shell compatibility reports, include the GNU Bash version and its output for the same example when available.

<details>
<summary><strong>Supporting repositories</strong> — the WPM ecosystem and more</summary>

<br/>

| Repository | Role |
| --- | --- |
| [wpm-source](https://github.com/unixwin/wpm-source) | Curated WPM index for standalone Windows command-line binaries |
| [wpm-artifacts](https://github.com/unixwin/wpm-artifacts) | Release assets for selected WPM packages |
| [wpm-gui](https://github.com/unixwin/wpm-gui) | Earlier GUI release. Use the `wpm` command for day-to-day package management. |
| [apt](https://github.com/unixwin/apt) | APT repository and install instructions for Niubash on Debian and Ubuntu |
| [winuxcmd-i18n](https://github.com/unixwin/winuxcmd-i18n) | Optional WinuxCmd language catalogs |
| [winuxsh-profiles](https://github.com/unixwin/winuxsh-profiles) | Example configuration profiles and WPM package presets |
| [codex](https://github.com/unixwin/codex) | Fork of the Codex terminal coding agent |

</details>

## 中文简介

**unixwin** 提供兼容 Bash 语法的命令行 Shell 和原生 Windows 工具。安装 Niubash 并将 `niu` 加入 `PATH` 后，运行 `niu --norc -c "echo ready"` 应输出 `ready`。

### 项目与下载

- **[Niubash](https://github.com/unixwin/niubash)** 支持交互编辑、补全和历史记录。用 `-c` 执行命令字符串，用 `--ec` 执行 Base64 编码的命令。
- **[WinuxCmd](https://github.com/unixwin/WinuxCmd)** 1.2.10 在一个 Windows 可执行文件中提供 `grep`、`find`、`sed` 等 176 个命令，无需 WSL 或 MSYS2。运行 `winuxcmd --list-all` 可查看本版本的命令和别名。
- **[Rubash](https://github.com/unixwin/rubash)** 是用 Rust 编写的可嵌入式 Shell 引擎，以兼容 GNU Bash 5.3 为目标。
- **[Ruline](https://github.com/unixwin/ruline)** 为 Niubash 提供行编辑、按键绑定和历史记录。其 `readline-abi` C 接口以兼容 GNU Readline 8.x 为目标。
- **[niu-git](https://github.com/unixwin/niu-git)** 提供 Windows 原生 Git，可下载独立 ZIP 或通过 WPM 安装 `niugit` 包。依赖 Shell 脚本的 Git 功能需要能在 `PATH` 中找到 `sh`。
- **[Oh My Niu](https://github.com/unixwin/oh-my-niu)** 提供插件、主题、补全和提示符配置。
- **[unixwin.dev](https://unixwin.dev)** 提供项目介绍、文档和下载入口。

Windows 上的 Niubash、WinuxCmd 和 niu-git 均提供 x64 和 ARM64 构建。外部工具有各自的依赖，部分 WPM 包通过 `PATH` 中的启动程序运行。日常包管理推荐使用 `wpm`。

Niubash 另有 Linux x86_64 和 aarch64 归档包，以及 Android aarch64 和 armv7 ZIP 包。Termux 安装步骤见项目说明。macOS 支持的架构因版本而异，下载前请核对[对应版本的发布附件](https://github.com/unixwin/niubash/releases)。

提交代码前请阅读[贡献指南](https://github.com/unixwin/.github/blob/main/CONTRIBUTING.md)和项目说明。报告问题时，请附上操作系统、程序版本、复现步骤、预期和实际输出。若涉及 Shell 兼容性，建议附上 GNU Bash 的版本和同一示例的输出。

<div align="center">
  <sub>unixwin · <a href="https://unixwin.dev">unixwin.dev</a></sub>
</div>
