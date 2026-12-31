<div align="center">

# 🦀 Awesome Rust Rewrites of Everyday Apps

**A curated, extended list of 564+ everyday apps, CLI utilities, desktop software, and developer tools rewritten in Rust.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

*Drop-in replacements, faster workflows, smaller binaries, and memory-safe foundations.*

[Why Rust Rewrites?](#-why-rust-rewrites) •
[Quick Start](#-quick-start-modern-unix-stack) •
[Categories](#-categories) •
[Contributing](CONTRIBUTING.md)

</div>

---

## 💡 Why Rust Rewrites?

Every few years, foundational software gets rebuilt with modern ergonomics and safer systems primitives. Rust has sparked an ecosystem-wide wave of rewrites of everyday tools—from `ls`, `grep`, and `sudo` to code editors, terminals, password vaults, and media players—delivering:

- **Speed by default:** Parallel directory traversal, SIMD string matching, zero-cost abstractions, and instant startup times.
- **Memory safety:** Eliminating entire classes of buffer overflows and use-after-free bugs in critical utilities like `sudo` and `ntpd`.
- **Modern UX out of the box:** Smart `.gitignore` awareness, colorful syntax-highlighted output, intuitive flags, and cross-platform single binaries.

> **Note on scope:** Pure Rust rewrites are the primary focus. Where a notable desktop app uses a Rust core with a cross-platform UI layer (e.g., Tauri or Flutter), it is explicitly marked.

---

## 📑 Categories

- [1. Core OS & System Utilities](#-1-core-os--system-utilities)
- [2. Everyday Unix CLI Replacements](#-2-everyday-unix-cli-replacements)
- [3. Terminals, Shells & Multiplexers](#-3-terminals-shells--multiplexers)
- [4. File Managers & Disk Utilities](#-4-file-managers--disk-utilities)
- [5. System & Network Monitoring](#-5-system--network-monitoring)
- [6. Text Editors, IDEs & Publishing](#-6-text-editors-ides--publishing)
- [7. Git & Version Control](#-7-git--version-control)
- [8. Language Toolchains & Task Runners](#-8-language-toolchains--task-runners)
- [9. Desktop, Media, Communication & Self-Hosted](#-9-desktop-media-communication--self-hosted)
- [🚀 Extended Directory (500+ Verified High-Star Projects)](#-extended-directory-500-verified-high-star-rust-apps--tools)
- [⚡ Quick Start: Modern Unix Stack](#-quick-start-modern-unix-stack)

---

## 🧱 1. Core OS & System Utilities

Foundational system tools and daemons rebuilt for memory safety without sacrificing compatibility.

| Project | Replaces | Description |
| :--- | :--- | :--- |
| [**uutils coreutils**](https://github.com/uutils/coreutils) | GNU Coreutils (`ls`, `cp`, `mv`, `cat`, `sort`, ...) | Cross-platform Rust reimplementation of the GNU coreutils with strict CLI and exit-code compatibility. |
| [**sudo-rs**](https://github.com/memorysafety/sudo-rs) | `sudo` / `su` | Memory-safe implementation of `sudo` and `su` developed by the Internet Security Research Group (ISRG). |
| [**ntpd-rs**](https://github.com/pendulum-project/ntpd-rs) | `ntpd` / `chrony` | Full-featured, memory-safe Network Time Protocol daemon and client. |
| [**COSMIC Epoch**](https://github.com/pop-os/cosmic-epoch) | GNOME / KDE Plasma | Next-generation desktop environment built in Rust by System76 using `iced` and `smithay`. |
| [**Niri**](https://github.com/YaLTeR/niri) | Sway / i3 / Hyprland | Scrollable-tiling Wayland compositor written in Rust. |

---

## 🔧 2. Everyday Unix CLI Replacements

Fast, human-friendly drop-in alternatives to classic terminal commands.

| Project | Replaces | Description |
| :--- | :--- | :--- |
| [**ripgrep (`rg`)**](https://github.com/BurntSushi/ripgrep) | `grep` | Line-oriented search tool that recursively searches directories while respecting `.gitignore` and skipping binaries. |
| [**fd**](https://github.com/sharkdp/fd) | `find` | Simple, fast, and user-friendly alternative to `find` with intuitive syntax and colorized output. |
| [**bat**](https://github.com/sharkdp/bat) | `cat` | A `cat` clone with syntax highlighting, Git modification markers, and automatic paging. |
| [**eza**](https://github.com/eza-community/eza) | `ls` / `tree` | Modern, actively maintained `ls` replacement with colors, Nerd Font icons, Git status, and tree view. |
| [**zoxide**](https://github.com/ajeetdsouza/zoxide) | `cd` | Smarter `cd` command that learns your most frequent and recent directories ("frecency"). |
| [**sd**](https://github.com/chmln/sd) | `sed` | Intuitive find-and-replace CLI using standard regex syntax without complex escaping. |
| [**sad**](https://github.com/sxyazi/sad) | `sed` (interactive) | Space-age batch file editor with an interactive diff preview TUI. |
| [**choose**](https://github.com/theryangeary/choose) | `cut` / `awk` | Human-friendly and fast alternative to `cut` using Python-style slice indexing. |
| [**frawk**](https://github.com/jtang25/frawk) | `awk` | Efficient, JIT-compiled `awk`-like language with native CSV/TSV support. |
| [**ouch**](https://github.com/ouch-org/ouch) | `tar` / `unzip` / `gzip` | Painless compression and decompression CLI supporting `.tar`, `.zip`, `.gz`, `.bz2`, `.xz`, `.zst`, and more. |
| [**hexyl**](https://github.com/sharkdp/hexyl) | `hexdump` / `xxd` | Command-line hex viewer with clean colorized output distinguishing byte categories. |
| [**tealdeer (`tldr`)**](https://github.com/tealdeer-rs/tealdeer) | `man` / `tldr` | Very fast `tldr` client with local caching for concise, example-driven command cheat sheets. |

---

## 💻 3. Terminals, Shells & Multiplexers

GPU-accelerated terminals, structured-data shells, and workspace multiplexers.

| Project | Replaces | Description |
| :--- | :--- | :--- |
| [**Alacritty**](https://github.com/alacritty/alacritty) | GNOME Terminal / iTerm2 | Cross-platform, OpenGL-accelerated terminal emulator focused on simplicity and performance. |
| [**WezTerm**](https://github.com/wez/wezterm) | iTerm2 / Kitty / Tmux | GPU-accelerated cross-platform terminal emulator and multiplexer configurable in Lua. |
| [**Rio**](https://github.com/raphamorim/rio) | Terminal.app / Alacritty | Hardware-accelerated GPU terminal emulator built to run both natively and in the browser. |
| [**Nushell**](https://github.com/nushell/nushell) | `bash` / `zsh` | Modern shell that treats data as structured tables (JSON, CSV, YAML, SQLite) rather than raw text streams. |
| [**Starship**](https://github.com/starship/starship) | Oh My Zsh / Powerlevel10k | Minimal, fast, and infinitely customizable prompt for any shell. |
| [**Atuin**](https://github.com/atuinsh/atuin) | `Ctrl+R` / `.zsh_history` | Replaces shell history with an encrypted SQLite database featuring fuzzy search and cross-machine sync. |
| [**Zellij**](https://github.com/zellij-org/zellij) | `tmux` / `screen` | Terminal workspace and multiplexer with discoverable UI panes, floating windows, and WebAssembly plugins. |

---

## 📁 4. File Managers & Disk Utilities

Browse directories, preview files, and reclaim disk space in milliseconds.

| Project | Replaces | Description |
| :--- | :--- | :--- |
| [**Yazi**](https://github.com/sxyazi/yazi) | `ranger` / `lf` | Blazing-fast terminal file manager built on async I/O with image previews and Vim keybindings. |
| [**broot**](https://github.com/Canop/broot) | `tree` / `ncdu` | Interactive directory tree navigator with fuzzy search, file previews, and disk-usage sorting. |
| [**dust**](https://github.com/bootandy/dust) | `du` | More intuitive version of `du` showing an instant visual tree of your heaviest directories. |
| [**dua-cli**](https://github.com/Byron/dua-cli) | `du` / `ncdu` | Parallelized disk usage analyzer with an interactive TUI for deleting unwanted files. |
| [**diskus**](https://github.com/sharkdp/diskus) | `du -sh` | Minimal, multi-threaded alternative to `du -sh` for computing total directory size at maximum speed. |
| [**Spacedrive**](https://github.com/spacedriveapp/spacedrive) | Finder / Explorer | Open-source cross-platform file explorer powered by a virtual distributed filesystem written in Rust. |

---

## 📊 5. System & Network Monitoring

Real-time observability for processes, bandwidth, HTTP requests, and DNS.

| Project | Replaces | Description |
| :--- | :--- | :--- |
| [**bottom (`btm`)**](https://github.com/ClementTsang/bottom) | `top` / `htop` | Customizable cross-platform graphical process and system monitor with CPU, RAM, disk, and temp widgets. |
| [**zenith**](https://github.com/bvaisvil/zenith) | `top` / `htop` | Terminal system monitor with zoomable historical charts for CPU, network, and disk I/O. |
| [**procs**](https://github.com/dalance/procs) | `ps` | Modern `ps` replacement with colorized output, tree view, search filtering, and I/O metrics. |
| [**bandwhich**](https://github.com/imsnif/bandwhich) | `iftop` / `nethogs` | Terminal bandwidth utilization monitor broken down by process, connection, and remote IP. |
| [**gping**](https://github.com/orf/gping) | `ping` | Ping with a live terminal graph supporting multiple hosts simultaneously. |
| [**trippy (`trip`)**](https://github.com/fujiapple852/trippy) | `traceroute` / `mtr` | Network diagnostic tool combining `traceroute` and `ping` in a rich interactive TUI. |
| [**dog**](https://github.com/ogham/dog) | `dig` | Command-line DNS client with colorful output and support for DNS-over-TLS (DoT) and DNS-over-HTTPS (DoH). |
| [**xh**](https://github.com/ducaale/xh) | `curl` / `httpie` | Friendly and fast tool for sending HTTP requests with HTTPie-compatible syntax and colorized JSON. |

---

## ✍️ 6. Text Editors, IDEs & Publishing

GPU-rendered code editors, modal workflows, and modern publishing pipelines.

| Project | Replaces | Description |
| :--- | :--- | :--- |
| [**Zed**](https://github.com/zed-industries/zed) | VS Code / Sublime Text | High-performance, multiplayer code editor written in Rust with a custom GPU UI framework (GPUI). |
| [**Helix**](https://github.com/helix-editor/helix) | Vim / Neovim | Post-modern modal text editor with built-in Tree-sitter, multi-cursor selection, and LSP support out of the box. |
| [**Lapce**](https://github.com/lapce/lapce) | VS Code | Native GUI code editor powered by WGPU with remote development support. |
| [**Neovide**](https://github.com/neovide/neovide) | Neovim-Qt / Goneovim | Simple, no-nonsense cross-platform GUI for Neovim with smooth cursor and scroll animations. |
| [**Typst**](https://github.com/typst/typst) | LaTeX | Modern markup-based typesetting system that compiles in milliseconds with clean error messages. |
| [**mdBook**](https://github.com/rust-lang/mdBook) | GitBook | CLI utility to create modern online books and documentation from Markdown files. |
| [**Zola**](https://github.com/getzola/zola) | Hugo / Jekyll | Fast static site generator in a single binary with built-in Sass compilation and syntax highlighting. |

---

## 🔀 7. Git & Version Control

Faster repository plumbing, readable diffs, and keyboard-first Git TUIs.

| Project | Replaces | Description |
| :--- | :--- | :--- |
| [**gitoxide (`gix`)**](https://github.com/Byron/gitoxide) | `git` / `libgit2` | Pure Rust implementation of Git aiming for idiomatic, fast, and memory-safe repository operations. |
| [**delta**](https://github.com/dandavison/delta) | `git diff` | Syntax-highlighting pager for `git`, `diff`, and `grep` output with side-by-side view and line numbers. |
| [**GitUI**](https://github.com/extrawurst/gitui) | `tig` / Lazygit | Blazing-fast terminal UI for Git with async operations and keyboard-driven staging and committing. |
| [**git-cliff**](https://github.com/orhun/git-cliff) | `standard-version` | Highly customizable changelog generator following Conventional Commits. |

---

## ⚡ 8. Language Toolchains & Task Runners

Replacing slow interpreted build tools, linters, and package managers with native binaries.

| Project | Replaces | Description |
| :--- | :--- | :--- |
| [**uv**](https://github.com/astral-sh/uv) | `pip` / `poetry` / `pyenv` / `venv` | Extremely fast Python package and project manager written in Rust by Astral. |
| [**Ruff**](https://github.com/astral-sh/ruff) | `flake8` / `black` / `isort` | Extremely fast Python linter and code formatter—often 10–100x faster than Python-based tools. |
| [**Biome**](https://github.com/biomejs/biome) | ESLint + Prettier | Unified, high-performance formatter and linter for JavaScript, TypeScript, JSON, and CSS. |
| [**Oxc**](https://github.com/oxc-project/oxc) | Babel / ESLint | Oxidation Compiler—suite of JS/TS tools including `oxlint`, parser, formatter, and resolver. |
| [**Rspack**](https://github.com/web-infra-dev/rspack) | Webpack | Fast Rust-based web bundler with a webpack-compatible API. |
| [**Rolldown**](https://github.com/rolldown/rolldown) | Rollup / esbuild | Fast Rust-based JavaScript/TypeScript bundler with a Rollup-compatible API. |
| [**fnm**](https://github.com/Schniz/fnm) | `nvm` | Fast and simple Node.js version manager built in Rust with instant shell startup. |
| [**just**](https://github.com/casey/just) | `make` | Handy command runner for saving and running project-specific recipes in a `justfile`. |
| [**watchexec**](https://github.com/watchexec/watchexec) | `nodemon` / `entr` | Executes commands automatically in response to file system modifications. |
| [**tokei**](https://github.com/XAMPPRocky/tokei) | `cloc` | Rapidly counts files, lines of code, comments, and blanks across dozens of languages. |
| [**hyperfine**](https://github.com/sharkdp/hyperfine) | `time` | Command-line benchmarking tool with statistical analysis, warmup runs, and Markdown/JSON export. |
| [**fast-artifact**](https://github.com/zipline-ci/fast-artifact) | `actions/upload-artifact` / `actions/download-artifact` | Drop-in replacements for GitHub's artifact actions with parallel transfers, for Linux and macOS runners. |

---

## 🖥️ 9. Desktop, Media, Communication & Self-Hosted

Everyday user-facing apps, remote desktop, search engines, and terminal clients.

| Project | Replaces | Description |
| :--- | :--- | :--- |
| [**RustDesk**](https://github.com/rustdesk/rustdesk) | TeamViewer / AnyDesk | Open-source remote desktop application with self-hosting support (Rust core). |
| [**Vaultwarden**](https://github.com/dani-garcia/vaultwarden) | Bitwarden Server | Unofficial, lightweight Bitwarden-compatible password manager server written in Rust. |
| [**AppFlowy**](https://github.com/AppFlowy-IO/AppFlowy) | Notion | Open-source, local-first workspace alternative to Notion (Flutter UI + Rust core). |
| [**Halloy**](https://github.com/squidowl/halloy) | HexChat / WeeChat | Simple, fast, open-source IRC client written in Rust using the `iced` GUI toolkit. |
| [**Himalaya**](https://github.com/soywod/himalaya) | `mutt` / Thunderbird (CLI) | CLI email client supporting IMAP, SMTP, Maildir, and Notmuch. |
| [**spotify_player**](https://github.com/aome510/spotify-player) | Spotify Desktop | Fast, full-featured Spotify player in the terminal with Connect and lyrics support. |
| [**ncspot**](https://github.com/hrxi/ncspot) | Spotify Desktop | Lightweight ncurses Spotify client written in Rust using `librespot`. |
| [**Meilisearch**](https://github.com/meilisearch/meilisearch) | Algolia / Elasticsearch | Lightning-fast, typo-tolerant search engine API written in Rust. |
| [**Servo**](https://github.com/servo/servo) | Blink / Gecko | Parallel web browser rendering engine written in Rust, designed for embedding. |

---


---

## 🚀 Extended Directory (500+ Verified High-Star Rust Apps & Tools)

> All **495** additional projects below are verified non-archived GitHub repositories with **500+ to 100k+ stars**, grouped by domain and sorted by star count.

### 1. Core OS, Window Managers & System Daemons (17)

<details>
<summary>Expand 17 verified projects (★ 517 – 29.6k)</summary>

| Project | Stars | Description |
| :--- | :---: | :--- |
| [**niri**](https://github.com/niri-wm/niri) (`niri-wm/niri`) | ★ 29.6k | A scrollable-tiling Wayland compositor. |
| [**Seelen-UI**](https://github.com/eythaann/Seelen-UI) (`eythaann/Seelen-UI`) | ★ 19.0k | The Fully Customizable Desktop Environment for Windows 10/11. |
| [**komorebi**](https://github.com/LGUG2Z/komorebi) (`LGUG2Z/komorebi`) | ★ 15.5k | A tiling window manager for Windows 🍉 |
| [**glazewm**](https://github.com/glzr-io/glazewm) (`glzr-io/glazewm`) | ★ 13.1k | GlazeWM is a tiling window manager for macOS and Windows inspired by i3wm. |
| [**spotifyd**](https://github.com/Spotifyd/spotifyd) (`Spotifyd/spotifyd`) | ★ 10.9k | A spotify daemon |
| [**Weylus**](https://github.com/H-M-H/Weylus) (`H-M-H/Weylus`) | ★ 9.9k | Use your tablet as graphic tablet/touch screen on your computer. |
| [**pueue**](https://github.com/Nukesor/pueue) (`Nukesor/pueue`) | ★ 6.5k | :stars: Manage your shell commands. |
| [**winit**](https://github.com/rust-windowing/winit) (`rust-windowing/winit`) | ★ 6.3k | Window handling library in pure Rust |
| [**sheprd**](https://github.com/sheprd-labs/sheprd) (`sheprd-labs/sheprd`) | ★ 2.4k | Native client for Herdr on macOS, Linux, and Windows, built with Rust and GPUI. View terminal sessions, workspaces, Git... |
| [**tuigreet**](https://github.com/tuigreet/tuigreet) (`tuigreet/tuigreet`) | ★ 1.9k | Stylish graphical console greeter for greetd, built with Ratatui |
| [**systemd-manager-tui**](https://github.com/matheus-git/systemd-manager-tui) (`matheus-git/systemd-manager-tui`) | ★ 1.6k | A TUI application for managing systemd services. |
| [**ironbar**](https://github.com/JakeStanger/ironbar) (`JakeStanger/ironbar`) | ★ 1.5k | Customisable Wayland GTK4 bar written in Rust. |
| [**PecoFence**](https://github.com/DayuanJiang/PecoFence) (`DayuanJiang/PecoFence`) | ★ 1.4k | A free, open-source Stardock Fences alternative for Windows 11 and 10. Glass fences, live folders, tabs, Peek. Rust, a few MB... |
| [**wayle**](https://github.com/wayle-rs/wayle) (`wayle-rs/wayle`) | ★ 1.1k | Wayland Elements - A compositor agnostic shell with extensive customization |
| [**nanocl**](https://github.com/next-hat/nanocl) (`next-hat/nanocl`) | ★ 1.0k | Work in progress distributed system that simplifies the orchestration of containers and virtual machines. |
| [**music-player**](https://github.com/tsirysndr/music-player) (`tsirysndr/music-player`) | ★ 534 | An extensible music server written in Rust , single binary, zero dependency 🚀🎵✨ |
| [**xcolor**](https://github.com/Soft/xcolor) (`Soft/xcolor`) | ★ 517 | Lightweight color picker for X11 |

</details>

### 10. Desktop, Media, Security & Everyday Apps (70)

<details>
<summary>Expand 70 verified projects (★ 549 – 71.7k)</summary>

| Project | Stars | Description |
| :--- | :---: | :--- |
| [**ladybird**](https://github.com/LadybirdBrowser/ladybird) (`LadybirdBrowser/ladybird`) | ★ 71.7k | Truly independent web browser |
| [**craft-anything**](https://github.com/storytold/craft-anything) (`storytold/craft-anything`) | ★ 52.5k | Craft Anything: understand how any software works, and craft your own. |
| [**Handy**](https://github.com/cjpais/Handy) (`cjpais/Handy`) | ★ 42.5k | A free, open source, and extensible speech-to-text application that works completely offline. |
| [**buzz**](https://github.com/block/buzz) (`block/buzz`) | ★ 38.1k | A hive mind communication platform |
| [**Antigravity-Manager**](https://github.com/lbjlaq/Antigravity-Manager) (`lbjlaq/Antigravity-Manager`) | ★ 35.5k | Professional Antigravity Account Manager & Switcher. One-click seamless account switching for Antigravity Tools. Built with... |
| [**x-algorithm**](https://github.com/xai-org/x-algorithm) (`xai-org/x-algorithm`) | ★ 34.8k | Algorithm powering the For You feed on X |
| [**anki**](https://github.com/ankitects/anki) (`ankitects/anki`) | ★ 33.5k | Anki is a smart spaced repetition flashcard program |
| [**cli**](https://github.com/googleworkspace/cli) (`googleworkspace/cli`) | ★ 32.8k | Community CLI for Google Workspace APIs. |
| [**Rust**](https://github.com/TheAlgorithms/Rust) (`TheAlgorithms/Rust`) | ★ 26.3k | All Algorithms implemented in Rust |
| [**exa**](https://github.com/ogham/exa) (`ogham/exa`) | ★ 24.4k | A modern replacement for ‘ls’. |
| [**ruffle**](https://github.com/ruffle-rs/ruffle) (`ruffle-rs/ruffle`) | ★ 19.1k | A Flash Player emulator written in Rust |
| [**ZLUDA**](https://github.com/vosen/ZLUDA) (`vosen/ZLUDA`) | ★ 15.3k | CUDA on non-NVIDIA GPUs |
| [**RustTraining**](https://github.com/microsoft/RustTraining) (`microsoft/RustTraining`) | ★ 15.1k | Beginner, advanced, expert level Rust training material |
| [**rust-by-practice**](https://github.com/origin-brain/rust-by-practice) (`origin-brain/rust-by-practice`) | ★ 14.8k | Practice your rust skill hardly |
| [**microduck**](https://github.com/pollen-robotics/microduck) (`pollen-robotics/microduck`) | ★ 14.5k | A Tiny biped duck robot 🦆 |
| [**HGhub**](https://github.com/Minireel/HGhub) (`Minireel/HGhub`) | ★ 14.1k | Plug-in media player |
| [**clash-nyanpasu**](https://github.com/libnyanpasu/clash-nyanpasu) (`libnyanpasu/clash-nyanpasu`) | ★ 13.4k | Clash Nyanpasu～(∠・ω< )⌒☆​ |
| [**windows-rs**](https://github.com/microsoft/windows-rs) (`microsoft/windows-rs`) | ★ 13.0k | Rust for Windows |
| [**horizon**](https://github.com/horizon-rust/horizon) (`horizon-rust/horizon`) | ★ 12.2k | Minecraft 26.3 rewritten in Rust. |
| [**aws-emulator**](https://github.com/aws/aws-emulator) (`aws/aws-emulator`) | ★ 10.9k | AWS Emulator is a local emulator of the AWS APIs. |
| [**claurst**](https://github.com/Kuberwastaken/claurst) (`Kuberwastaken/claurst`) | ★ 10.4k | Agentic Coding for Builders who Ship |
| [**pkgx**](https://github.com/pkgxdev/pkgx) (`pkgxdev/pkgx`) | ★ 9.9k | Run Anything |
| [**effectcraft**](https://github.com/storytold/effectcraft) (`storytold/effectcraft`) | ★ 9.8k | EffectCraft: An open-source motion graphics and compositing tool written from scratch in pure Rust |
| [**100-exercises-to-learn-rust**](https://github.com/mainmatter/100-exercises-to-learn-rust) (`mainmatter/100-exercises-to-learn-rust`) | ★ 9.7k | A self-paced course to learn Rust, one exercise at a time. |
| [**druid**](https://github.com/linebender/druid) (`linebender/druid`) | ★ 9.7k | A data-first Rust-native UI design toolkit. |
| [**actix**](https://github.com/actix/actix) (`actix/actix`) | ★ 9.3k | Actor framework for Rust. |
| [**paru**](https://github.com/Morganamilo/paru) (`Morganamilo/paru`) | ★ 9.2k | Feature packed AUR helper |
| [**zerobrew**](https://github.com/zerobrewhq/zerobrew) (`zerobrewhq/zerobrew`) | ★ 8.3k | An up to 10x faster Homebrew client |
| [**feroxbuster**](https://github.com/epi052/feroxbuster) (`epi052/feroxbuster`) | ★ 8.2k | A fast, simple, recursive content discovery tool written in Rust. |
| [**kanata**](https://github.com/jtroo/kanata) (`jtroo/kanata`) | ★ 8.2k | Improve keyboard comfort and usability with advanced customization |
| [**citybound**](https://github.com/citybound/citybound) (`citybound/citybound`) | ★ 8.2k | A work-in-progress, open-source, multi-player city simulation game. |
| [**ALVR**](https://github.com/alvr-org/ALVR) (`alvr-org/ALVR`) | ★ 8.2k | Stream VR games from your PC to your headset via Wi-Fi |
| [**idiomatic-rust**](https://github.com/mre/idiomatic-rust) (`mre/idiomatic-rust`) | ★ 7.9k | 🦀 A peer-reviewed collection of articles/talks/repos which teach concise, idiomatic Rust. |
| [**devenv**](https://github.com/cachix/devenv) (`cachix/devenv`) | ★ 7.9k | Fast, Declarative, Reproducible, and Composable Developer Environments using Nix |
| [**airgorah**](https://github.com/martin-olivier/airgorah) (`martin-olivier/airgorah`) | ★ 7.7k | A WiFi security auditing software |
| [**ffsend**](https://github.com/timvisee/ffsend) (`timvisee/ffsend`) | ★ 7.4k | :mailbox_with_mail: Easily and securely share files from the command line. A fully featured Firefox Send client. |
| [**librespot**](https://github.com/librespot-org/librespot) (`librespot-org/librespot`) | ★ 7.4k | Open Source Spotify client library |
| [**boringtun**](https://github.com/cloudflare/boringtun) (`cloudflare/boringtun`) | ★ 7.3k | Userspace WireGuard® Implementation in Rust |
| [**sapling**](https://github.com/meta/sapling) (`meta/sapling`) | ★ 7.3k | A Scalable, User-Friendly Source Control System. |
| [**rustup**](https://github.com/rust-lang/rustup) (`rust-lang/rustup`) | ★ 7.2k | The Rust toolchain installer |
| [**cxx**](https://github.com/dtolnay/cxx) (`dtolnay/cxx`) | ★ 7.0k | Safe interop between Rust and C++ |
| [**koharu**](https://github.com/koharu-rs/koharu) (`koharu-rs/koharu`) | ★ 7.0k | ML-powered manga translator, written in Rust. |
| [**miri**](https://github.com/rust-lang/miri) (`rust-lang/miri`) | ★ 6.8k | An interpreter for Rust's mid-level intermediate representation |
| [**nannou**](https://github.com/nannou-org/nannou) (`nannou-org/nannou`) | ★ 6.8k | A Creative Coding Framework for Rust. |
| [**rayhunter**](https://github.com/EFForg/rayhunter) (`EFForg/rayhunter`) | ★ 6.1k | Rust tool to detect cell site simulators on an orbic mobile hotspot |
| [**flamegraph**](https://github.com/flamegraph-rs/flamegraph) (`flamegraph-rs/flamegraph`) | ★ 6.1k | Easy flamegraphs for Rust projects and everything else, without Perl or pipes <3 |
| [**craft-launcher**](https://github.com/storytold/craft-launcher) (`storytold/craft-launcher`) | ★ 6.1k | The Craft App Launcher |
| [**rscode**](https://github.com/rokartur/rscode) (`rokartur/rscode`) | ★ 6.0k | Visual Studio Code, rebuilt in Rust |
| [**cargo-edit**](https://github.com/killercup/cargo-edit) (`killercup/cargo-edit`) | ★ 3.5k | A utility for managing cargo dependencies from the command line. |
| [**bluetui**](https://github.com/pythops/bluetui) (`pythops/bluetui`) | ★ 3.1k | 🛜 TUI for managing bluetooth on Linux |
| [**tdl-next**](https://github.com/beautifulrem/tdl-next) (`beautifulrem/tdl-next`) | ★ 3.0k | A fast, resumable Telegram downloader, uploader and exporter, written in Rust. Command-line tool and full-screen TUI. |
| [**impala**](https://github.com/pythops/impala) (`pythops/impala`) | ★ 2.9k | 🛜 TUI for managing wifi on Linux |
| [**command-line-rust**](https://github.com/kyclark/command-line-rust) (`kyclark/command-line-rust`) | ★ 2.0k | Code for Command-Line Rust (O'Reilly, 2024, ISBN 9781098109417) |
| [**lazyjj**](https://github.com/Cretezy/lazyjj) (`Cretezy/lazyjj`) | ★ 1.2k | TUI for Jujutsu/jj |
| [**age-plugin-yubikey**](https://github.com/str4d/age-plugin-yubikey) (`str4d/age-plugin-yubikey`) | ★ 1.1k | YubiKey plugin for age |
| [**tgt**](https://github.com/FedericoBruzzone/tgt) (`FedericoBruzzone/tgt`) | ★ 1.1k | TUI for Telegram written in Rust 🦀 |
| [**confy**](https://github.com/rust-cli/confy) (`rust-cli/confy`) | ★ 1.0k | 🛋 Zero-boilerplate configuration management in Rust |
| [**lune**](https://github.com/lune-org/lune) (`lune-org/lune`) | ★ 1.0k | A standalone Luau runtime |
| [**envio**](https://github.com/humblepenguinn/envio) (`humblepenguinn/envio`) | ★ 991 | A secure command-line tool for managing environment variables |
| [**eva**](https://github.com/oppiliappan/eva) (`oppiliappan/eva`) | ★ 918 | a calculator REPL, similar to bc(1) |
| [**fcp**](https://github.com/Svetlitski/fcp) (`Svetlitski/fcp`) | ★ 865 | A significantly faster alternative to the classic Unix cp(1) command, copying large files and directories in a fraction of the... |
| [**bttf**](https://github.com/BurntSushi/bttf) (`BurntSushi/bttf`) | ★ 783 | A command line tool for datetime arithmetic, parsing, formatting and more. |
| [**adsb_deku**](https://github.com/rsadsb/adsb_deku) (`rsadsb/adsb_deku`) | ★ 734 | ✈️ Rust ADS-B decoder + tui radar application |
| [**doctave**](https://github.com/Doctave/doctave) (`Doctave/doctave`) | ★ 668 | A batteries-included developer documentation site generator |
| [**intermodal**](https://github.com/casey/intermodal) (`casey/intermodal`) | ★ 664 | command-line utility for BitTorrent torrent file creation, verification, and more |
| [**Transity**](https://github.com/ad-si/Transity) (`ad-si/Transity`) | ★ 663 | Keep track of your 💵, 🕘, 🐖, 🐄, 🍻 on your command line with the plain text accounting tool of the future! 🚀 |
| [**cli**](https://github.com/railwayapp/cli) (`railwayapp/cli`) | ★ 637 | Railway CLI |
| [**rustywind**](https://github.com/avencera/rustywind) (`avencera/rustywind`) | ★ 635 | CLI for organizing Tailwind CSS classes |
| [**wsta**](https://github.com/eliihen/wsta) (`eliihen/wsta`) | ★ 632 | A CLI development tool for WebSocket APIs |
| [**iris**](https://github.com/brijr/iris) (`brijr/iris`) | ★ 549 | Screenshots of live websites. Minimal interface, powerful engine. |

</details>

### 2. Everyday Unix CLI & Text/Data Tools (121)

<details>
<summary>Expand 121 verified projects (★ 507 – 84.4k)</summary>

| Project | Stars | Description |
| :--- | :---: | :--- |
| [**photocraft**](https://github.com/storytold/photocraft) (`storytold/photocraft`) | ★ 84.4k | PhotoCraft: An open-source photo editor written from scratch in pure Rust |
| [**czkawka**](https://github.com/qarmin/czkawka) (`qarmin/czkawka`) | ★ 36.1k | Multi functional app to find duplicates, empty folders, similar images etc. |
| [**Graphite**](https://github.com/GraphiteEditor/Graphite) (`GraphiteEditor/Graphite`) | ★ 28.2k | Community-built comprehensive 2D content creation appplication for graphic design, digital art, and interactive real-time... |
| [**tree-sitter**](https://github.com/tree-sitter/tree-sitter) (`tree-sitter/tree-sitter`) | ★ 27.8k | An incremental parsing system for programming tools |
| [**Concat**](https://github.com/jub0t/Concat) (`jub0t/Concat`) | ★ 27.3k | The open-source CapCut alternative (with MCP). |
| [**xerj**](https://github.com/xerj-org/xerj) (`xerj-org/xerj`) | ★ 27.2k | AI search engine and MCP server for bots and agents. One Rust binary indexes code, docs, logs, JSONL/CSV and PDFs for BM25... |
| [**difftastic**](https://github.com/Wilfred/difftastic) (`Wilfred/difftastic`) | ★ 26.5k | a structural diff that understands syntax 🟥🟩 |
| [**cockpit-tools**](https://github.com/jlcodes99/cockpit-tools) (`jlcodes99/cockpit-tools`) | ★ 21.5k | 🚀 通用 AI IDE 账号管理工具：支持 Antigravity / Codex / GitHub Copilot / Windsurf / Kiro / Cursor / Gemini-cli /... |
| [**spotify-tui**](https://github.com/Rigellute/spotify-tui) (`Rigellute/spotify-tui`) | ★ 19.5k | Spotify for the terminal written in Rust 🚀 |
| [**navi**](https://github.com/denisidoro/navi) (`denisidoro/navi`) | ★ 17.9k | An interactive cheatsheet tool for the command-line |
| [**ast-grep**](https://github.com/ast-grep/ast-grep) (`ast-grep/ast-grep`) | ★ 17.1k | ⚡A CLI tool for code structural search, lint and rewriting. Written in Rust |
| [**ai-memory**](https://github.com/akitaonrails/ai-memory) (`akitaonrails/ai-memory`) | ★ 17.0k | Solution for long term memory for agent coding CLIs and to facilitate handoff between different agent vendors |
| [**lsd**](https://github.com/lsd-rs/lsd) (`lsd-rs/lsd`) | ★ 16.5k | The next gen ls command |
| [**liteparse**](https://github.com/run-llama/liteparse) (`run-llama/liteparse`) | ★ 13.7k | A fast, helpful, and open-source document parser |
| [**ironclaw**](https://github.com/nearai/ironclaw) (`nearai/ironclaw`) | ★ 12.7k | IronClaw is an Agent OS focused on privacy, security and extensibility |
| [**genact**](https://github.com/svenstaro/genact) (`svenstaro/genact`) | ★ 12.3k | 🌀 A nonsense activity generator |
| [**bore**](https://github.com/ekzhang/bore) (`ekzhang/bore`) | ★ 11.7k | 🕳 bore is a simple CLI tool for making tunnels to localhost |
| [**hashsigs-rs**](https://github.com/QuipNetwork/hashsigs-rs) (`QuipNetwork/hashsigs-rs`) | ★ 11.2k | Hash-based post quantum signatures in Rust |
| [**hex**](https://github.com/anomalyco/hex) (`anomalyco/hex`) | ★ 10.6k | Local voice dictation for mac, windows and linux |
| [**windhawk**](https://github.com/ramensoftware/windhawk) (`ramensoftware/windhawk`) | ★ 10.5k | The customization marketplace for Windows and programs. Customize the taskbar, Start menu, File Explorer and more. |
| [**warp**](https://github.com/seanmonstar/warp) (`seanmonstar/warp`) | ★ 10.4k | A super-easy, composable, web server framework for warp speeds. |
| [**ripgrep-all**](https://github.com/phiresky/ripgrep-all) (`phiresky/ripgrep-all`) | ★ 10.0k | rga: ripgrep, but also search in PDFs, E-Books, Office documents, zip, tar.gz, etc. |
| [**loco**](https://github.com/loco-rs/loco) (`loco-rs/loco`) | ★ 9.8k | 🚂 🦀 The one-person framework for Rust for side-projects and startups |
| [**fresh**](https://github.com/sinelaw/fresh) (`sinelaw/fresh`) | ★ 9.7k | Terminal based IDE & text editor: easy, powerful and fast |
| [**xberg**](https://github.com/xberg-io/xberg) (`xberg-io/xberg`) | ★ 9.7k | The fast, precise document-intelligence engine for every language: text, tables and metadata from 100+ formats, with OCR... |
| [**nectarlink**](https://github.com/thtbee/nectarlink) (`thtbee/nectarlink`) | ★ 9.7k | Your Android phone and your PC, working as one. Windows, Mac and Linux. Local-first, end-to-end encrypted, no account. |
| [**websocat**](https://github.com/vi/websocat) (`vi/websocat`) | ★ 8.8k | Command-line client for WebSockets, like netcat (or curl) for ws:// with advanced socat-like functions |
| [**capsule-identity**](https://github.com/unicity-aos/capsule-identity) (`unicity-aos/capsule-identity`) | ★ 8.4k | System prompt builder. Assembles agent identity from workspace config and spark.toml. Part of Unicity AOS. |
| [**capsule-fs**](https://github.com/unicity-aos/capsule-fs) (`unicity-aos/capsule-fs`) | ★ 8.4k | Filesystem tools for agents. Read, write, replace, grep, list, create, delete, move via VFS airlock. Part of Unicity AOS. |
| [**miniserve**](https://github.com/svenstaro/miniserve) (`svenstaro/miniserve`) | ★ 8.2k | 🌟 For when you really just want to serve some files over HTTP right now! |
| [**sccache**](https://github.com/mozilla/sccache) (`mozilla/sccache`) | ★ 8.1k | Sccache is a ccache-like tool. It is used as a compiler wrapper and avoids compilation when possible. Sccache has the... |
| [**rustls**](https://github.com/rustls/rustls) (`rustls/rustls`) | ★ 8.0k | A modern TLS library in Rust |
| [**himalaya**](https://github.com/pimalaya/himalaya) (`pimalaya/himalaya`) | ★ 7.8k | CLI to manage emails |
| [**vtracer**](https://github.com/visioncortex/vtracer) (`visioncortex/vtracer`) | ★ 7.8k | Raster to Vector Graphics Converter |
| [**htmlq**](https://github.com/mgdm/htmlq) (`mgdm/htmlq`) | ★ 7.6k | Like jq, but for HTML. |
| [**MangoDisk**](https://github.com/harry0703/MangoDisk) (`harry0703/MangoDisk`) | ★ 7.1k | Safety-first disk cleaner and space analyzer for macOS, Windows and Linux, with duplicate cleanup, app uninstall, startup... |
| [**skim**](https://github.com/skim-rs/skim) (`skim-rs/skim`) | ★ 7.0k | Fuzzy Finder in rust! |
| [**macro**](https://github.com/macro-inc/macro) (`macro-inc/macro`) | ★ 7.0k | Macro is a unified workspace for teams: email, chat, docs, tasks, agents, calls, and CRM — @-linked together with shared AI... |
| [**greptimedb**](https://github.com/GreptimeTeam/greptimedb) (`GreptimeTeam/greptimedb`) | ★ 6.9k | The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage. |
| [**automerge**](https://github.com/automerge/automerge) (`automerge/automerge`) | ★ 6.8k | A JSON-like data structure (a CRDT) that can be modified concurrently by different users, and merged again automatically. |
| [**pastel**](https://github.com/sharkdp/pastel) (`sharkdp/pastel`) | ★ 6.7k | A command-line tool to generate, analyze, convert and manipulate colors |
| [**Bear**](https://github.com/rizsotto/Bear) (`rizsotto/Bear`) | ★ 6.6k | Generate compile_commands.json for any C or C++ build |
| [**television**](https://github.com/alexpasmantier/television) (`alexpasmantier/television`) | ★ 6.5k | A very fast, portable and hackable fuzzy finder. |
| [**loro**](https://github.com/loro-dev/loro) (`loro-dev/loro`) | ★ 6.4k | Make your JSON data collaborative and version-controlled with CRDTs |
| [**rapier**](https://github.com/dimforge/rapier) (`dimforge/rapier`) | ★ 6.3k | 2D and 3D physics engines focused on performance. |
| [**exact**](https://github.com/expo/exact) (`expo/exact`) | ★ 6.2k | Agent Native, Rust based, high performance way to build apps on web, iOS, macOS, Android, Linux and other platforms. |
| [**jnv**](https://github.com/ynqa/jnv) (`ynqa/jnv`) | ★ 6.1k | Interactive JSON filter using jq |
| [**RecompLauncher**](https://github.com/elripalda/RecompLauncher) (`elripalda/RecompLauncher`) | ★ 6.0k | PC recomps, all in one place. Find, install, update and play PC recomps from one launcher. |
| [**jless**](https://github.com/PaulJuliusMartinez/jless) (`PaulJuliusMartinez/jless`) | ★ 5.5k | jless is a command-line JSON viewer designed for reading, exploring, and searching through JSON data. |
| [**gitlogue**](https://github.com/unhappychoice/gitlogue) (`unhappychoice/gitlogue`) | ★ 5.3k | A cinematic Git commit replay tool for the terminal, turning your Git history into a living, animated story. |
| [**coral**](https://github.com/withcoral/coral) (`withcoral/coral`) | ★ 5.0k | Execution rails for agents. Equip your AI to work with sensitive enterprise systems. Give agents precise permissions and... |
| [**xan**](https://github.com/medialab/xan) (`medialab/xan`) | ★ 4.6k | The CSV magician |
| [**cloudflare-ddns**](https://github.com/timothymiller/cloudflare-ddns) (`timothymiller/cloudflare-ddns`) | ★ 4.6k | 🦀 Rust based dynamic DNS (DDNS) updater for Cloudflare |
| [**binsider**](https://github.com/orhun/binsider) (`orhun/binsider`) | ★ 4.5k | Analyze ELF binaries like a boss 😼🕵️‍♂️ |
| [**fselect**](https://github.com/jhspetersson/fselect) (`jhspetersson/fselect`) | ★ 4.5k | Find files with SQL-like queries |
| [**ox**](https://github.com/curlpipe/ox) (`curlpipe/ox`) | ★ 3.8k | The simple but flexible text editor |
| [**joshuto**](https://github.com/kamiyaa/joshuto) (`kamiyaa/joshuto`) | ★ 3.7k | ranger-like terminal file manager written in Rust |
| [**hatchzip**](https://github.com/xevrion/hatchzip) (`xevrion/hatchzip`) | ★ 3.7k | HatchZip is a free, open-source archive extractor for Windows, macOS and Linux that extracts ZIP, 7z, RAR, tar and split... |
| [**rmpc**](https://github.com/mierak/rmpc) (`mierak/rmpc`) | ★ 3.6k | A modern, configurable, terminal based MPD Client with album art support via various terminal image protocols |
| [**Winc**](https://github.com/DEEIX-AI/Winc) (`DEEIX-AI/Winc`) | ★ 3.4k | winc is a desktop editor built with Rust and CPUI, our own UI toolkit. It starts in about a tenth of a second, stays light... |
| [**MovieBox-Tui**](https://github.com/mesamirh/MovieBox-Tui) (`mesamirh/MovieBox-Tui`) | ★ 3.0k | Terminal interface to find, download, and stream movies, TV shows, and live TV using local media players. |
| [**dijo**](https://github.com/oppiliappan/dijo) (`oppiliappan/dijo`) | ★ 2.9k | scriptable, curses-based, digital habit tracker |
| [**erdtree**](https://github.com/solidiquis/erdtree) (`solidiquis/erdtree`) | ★ 2.6k | A modern, cross-platform, multi-threaded, and general purpose filesystem and disk-usage utility that is aware of .gitignore... |
| [**oxideterm**](https://github.com/AnalyseDeCircuit/oxideterm) (`AnalyseDeCircuit/oxideterm`) | ★ 2.2k | SSH, Mosh, SFTP, Docker, Serial, Telnet, BLE, RDP/VNC/SPICE, SSH tunnels, built-in IDE & AI/MCP in one native window — Rust +... |
| [**bichon**](https://github.com/rustmailer/bichon) (`rustmailer/bichon`) | ★ 2.1k | Bichon – A lightweight, high-performance Rust email archiver with WebUI |
| [**kensaku**](https://github.com/yjid/kensaku) (`yjid/kensaku`) | ★ 2.1k | Search inside documents, code, and even screenshots - instantly and locally. A free, open-source file launcher with OCR... |
| [**sad**](https://github.com/ms-jpq/sad) (`ms-jpq/sad`) | ★ 2.1k | CLI search and replace - Space Age seD |
| [**fastmod**](https://github.com/facebookincubator/fastmod) (`facebookincubator/fastmod`) | ★ 1.9k | Fast, interactive search-and-replace in the terminal with regex support. A partial successor to codemod for large-scale... |
| [**semtools**](https://github.com/run-llama/semtools) (`run-llama/semtools`) | ★ 1.9k | Semantic search and document parsing tools for the command line |
| [**termpair**](https://github.com/cs01/termpair) (`cs01/termpair`) | ★ 1.8k | View and control terminals from your browser with end-to-end encryption 🔒 |
| [**tickrs**](https://github.com/tarkah/tickrs) (`tarkah/tickrs`) | ★ 1.7k | Realtime ticker data in your terminal 📈 |
| [**AdGuardian-Term**](https://github.com/lissy93/AdGuardian-Term) (`lissy93/AdGuardian-Term`) | ★ 1.7k | 🛡️ Terminal-based, real-time traffic monitoring and statistics for your AdGuard Home instance |
| [**jql**](https://github.com/yamafaktory/jql) (`yamafaktory/jql`) | ★ 1.7k | A JSON Query Language CLI tool |
| [**ttyper**](https://github.com/max-niederman/ttyper) (`max-niederman/ttyper`) | ★ 1.6k | Terminal-based typing test. |
| [**kftray**](https://github.com/hcavarsan/kftray) (`hcavarsan/kftray`) | ★ 1.6k | kubectl port-forward manager and reverse tunnel (ngrok-like) for exposing local services publicly, with TLS termination, HTTP... |
| [**sprite-dicing**](https://github.com/elringus/sprite-dicing) (`elringus/sprite-dicing`) | ★ 1.5k | Cross-engine tool for lossless compression of sprites with identical regions |
| [**cargo-llvm-cov**](https://github.com/taiki-e/cargo-llvm-cov) (`taiki-e/cargo-llvm-cov`) | ★ 1.5k | Cargo subcommand to easily use LLVM source-based code coverage (-C instrument-coverage). |
| [**ttl**](https://github.com/lance0/ttl) (`lance0/ttl`) | ★ 1.5k | Fast, modern traceroute with real-time TUI, per-hop stats, ASN/geo lookup, ECMP detection, and MPLS label parsing. A better mtr. |
| [**mcat**](https://github.com/Skardyy/mcat) (`Skardyy/mcat`) | ★ 1.5k | Terminal image, video, PDF, and Markdown viewer |
| [**kanzo**](https://github.com/emanuele-em/kanzo) (`emanuele-em/kanzo`) | ★ 1.5k | Self-hosted, sharable kanban for humans and agents. One 4.7 MB binary, 5 MB of RAM, 10 to 60 tokens per agent reply, starts in... |
| [**ibackupextractor**](https://github.com/unixzii/ibackupextractor) (`unixzii/ibackupextractor`) | ★ 1.3k | A simple tool for extracting files from iOS backup archive. |
| [**intelli-shell**](https://github.com/lasantosr/intelli-shell) (`lasantosr/intelli-shell`) | ★ 1.3k | Like IntelliSense, but for shells |
| [**codespan**](https://github.com/brendanzab/codespan) (`brendanzab/codespan`) | ★ 1.3k | Beautiful diagnostic reporting for text-based programming languages. |
| [**nat**](https://github.com/willdoescode/nat) (`willdoescode/nat`) | ★ 1.3k | `ls` alternative with useful info and a splash of color 🎨 |
| [**cargo-msrv**](https://github.com/foresterre/cargo-msrv) (`foresterre/cargo-msrv`) | ★ 1.3k | 🦀 Find the minimum supported Rust version (MSRV) for your project |
| [**tombi**](https://github.com/tombi-toml/tombi) (`tombi-toml/tombi`) | ★ 1.2k | TOML Formatter / Linter / Language Server |
| [**slumber**](https://github.com/LucasPickering/slumber) (`LucasPickering/slumber`) | ★ 1.2k | Terminal-based HTTP/REST client |
| [**youtube-tui**](https://github.com/Siriusmart/youtube-tui) (`Siriusmart/youtube-tui`) | ★ 1.2k | An aesthetically pleasing YouTube TUI written in Rust |
| [**void**](https://github.com/void-rs/void) (`void-rs/void`) | ★ 1.1k | terminal-based personal organizer |
| [**hwatch**](https://github.com/blacknon/hwatch) (`blacknon/hwatch`) | ★ 1.1k | hwatch: alternative watch command with history, diff view, JSONL logging, and change hooks. since 2018. |
| [**mq**](https://github.com/harehare/mq) (`harehare/mq`) | ★ 1.1k | A jq-like Markdown query language for command-line processing |
| [**linear-cli**](https://github.com/schpet/linear-cli) (`schpet/linear-cli`) | ★ 1.1k | linear without leaving the command line: list, start, and create PRs for linear issues. agent friendly. |
| [**eilmeldung**](https://github.com/christo-auer/eilmeldung) (`christo-auer/eilmeldung`) | ★ 1.1k | hand-made terminal RSS reader supporting many RSS providers, written in rust with love |
| [**ekphos**](https://github.com/nostacks/ekphos) (`nostacks/ekphos`) | ★ 1.1k | A lightweight, fast, terminal-based markdown research tool inspired by Obsidian |
| [**lazyrsync**](https://github.com/westpoint-io/lazyrsync) (`westpoint-io/lazyrsync`) | ★ 1.0k | 🦀 A friendly terminal UI for rsync, written in Rust. Reusable profiles, an honest dry-run diff, and live progress, even over SSH. |
| [**pls**](https://github.com/pls-rs/pls) (`pls-rs/pls`) | ★ 974 | pls is a prettier and powerful ls(1) for the pros. |
| [**manga-tui**](https://github.com/josueBarretogit/manga-tui) (`josueBarretogit/manga-tui`) | ★ 959 | Terminal-based manga reader and downloader with image rendering support |
| [**elio**](https://github.com/elio-fm/elio) (`elio-fm/elio`) | ★ 937 | Snappy, batteries-included terminal file manager. |
| [**srgn**](https://github.com/alexpovel/srgn) (`alexpovel/srgn`) | ★ 916 | A grep-like tool which understands source code syntax and allows for manipulation in addition to search |
| [**biodiff**](https://github.com/8051Enthusiast/biodiff) (`8051Enthusiast/biodiff`) | ★ 906 | Hex diff viewer using alignment algorithms from biology |
| [**SubnetDesk**](https://github.com/zibo-chen/SubnetDesk) (`zibo-chen/SubnetDesk`) | ★ 871 | LAN-only remote desktop based on RustDesk |
| [**serpl**](https://github.com/yassinebridi/serpl) (`yassinebridi/serpl`) | ★ 866 | A simple terminal UI for search and replace, ala VS Code. |
| [**firm**](https://github.com/42futures/firm) (`42futures/firm`) | ★ 830 | A text-based work management system for technologists. |
| [**sig**](https://github.com/ynqa/sig) (`ynqa/sig`) | ★ 775 | Interactive grep (for streaming) |
| [**tetro-tui**](https://github.com/Strophox/tetro-tui) (`Strophox/tetro-tui`) | ★ 773 | Terminal-based but modern tetromino-stacking game that is customizable and cross-platform |
| [**halp**](https://github.com/orhun/halp) (`orhun/halp`) | ★ 770 | A CLI tool to get help with CLI tools 🐙 |
| [**ad**](https://github.com/sminez/ad) (`sminez/ad`) | ★ 762 | an adaptable text editor |
| [**mqttui**](https://github.com/EdJoPaTo/mqttui) (`EdJoPaTo/mqttui`) | ★ 750 | Subscribe to a MQTT topic or publish something quickly from the terminal |
| [**treemd**](https://github.com/Epistates/treemd) (`Epistates/treemd`) | ★ 749 | A terminal markdown viewer. Browse a document by its outline in the TUI, or query its sections from the CLI with a jq-like... |
| [**herdr-file-viewer**](https://github.com/smarzban/herdr-file-viewer) (`smarzban/herdr-file-viewer`) | ★ 742 | A git-aware, read-only file viewer for herdr. Mouse friendly, keyboard-driven TUI: tree + content pane with diffs, rendered... |
| [**hayagriva**](https://github.com/typst/hayagriva) (`typst/hayagriva`) | ★ 736 | Rusty bibliography management. |
| [**handlr**](https://github.com/chmln/handlr) (`chmln/handlr`) | ★ 709 | A better xdg-utils |
| [**dim**](https://github.com/arcships/dim) (`arcships/dim`) | ★ 682 | An agent paradigm built on an event-driven timeline and a fully plugin-based runtime — it grows and iterates within the... |
| [**shrink-anything**](https://github.com/EL4CTEO/shrink-anything) (`EL4CTEO/shrink-anything`) | ★ 628 | Less code, same tests passing: delete the dead code, files, dependencies and assets in any codebase, and keep each cut only if... |
| [**slimdeer**](https://github.com/heydeer/slimdeer) (`heydeer/slimdeer`) | ★ 612 | Smaller images, same picture. Compress PNGs to PNG or WebP with automatic quality. PNG output is 8–12% smaller than TinyPNG at... |
| [**teip**](https://github.com/greymd/teip) (`greymd/teip`) | ★ 598 | Masking tape to help commands "do one thing well" |
| [**jolt**](https://github.com/jordond/jolt) (`jordond/jolt`) | ★ 579 | ⚡️A terminal-based battery and energy monitor for macOS and Linux. |
| [**ratchet**](https://github.com/itsthecsguy/ratchet) (`itsthecsguy/ratchet`) | ★ 565 | Typecheck your skills. Turn CLAUDE.md, AGENTS.md, and SKILL.md guardrails into deterministic rules across coding-agent harnesses. |
| [**fuc**](https://github.com/SUPERCILEX/fuc) (`SUPERCILEX/fuc`) | ★ 539 | Modern, performance focused unix commands |
| [**otree**](https://github.com/fioncat/otree) (`fioncat/otree`) | ★ 526 | A command line tool to view objects (JSON/YAML/TOML/XML) in TUI tree widget. |
| [**claw-codes**](https://github.com/0xKarl-dev/claw-codes) (`0xKarl-dev/claw-codes`) | ★ 507 | Fastest repo on my GitHub to hit 50⭐ in under 2 hours. Building tools that get real things done. Now rewriting in Rust. |

</details>

### 3. Terminals, Shells & Multiplexers (102)

<details>
<summary>Expand 102 verified projects (★ 577 – 66.3k)</summary>

| Project | Stars | Description |
| :--- | :---: | :--- |
| [**warp**](https://github.com/warpdotdev/warp) (`warpdotdev/warp`) | ★ 66.3k | Warp is an agentic development environment, born out of the terminal. |
| [**fish-shell**](https://github.com/fish-shell/fish-shell) (`fish-shell/fish-shell`) | ★ 34.7k | The user-friendly command line shell. |
| [**carbonyl**](https://github.com/fathyb/carbonyl) (`fathyb/carbonyl`) | ★ 19.6k | Chromium running inside your terminal |
| [**asciinema**](https://github.com/asciinema/asciinema) (`asciinema/asciinema`) | ★ 18.0k | Terminal session recorder, streamer and player 📹 |
| [**rust-anything**](https://github.com/erkamyaman/rust-anything) (`erkamyaman/rust-anything`) | ★ 16.6k | Rewrite your app in Rust, piece by piece, checked against the original at every step. Works with TypeScript, JavaScript... |
| [**edit**](https://github.com/microsoft/edit) (`microsoft/edit`) | ★ 14.9k | We all edit. |
| [**presenterm**](https://github.com/mfontanini/presenterm) (`mfontanini/presenterm`) | ★ 9.0k | A markdown terminal slideshow tool |
| [**capsule-memory**](https://github.com/unicity-aos/capsule-memory) (`unicity-aos/capsule-memory`) | ★ 8.4k | Cross-session memory. Reads local memory state and injects it into the system prompt through hooks. Part of Unicity AOS. |
| [**mcfly**](https://github.com/cantino/mcfly) (`cantino/mcfly`) | ★ 7.8k | Fly through your shell history. Great Scott! |
| [**sshx**](https://github.com/ekzhang/sshx) (`ekzhang/sshx`) | ★ 7.7k | Fast, collaborative live terminal sharing over the web |
| [**openpencil**](https://github.com/ZSeven-W/openpencil) (`ZSeven-W/openpencil`) | ★ 7.6k | The world's first open-source AI-native vector design tool and the first to feature concurrent Agent Teams. Design-as-Code... |
| [**Kaku**](https://github.com/tw93/Kaku) (`tw93/Kaku`) | ★ 6.3k | A fast, AI-friendly Mac terminal. |
| [**rustnet**](https://github.com/domcyrus/rustnet) (`domcyrus/rustnet`) | ★ 5.7k | See which apps are talking to the internet, where your traffic goes, and when connections break, all from your terminal. |
| [**viddy**](https://github.com/sachaos/viddy) (`sachaos/viddy`) | ★ 5.5k | 👀 A modern watch command. Time machine and pager etc. |
| [**rainfrog**](https://github.com/achristmascarl/rainfrog) (`achristmascarl/rainfrog`) | ★ 5.4k | 🐸 a database tool for the terminal |
| [**terminal-browser**](https://github.com/zenbu-labs/terminal-browser) (`zenbu-labs/terminal-browser`) | ★ 5.4k | A real browser inside your terminal |
| [**netwatch**](https://github.com/matthart1983/netwatch) (`matthart1983/netwatch`) | ★ 4.6k | Network diagnostics in your terminal. Inspect traffic, connections and network behaviour. Built with Rust. |
| [**amp**](https://github.com/jmacdonald/amp) (`jmacdonald/amp`) | ★ 4.1k | A complete text editor for your terminal. |
| [**doxx**](https://github.com/bgreenwell/doxx) (`bgreenwell/doxx`) | ★ 3.8k | Expose the contents of .docx files without leaving your terminal. Fast, safe, and smart — no Office required! |
| [**ATAC**](https://github.com/Julien-cpsn/ATAC) (`Julien-cpsn/ATAC`) | ★ 3.8k | A simple API client (postman like) in your terminal |
| [**bacon**](https://github.com/Canop/bacon) (`Canop/bacon`) | ★ 3.5k | background code checker |
| [**ratty**](https://github.com/orhun/ratty) (`orhun/ratty`) | ★ 3.4k | A GPU-rendered terminal emulator with inline 3D graphics 🐀🧀 |
| [**viu**](https://github.com/atanunq/viu) (`atanunq/viu`) | ★ 3.3k | Terminal image viewer with native support for iTerm and Kitty |
| [**diskonaut**](https://github.com/imsnif/diskonaut) (`imsnif/diskonaut`) | ★ 3.2k | Terminal disk space navigator 🔭 |
| [**weathr**](https://github.com/Veirt/weathr) (`Veirt/weathr`) | ★ 3.1k | a terminal weather app with ascii animation |
| [**nyaterm**](https://github.com/nyakang/nyaterm) (`nyakang/nyaterm`) | ★ 2.9k | A modern remote terminal workspace |
| [**tach**](https://github.com/tach-org/tach) (`tach-org/tach`) | ★ 2.9k | A Python tool to visualize + enforce dependencies, using modular architecture 🌎 Open source 🐍 Installable via pip 🔧 Able to be... |
| [**dekit**](https://github.com/pvolok/dekit) (`pvolok/dekit`) | ★ 2.8k | Process manager for dev and prod |
| [**leaf**](https://github.com/RivoLink/leaf) (`RivoLink/leaf`) | ★ 2.6k | Terminal Markdown previewer — GUI-like experience. |
| [**vivid**](https://github.com/sharkdp/vivid) (`sharkdp/vivid`) | ★ 2.3k | A themeable LS_COLORS generator with a rich filetype datebase |
| [**serie**](https://github.com/lusingander/serie) (`lusingander/serie`) | ★ 2.2k | A rich git commit graph in your terminal, like magic 📚 |
| [**termion**](https://github.com/redox-os/termion) (`redox-os/termion`) | ★ 2.2k | Mirror of https://gitlab.redox-os.org/redox-os/termion |
| [**taskwarrior-tui**](https://github.com/kdheepak/taskwarrior-tui) (`kdheepak/taskwarrior-tui`) | ★ 2.2k | `taskwarrior-tui`: A terminal user interface for taskwarrior |
| [**oxker**](https://github.com/mrjackwills/oxker) (`mrjackwills/oxker`) | ★ 2.1k | A simple tui to view & control docker containers |
| [**kibi**](https://github.com/ilai-deutel/kibi) (`ilai-deutel/kibi`) | ★ 2.0k | A text editor in ≤1024 lines of code, written in Rust |
| [**sweetpad**](https://github.com/sweetpad-dev/sweetpad) (`sweetpad-dev/sweetpad`) | ★ 1.9k | xcodebuild for humans and agents: build, run, debug, and test iOS, macOS, tvOS, watchOS, and visionOS apps from your terminal. |
| [**neomacs**](https://github.com/eval-exec/neomacs) (`eval-exec/neomacs`) | ★ 1.9k | NEO Emacs (WIP): GPU powered Emacs written in Rust with a modern display engine. Aiming for modern design & multi-threaded... |
| [**tuxedo**](https://github.com/webstonehq/tuxedo) (`webstonehq/tuxedo`) | ★ 1.9k | A fast, keyboard-driven terminal UI for todo.txt. |
| [**spotatui**](https://github.com/LargeModGames/spotatui) (`LargeModGames/spotatui`) | ★ 1.9k | Open-source music player for the desktop and the terminal. Spotify with one sign-in and no developer app, plus YouTube, local... |
| [**cfonts**](https://github.com/dominikwilkowski/cfonts) (`dominikwilkowski/cfonts`) | ★ 1.9k | Sexy fonts for the console |
| [**tere**](https://github.com/mgunyho/tere) (`mgunyho/tere`) | ★ 1.8k | Terminal file explorer |
| [**gpg-tui**](https://github.com/orhun/gpg-tui) (`orhun/gpg-tui`) | ★ 1.8k | Manage your GnuPG keys with ease! 🔐 |
| [**agg**](https://github.com/asciinema/agg) (`asciinema/agg`) | ★ 1.8k | asciinema gif generator |
| [**concord**](https://github.com/chojs23/concord) (`chojs23/concord`) | ★ 1.7k | A feature-rich TUI client for Discord |
| [**dnsglobe**](https://github.com/514-labs/dnsglobe) (`514-labs/dnsglobe`) | ★ 1.7k | Global DNS propagation checker TUI — watch a DNS record propagate across 34 public resolvers worldwide, on a world map in your... |
| [**httm**](https://github.com/kimono-koans/httm) (`kimono-koans/httm`) | ★ 1.7k | Interactive, file-level Time Machine-like tool for ZFS/btrfs/nilfs2 (and even Time Machine and Restic backups!) |
| [**sshs**](https://github.com/quantumsheep/sshs) (`quantumsheep/sshs`) | ★ 1.7k | Terminal user interface for SSH |
| [**ghgrab**](https://github.com/abhixdd/ghgrab) (`abhixdd/ghgrab`) | ★ 1.6k | A simple, pretty terminal tool that lets you browse and download files from GitHub, GitLab, Codeberg, Gitea, and Forgejo... |
| [**late-sh**](https://github.com/mpiorowski/late-sh) (`mpiorowski/late-sh`) | ★ 1.6k | A cozy terminal clubhouse for computer people. Lofi, games, chat, artboard, and tech news, all via SSH. |
| [**ratzilla**](https://github.com/ratatui/ratzilla) (`ratatui/ratzilla`) | ★ 1.5k | Build terminal-themed web applications with Rust and WebAssembly. Powered by Ratatui. |
| [**flyline**](https://github.com/HalFrgrd/flyline) (`HalFrgrd/flyline`) | ★ 1.4k | Flyline: a Bash plugin to replace readline for a modern line editing experience: syntax highlighting, agent integration, rich... |
| [**comfy-table**](https://github.com/Nukesor/comfy-table) (`Nukesor/comfy-table`) | ★ 1.4k | :large_orange_diamond: Build beautiful terminal tables with automatic content wrapping |
| [**so**](https://github.com/samtay/so) (`samtay/so`) | ★ 1.4k | A terminal interface for Stack Overflow |
| [**basalt**](https://github.com/erikjuhani/basalt) (`erikjuhani/basalt`) | ★ 1.4k | TUI Application to manage Obsidian notes directly from the terminal |
| [**cup**](https://github.com/sergi0g/cup) (`sergi0g/cup`) | ★ 1.4k | 🥤Docker container updates made easy |
| [**openapi-tui**](https://github.com/zaghaghi/openapi-tui) (`zaghaghi/openapi-tui`) | ★ 1.4k | Terminal UI to list, browse and run APIs defined with openapi spec. |
| [**omnyssh**](https://github.com/timhartmann7/omnyssh) (`timhartmann7/omnyssh`) | ★ 1.4k | Fast, open-source SSH client and server manager for macOS, Windows and Linux. Desktop GUI and terminal TUI with a live metrics... |
| [**install-nothing**](https://github.com/buyukakyuz/install-nothing) (`buyukakyuz/install-nothing`) | ★ 1.4k | A terminal application that simulates installing things but doesn't actually install anything |
| [**bookokrat**](https://github.com/bugzmanov/bookokrat) (`bugzmanov/bookokrat`) | ★ 1.3k | A terminal EPUB / PDF Book Reader (+djvu) |
| [**cmd-wrapped**](https://github.com/YiNNx/cmd-wrapped) (`YiNNx/cmd-wrapped`) | ★ 1.3k | 👩‍💻 A CLI Tool for Command Line Insights |
| [**chess-tui**](https://github.com/thomas-mauran/chess-tui) (`thomas-mauran/chess-tui`) | ★ 1.2k | Play chess in any terminal. Rust TUI, Stockfish, Lichess. |
| [**lurk**](https://github.com/JakWai01/lurk) (`JakWai01/lurk`) | ★ 1.2k | A pretty (simple) alternative to strace. |
| [**dune**](https://github.com/adam-mcdaniel/dune) (`adam-mcdaniel/dune`) | ★ 1.1k | A shell🐚 by the beach🏖️! |
| [**rattles**](https://github.com/vyfor/rattles) (`vyfor/rattles`) | ★ 1.0k | 🪇 Minimal terminal spinners/throbbers for Rust |
| [**nsh**](https://github.com/nuta/nsh) (`nuta/nsh`) | ★ 976 | A command-line shell like fish, but POSIX compatible. |
| [**syswatch**](https://github.com/matthart1983/syswatch) (`matthart1983/syswatch`) | ★ 959 | System diagnostics in your terminal. Investigate resource use and revisit recent activity on macOS and Linux. |
| [**shell-rs**](https://github.com/since2006/shell-rs) (`since2006/shell-rs`) | ★ 945 | High-performance native SSH client in Rust, GPU-rendered with GPUI: host manager, terminal, WinSCP-style SFTP and port... |
| [**stu**](https://github.com/lusingander/stu) (`lusingander/stu`) | ★ 931 | TUI explorer application for Amazon S3 (AWS S3) 🪣 |
| [**eureka**](https://github.com/simeg/eureka) (`simeg/eureka`) | ★ 889 | 💡 CLI tool to input and store your ideas without leaving the terminal |
| [**gdirect**](https://github.com/mizorewww/gdirect) (`mizorewww/gdirect`) | ★ 861 | Direct, resumable Google Drive terminal browser, desktop client, and rclone mount without a transfer proxy. |
| [**rust-sloth**](https://github.com/ecumene/rust-sloth) (`ecumene/rust-sloth`) | ★ 828 | A 3D software rasterizer... for the terminal! |
| [**keifu**](https://github.com/trasta298/keifu) (`trasta298/keifu`) | ★ 825 | Git genealogy, untangled. A TUI for navigating commit graphs with color and clarity. |
| [**CLI-Manager**](https://github.com/dark-hxx/CLI-Manager) (`dark-hxx/CLI-Manager`) | ★ 819 | A multi-project AI CLI workspace for local terminals, SSH hosts, and mobile-assisted workflows |
| [**vortix**](https://github.com/Harry-kp/vortix) (`Harry-kp/vortix`) | ★ 814 | VPN terminal UI (TUI) for WireGuard and OpenVPN with multi-tunnel control, real-time telemetry, and a kill switch. |
| [**managarr**](https://github.com/Dark-Alex-17/managarr) (`Dark-Alex-17/managarr`) | ★ 797 | A TUI and CLI for managing *arr servers. Built with 🤎 in Rust |
| [**tui-journal**](https://github.com/AmmarAbouZor/tui-journal) (`AmmarAbouZor/tui-journal`) | ★ 796 | Your journal app if you live in a terminal |
| [**openvector**](https://github.com/Microck/openvector) (`Microck/openvector`) | ★ 785 | raster-to-vector conversion in the browser, on the desktop, in the terminal, and in node.js |
| [**ytui-music**](https://github.com/sudipghimire533/ytui-music) (`sudipghimire533/ytui-music`) | ★ 779 | Youtube client in terminal for music ( lightweight youtube client ) |
| [**rebels-in-the-sky**](https://github.com/ricott1/rebels-in-the-sky) (`ricott1/rebels-in-the-sky`) | ★ 774 | P2P terminal game about spacepirates playing basketball across the galaxy |
| [**scope-tui**](https://github.com/alemidev/scope-tui) (`alemidev/scope-tui`) | ★ 771 | oscilloscope/vectorscope/spectroscope for your terminal |
| [**kiro-editor**](https://github.com/rhysd/kiro-editor) (`rhysd/kiro-editor`) | ★ 764 | A small terminal UTF-8 text editor written in Rust 📝🦀 |
| [**pay-respects**](https://github.com/iffse/pay-respects) (`iffse/pay-respects`) | ★ 759 | Command suggestions, command-not-found and thefuck replacement written in Rust |
| [**globe**](https://github.com/adam-wier/globe) (`adam-wier/globe`) | ★ 732 | Interactive ASCII globe generator |
| [**nyaa**](https://github.com/Beastwick18/nyaa) (`Beastwick18/nyaa`) | ★ 722 | A tui tool for browsing and downloading torrents |
| [**hackernews-TUI**](https://github.com/aome510/hackernews-TUI) (`aome510/hackernews-TUI`) | ★ 721 | A Terminal UI to browse Hacker News |
| [**usbtree**](https://github.com/gnomeria/usbtree) (`gnomeria/usbtree`) | ★ 720 | Live USB device tree in your terminal. Rust TUI, no root, no libusb. Full activity metrics on Linux; device tree on macOS/Windows. |
| [**tplay**](https://github.com/maxcurzi/tplay) (`maxcurzi/tplay`) | ★ 710 | A terminal ASCII media player. View images, gifs, videos, webcam, YouTube, etc.. directly in the terminal as ASCII art. |
| [**ytermusic**](https://github.com/ccgauche/ytermusic) (`ccgauche/ytermusic`) | ★ 704 | An in terminal youtube music client with focus on privacy, simplicity and performance |
| [**superseedr**](https://github.com/Jagalite/superseedr) (`Jagalite/superseedr`) | ★ 694 | A BitTorrent Client in your Terminal |
| [**terminal**](https://github.com/browser-use/terminal) (`browser-use/terminal`) | ★ 671 | Terminal UI to get stuff done in the browser |
| [**toipe**](https://github.com/Samyak2/toipe) (`Samyak2/toipe`) | ★ 665 | yet another typing test, but crab flavoured |
| [**code-minimap**](https://github.com/wfxr/code-minimap) (`wfxr/code-minimap`) | ★ 664 | 🛰 A high performance code minimap render. |
| [**hoard**](https://github.com/Hyde46/hoard) (`Hyde46/hoard`) | ★ 659 | cli command organizer written in rust |
| [**con-terminal**](https://github.com/nowledge-co/con-terminal) (`nowledge-co/con-terminal`) | ★ 656 | The Native Terminal Emulator with a builtin AI Harness |
| [**twitch-tui**](https://github.com/Xithrius/twitch-tui) (`Xithrius/twitch-tui`) | ★ 637 | Twitch chat in the terminal. |
| [**flawz**](https://github.com/orhun/flawz) (`orhun/flawz`) | ★ 624 | A Terminal UI for browsing security vulnerabilities (CVEs) |
| [**sauron-native**](https://github.com/ivanceras/sauron-native) (`ivanceras/sauron-native`) | ★ 622 | Truly cross platform, truly native. multiple backend GUI for rust |
| [**jot**](https://github.com/shashwatah/jot) (`shashwatah/jot`) | ★ 611 | ⚡Rapid note management for the terminal. |
| [**thokr**](https://github.com/jrnxf/thokr) (`jrnxf/thokr`) | ★ 606 | ✨ sleek typing tui with visualized results and historical logging |
| [**pik**](https://github.com/jacek-kurlit/pik) (`jacek-kurlit/pik`) | ★ 592 | Process Interactive Kill |
| [**plastic**](https://github.com/Amjad50/plastic) (`Amjad50/plastic`) | ★ 589 | NES emulator in rust with egui and TUI |
| [**diskwatch**](https://github.com/matthart1983/diskwatch) (`matthart1983/diskwatch`) | ★ 577 | Read-only disk diagnostics in your terminal. Inspect activity, capacity, health and busy files. |

</details>

### 4. File Managers, Sync & Disk Utilities (25)

<details>
<summary>Expand 25 verified projects (★ 503 – 37.3k)</summary>

| Project | Stars | Description |
| :--- | :---: | :--- |
| [**pnpm**](https://github.com/pnpm/pnpm) (`pnpm/pnpm`) | ★ 37.3k | Fast, disk space efficient package manager |
| [**misterdownloadmanager**](https://github.com/anefzaoui/misterdownloadmanager) (`anefzaoui/misterdownloadmanager`) | ★ 24.2k | misterdownloadmanager: The ultimate open-source, clean-room download manager written from scratch in pure Rust for Windows... |
| [**wordcraft**](https://github.com/storytold/wordcraft) (`storytold/wordcraft`) | ★ 19.3k | WordCraft: an open-source, clean-room word processor in pure Rust |
| [**arnis**](https://github.com/louis-e/arnis) (`louis-e/arnis`) | ★ 19.1k | Generate any location from the real world in Minecraft with a high level of detail. |
| [**Arke**](https://github.com/Koimsurai/Arke) (`Koimsurai/Arke`) | ★ 13.3k | A fast, beautiful file explorer for Windows that never makes you wait. Built with Rust and GPUI. |
| [**grpc-rust**](https://github.com/grpc/grpc-rust) (`grpc/grpc-rust`) | ★ 12.7k | A native gRPC client & server implementation with async/await support. |
| [**dufs**](https://github.com/sigoden/dufs) (`sigoden/dufs`) | ★ 11.3k | A file server that supports static serving, uploading, searching, accessing control, webdav... |
| [**cadcraft**](https://github.com/storytold/cadcraft) (`storytold/cadcraft`) | ★ 9.0k | CADCraft: computer-aided design and drafting — an open-source, clean-room CAD application in pure Rust |
| [**abstreet**](https://github.com/a-b-street/abstreet) (`a-b-street/abstreet`) | ★ 8.2k | Transportation planning and traffic simulation software for creating cities friendlier to walking, biking, and public transit |
| [**gridcraft**](https://github.com/storytold/gridcraft) (`storytold/gridcraft`) | ★ 8.2k | GridCraft: an open-source, clean-room spreadsheet in pure Rust. By ArtCraft. |
| [**ludusavi**](https://github.com/mtkennerly/ludusavi) (`mtkennerly/ludusavi`) | ★ 6.7k | Backup tool for PC game saves |
| [**figcraft**](https://github.com/storytold/figcraft) (`storytold/figcraft`) | ★ 6.0k | FigCraft: interface design and prototyping; an open-source, clean-room reimplementation of collaborative design workflows in... |
| [**rustpad**](https://github.com/ekzhang/rustpad) (`ekzhang/rustpad`) | ★ 4.1k | Efficient and minimal collaborative code editor, self-hosted, no database required |
| [**OxiCloud**](https://github.com/AtalayaLabs/OxiCloud) (`AtalayaLabs/OxiCloud`) | ★ 3.8k | ☁️ Ultra-fast, secure & lightweight self-hosted cloud storage — your files, photos, calendars & contacts, all in one place... |
| [**typeshare**](https://github.com/1Password/typeshare) (`1Password/typeshare`) | ★ 3.0k | Typeshare is the ultimate tool for synchronizing your type definitions between Rust and other languages for seamless FFI. |
| [**kondo**](https://github.com/tbillington/kondo) (`tbillington/kondo`) | ★ 2.6k | Cleans dependencies and build artifacts from your projects. |
| [**caligula**](https://github.com/ifd3f/caligula) (`ifd3f/caligula`) | ★ 2.5k | A user-friendly, lightweight TUI for disk imaging |
| [**sofka**](https://github.com/nklmilojevic/sofka) (`nklmilojevic/sofka`) | ★ 2.0k | A Kubernetes TUI, reimagined in Rust - built on kube-rs and ratatui, async-first from the ground up. |
| [**hoodik**](https://github.com/hudikhq/hoodik) (`hudikhq/hoodik`) | ★ 1.6k | Self hosted, easy to install end to end encrypted storage drive |
| [**lstr**](https://github.com/bgreenwell/lstr) (`bgreenwell/lstr`) | ★ 1.6k | A fast, minimalist directory tree viewer, written in Rust. |
| [**dockpanel**](https://github.com/ovexro/dockpanel) (`ovexro/dockpanel`) | ★ 1.1k | Modern server management panel built with Rust and React. Sites, databases, Docker apps, Git deploy, mail, DNS, monitoring... |
| [**felix**](https://github.com/kyoheiu/felix) (`kyoheiu/felix`) | ★ 923 | tui file manager with vim-like key mapping |
| [**valheim-docker**](https://github.com/mbround18/valheim-docker) (`mbround18/valheim-docker`) | ★ 859 | Valheim Docker powered by Odin. The Valheim dedicated gameserver manager which is designed with resiliency in mind by... |
| [**trashy**](https://github.com/oberblastmeister/trashy) (`oberblastmeister/trashy`) | ★ 538 | a cli system trash manager, alternative to rm and trash-cli |
| [**as-tree**](https://github.com/jez/as-tree) (`jez/as-tree`) | ★ 503 | Print a list of paths as a tree of paths 🌳 |

</details>

### 5. System, Process & Network Monitoring (57)

<details>
<summary>Expand 57 verified projects (★ 505 – 43.9k)</summary>

| Project | Stars | Description |
| :--- | :---: | :--- |
| [**sniffnet**](https://github.com/GyulyVGC/sniffnet) (`GyulyVGC/sniffnet`) | ★ 43.9k | Comfortably monitor your network traffic 🕵️‍♂️ |
| [**cua**](https://github.com/trycua/cua) (`trycua/cua`) | ★ 35.7k | Scale computer-use 2.0 with open-source drivers, cross-OS sandboxes, and benchmarks for training, evaluation, and data generation. |
| [**influxdb**](https://github.com/influxdata/influxdb) (`influxdata/influxdb`) | ★ 31.9k | Scalable datastore for metrics, events, and real-time analytics |
| [**OpenLogi**](https://github.com/AprilNEA/OpenLogi) (`AprilNEA/OpenLogi`) | ★ 27.0k | ⚡️A native, local-first alternative to Logitech Options+, written in Rust 🦀 — remap buttons, DPI, and SmartShift over HID++... |
| [**vector**](https://github.com/vectordotdev/vector) (`vectordotdev/vector`) | ★ 23.2k | A high-performance observability data pipeline. |
| [**flow**](https://github.com/meta/flow) (`meta/flow`) | ★ 22.3k | Adds static typing to JavaScript to improve developer productivity and code quality. |
| [**Ciphey**](https://github.com/bee-san/Ciphey) (`bee-san/Ciphey`) | ★ 21.8k | ⚡ Automatically decrypt encryptions without knowing the key or cipher, decode encodings, and crack hashes ⚡ |
| [**solidcraft**](https://github.com/tangency-labs/solidcraft) (`tangency-labs/solidcraft`) | ★ 21.5k | SolidCraft: an open-source parametric 3D CAD application built in pure Rust. Desktop, web, and automation through MCP. |
| [**RustScan**](https://github.com/bee-san/RustScan) (`bee-san/RustScan`) | ★ 20.9k | 🤖 The Modern Port Scanner 🤖 |
| [**yaak**](https://github.com/mountain-loop/yaak) (`mountain-loop/yaak`) | ★ 19.6k | The most intuitive desktop API client. Organize and execute REST, GraphQL, WebSockets, Server Sent Events, and gRPC 🦬 |
| [**hurl**](https://github.com/Orange-OpenSource/hurl) (`Orange-OpenSource/hurl`) | ★ 19.5k | Hurl, run and test HTTP requests with plain text. |
| [**Argus**](https://github.com/Ray-lea/Argus) (`Ray-lea/Argus`) | ★ 19.0k | 现代 Windows 任务管理器 · A modern task manager for Windows, built with Rust and GPUI Kit. |
| [**py-spy**](https://github.com/benfred/py-spy) (`benfred/py-spy`) | ★ 15.7k | Sampling profiler for Python programs |
| [**EasyTier**](https://github.com/EasyTier/EasyTier) (`EasyTier/EasyTier`) | ★ 15.5k | A simple, decentralized mesh VPN with WireGuard support. |
| [**rathole**](https://github.com/rathole-org/rathole) (`rathole-org/rathole`) | ★ 14.6k | A lightweight and high-performance reverse proxy for NAT traversal, written in Rust. An alternative to frp and ngrok. |
| [**rust-clippy**](https://github.com/rust-lang/rust-clippy) (`rust-lang/rust-clippy`) | ★ 13.8k | A bunch of lints to catch common mistakes and improve your Rust code. Book: https://doc.rust-lang.org/clippy/ |
| [**quiche**](https://github.com/cloudflare/quiche) (`cloudflare/quiche`) | ★ 12.9k | 🥧 Savoury implementation of the QUIC transport protocol and HTTP/3 |
| [**eww**](https://github.com/elkowar/eww) (`elkowar/eww`) | ★ 12.8k | ElKowars wacky widgets |
| [**spotifast**](https://github.com/crmne/spotifast) (`crmne/spotifast`) | ★ 11.9k | Spotify, native and fast. One lightweight Rust app for your whole library, local playback, and Spotify Connect on Linux... |
| [**talent-plan**](https://github.com/pingcap/talent-plan) (`pingcap/talent-plan`) | ★ 11.1k | open source training courses about distributed database and distributed systems |
| [**shadowsocks-rust**](https://github.com/shadowsocks/shadowsocks-rust) (`shadowsocks/shadowsocks-rust`) | ★ 11.0k | A Rust port of shadowsocks |
| [**rustdesk-server**](https://github.com/rustdesk/rustdesk-server) (`rustdesk/rustdesk-server`) | ★ 11.0k | RustDesk Server Program |
| [**oha**](https://github.com/hatoo/oha) (`hatoo/oha`) | ★ 10.9k | Ohayou(おはよう), HTTP load generator, inspired by rakyll/hey with tui animation. |
| [**check-if-email-exists**](https://github.com/reacherhq/check-if-email-exists) (`reacherhq/check-if-email-exists`) | ★ 10.6k | Check if an email address exists without sending any email, written in Rust. Comes with a ⚙️ HTTP backend. |
| [**min-sized-rust**](https://github.com/johnthagen/min-sized-rust) (`johnthagen/min-sized-rust`) | ★ 9.9k | 🦀 How to minimize Rust binary size 📦 https://github.com/johnthagen/min-sized-rust |
| [**warpgate**](https://github.com/warp-tech/warpgate) (`warp-tech/warpgate`) | ★ 8.5k | Fully transparent SSH, HTTPS, Kubernetes, database and RDP/VNC bastion/PAM that doesn't need additional client-side software |
| [**pixi**](https://github.com/prefix-dev/pixi) (`prefix-dev/pixi`) | ★ 8.1k | Powerful system-level package manager for Linux, macOS and Windows written in Rust – building on top of the Conda ecosystem. |
| [**libreget**](https://github.com/OpenSelena/libreget) (`OpenSelena/libreget`) | ★ 7.9k | Open-source download manager & offline media toolbox for YouTube, music, social media, learning platforms & 1,800+ sites... |
| [**mullvadvpn-app**](https://github.com/mullvad/mullvadvpn-app) (`mullvad/mullvadvpn-app`) | ★ 7.9k | The Mullvad VPN client app for desktop and mobile |
| [**veloren**](https://github.com/veloren/veloren) (`veloren/veloren`) | ★ 7.8k | [mirror of https://gitlab.com/veloren/veloren] An open world, open source voxel RPG inspired by Dwarf Fortress and Cube World... |
| [**topcoat**](https://github.com/tokio-rs/topcoat) (`tokio-rs/topcoat`) | ★ 7.6k | A batteries-included framework for building web apps |
| [**wstunnel**](https://github.com/erebe/wstunnel) (`erebe/wstunnel`) | ★ 7.3k | Tunnel all your traffic over Websocket or HTTP2 - Bypass firewalls/DPI - Static binary available |
| [**opendisplay**](https://github.com/peetzweg/opendisplay) (`peetzweg/opendisplay`) | ★ 6.9k | Turn any screen into a second monitor: use an iPhone, iPad, Android device or spare laptop as a true extended display for your... |
| [**cloud-hypervisor**](https://github.com/cloud-hypervisor/cloud-hypervisor) (`cloud-hypervisor/cloud-hypervisor`) | ★ 6.7k | A Virtual Machine Monitor for modern Cloud workloads. Features include CPU, memory and device hotplug, support for running... |
| [**Telegram-Drive**](https://github.com/caamer20/Telegram-Drive) (`caamer20/Telegram-Drive`) | ★ 6.1k | Turn your Telegram account into an unlimited, secure cloud storage drive. An Open-source desktop app built with Tauri, Rust... |
| [**scanopy**](https://github.com/scanopy/scanopy) (`scanopy/scanopy`) | ★ 6.1k | Network diagrams that update themselves |
| [**LACT**](https://github.com/ilya-zlobintsev/LACT) (`ilya-zlobintsev/LACT`) | ★ 6.0k | Linux GPU Configuration And Monitoring Tool |
| [**zapfast**](https://github.com/crmne/zapfast) (`crmne/zapfast`) | ★ 6.0k | ZapFast: a fast, native WhatsApp client in Rust and egui |
| [**topgrade**](https://github.com/topgrade-rs/topgrade) (`topgrade-rs/topgrade`) | ★ 4.9k | Upgrade all the things |
| [**epicenter**](https://github.com/EpicenterHQ/epicenter) (`EpicenterHQ/epicenter`) | ★ 4.9k | Build and run personal apps in TypeScript on your own computer. |
| [**deepseek-harness-desktop**](https://github.com/dsh-tauri/deepseek-harness-desktop) (`dsh-tauri/deepseek-harness-desktop`) | ★ 3.8k | DSH Tauri 桌面版 - Better DSH desktop, zero environment setup, preset plugins, Windows / macOS / Linux. |
| [**vizia**](https://github.com/vizia/vizia) (`vizia/vizia`) | ★ 2.4k | A declarative reactive GUI library written in Rust |
| [**numa**](https://github.com/razvandimescu/numa) (`razvandimescu/numa`) | ★ 2.0k | Portable DNS resolver in Rust: .numa local domains, ad blocking, developer overrides, DoT/DoH/ODoH and DNSSEC |
| [**spacer**](https://github.com/samwho/spacer) (`samwho/spacer`) | ★ 1.8k | CLI tool to insert spacers when command output stops |
| [**proxelar**](https://github.com/emanuele-em/proxelar) (`emanuele-em/proxelar`) | ★ 1.1k | Scriptable local traffic workbench for inspecting, intercepting, replaying, and rewriting HTTP/HTTPS and WebSocket traffic. |
| [**cloudflare-speed-cli**](https://github.com/kavehtehrani/cloudflare-speed-cli) (`kavehtehrani/cloudflare-speed-cli`) | ★ 1.1k | CLI for internet speed test via cloudflare |
| [**VTCode**](https://github.com/vinhnx/VTCode) (`vinhnx/VTCode`) | ★ 931 | VT Code is an open-source agent harness. |
| [**virtual-display-rs**](https://github.com/MolotovCherry/virtual-display-rs) (`MolotovCherry/virtual-display-rs`) | ★ 911 | A Windows virtual display driver to add multiple virtual monitors to your PC! For Win10+. Works with VR, obs, streaming... |
| [**rust-yew-realworld-example-app**](https://github.com/jetli/rust-yew-realworld-example-app) (`jetli/rust-yew-realworld-example-app`) | ★ 885 | Exemplary real world app built with Rust + Yew + WebAssembly, by Function Components + Hooks, also supports desktop by Tauri. |
| [**nport**](https://github.com/tuanngocptn/nport) (`tuanngocptn/nport`) | ★ 780 | Give your local dev server a public HTTPS URL in one command. A free ngrok alternative on Cloudflare's edge, with custom... |
| [**zeabur**](https://github.com/zeabur-oss/zeabur) (`zeabur-oss/zeabur`) | ★ 768 | Deploy apps on your own server from Git, Docker Compose or an app template. Runs on Kubernetes. |
| [**typstudio**](https://github.com/Cubxity/typstudio) (`Cubxity/typstudio`) | ★ 733 | A W.I.P desktop application for a new typesetting language, typst. |
| [**MuseLink**](https://github.com/Aenvo/MuseLink) (`Aenvo/MuseLink`) | ★ 723 | MuseLink securely connects Muse to Windows, Linux & macOS via Muse's official custom connector — no Muse account credentials... |
| [**ngrrram**](https://github.com/wintermute-cell/ngrrram) (`wintermute-cell/ngrrram`) | ★ 674 | A TUI tool to help you type faster and learn new layouts. Includes a free cat. |
| [**xfr**](https://github.com/lance0/xfr) (`lance0/xfr`) | ★ 601 | A modern iperf3 alternative with a live TUI, multi-client server, and QUIC support. Built in Rust. |
| [**iam-policy-autopilot**](https://github.com/awslabs/iam-policy-autopilot) (`awslabs/iam-policy-autopilot`) | ★ 508 | IAM Policy Autopilot is an open source static code analysis tool that helps you quickly create baseline AWS IAM policies that... |
| [**enroute**](https://github.com/enroute-sh/enroute) (`enroute-sh/enroute`) | ★ 505 | Programmable git infrastructure on top of object storage. Think turbopuffer for git. Open source alternative to Pierre... |

</details>

### 6. Text Editors, IDEs & Publishing (25)

<details>
<summary>Expand 25 verified projects (★ 515 – 43.7k)</summary>

| Project | Stars | Description |
| :--- | :---: | :--- |
| [**artcraft**](https://github.com/storytold/artcraft) (`storytold/artcraft`) | ★ 43.7k | ArtCraft is an intentional crafting engine for artists, designers, and filmmakers |
| [**pdfcraft**](https://github.com/storytold/pdfcraft) (`storytold/pdfcraft`) | ★ 23.1k | PdfCraft: An open-source PDF reader and editor written from scratch in pure Rust |
| [**filmcraft**](https://github.com/storytold/filmcraft) (`storytold/filmcraft`) | ★ 19.9k | FilmCraft: An open-source, nonlinear video editor written from scratch in pure Rust |
| [**xi-editor**](https://github.com/xi-editor/xi-editor) (`xi-editor/xi-editor`) | ★ 19.8k | A modern editor with a backend written in Rust. |
| [**harper**](https://github.com/Automattic/harper) (`Automattic/harper`) | ★ 18.4k | Offline, privacy-first grammar checker. Fast, open-source, Rust-powered |
| [**rust-analyzer**](https://github.com/rust-lang/rust-analyzer) (`rust-lang/rust-analyzer`) | ★ 17.1k | A Rust compiler front-end for IDEs |
| [**lightcraft**](https://github.com/storytold/lightcraft) (`storytold/lightcraft`) | ★ 17.0k | LightCraft: An open-source non-destructive photo editor written from scratch in pure Rust |
| [**vectorcraft**](https://github.com/storytold/vectorcraft) (`storytold/vectorcraft`) | ★ 12.5k | VectorCraft: An open-source vector art tool written from scratch in pure Rust |
| [**rnote**](https://github.com/flxzt/rnote) (`flxzt/rnote`) | ★ 12.0k | Sketch and take handwritten notes. |
| [**RapidRAW**](https://github.com/CyberTimon/RapidRAW) (`CyberTimon/RapidRAW`) | ★ 11.5k | A beautiful, non-destructive, and GPU-accelerated RAW image editor built with performance in mind. |
| [**anarlog**](https://github.com/fastrepl/anarlog) (`fastrepl/anarlog`) | ★ 10.1k | Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola. |
| [**gyroflow**](https://github.com/gyroflow/gyroflow) (`gyroflow/gyroflow`) | ★ 9.9k | Video stabilization using gyroscope data |
| [**rust-blog**](https://github.com/pretzelhammer/rust-blog) (`pretzelhammer/rust-blog`) | ★ 8.4k | Educational blog posts for Rust beginners |
| [**fframes**](https://github.com/dmtrKovalenko/fframes) (`dmtrKovalenko/fframes`) | ★ 7.1k | programmatic video rendering framework that is actually fast |
| [**zero-to-production**](https://github.com/LukeMathWalker/zero-to-production) (`LukeMathWalker/zero-to-production`) | ★ 6.6k | Code for "Zero To Production In Rust", a book on API development using Rust. |
| [**zensical**](https://github.com/zensical/zensical) (`zensical/zensical`) | ★ 6.4k | A modern static site generator by the Material for MkDocs team |
| [**typos**](https://github.com/crate-ci/typos) (`crate-ci/typos`) | ★ 4.2k | Source code spell checker |
| [**evil-helix**](https://github.com/usagi-flow/evil-helix) (`usagi-flow/evil-helix`) | ★ 1.4k | Bringing the Helix editor to the evil side |
| [**HyScribe**](https://github.com/hyscaler/HyScribe) (`hyscaler/HyScribe`) | ★ 989 | HyScribe: Drop-in WordPress Rust replacement |
| [**cargo-hack**](https://github.com/taiki-e/cargo-hack) (`taiki-e/cargo-hack`) | ★ 889 | Cargo subcommand to provide various options useful for testing and continuous integration. |
| [**immich-automated-selfie-timelapse**](https://github.com/ArnaudCrl/immich-automated-selfie-timelapse) (`ArnaudCrl/immich-automated-selfie-timelapse`) | ★ 842 | Automated face extraction, resizing and alignment suitable to make a selfie timelapse video. |
| [**drift**](https://github.com/dadbodgeoff/drift) (`dadbodgeoff/drift`) | ★ 796 | Codebase intelligence for AI. Detects patterns & conventions + remembers decisions across sessions. MCP server for any IDE... |
| [**codesnap**](https://github.com/codesnap-rs/codesnap) (`codesnap-rs/codesnap`) | ★ 578 | 🦀️📸 Pure Rust tool to generate beautiful code snapshots, provide CLI and Library |
| [**fw**](https://github.com/brocode/fw) (`brocode/fw`) | ★ 565 | workspace productivity booster |
| [**jotsy**](https://github.com/ohsayan/jotsy) (`ohsayan/jotsy`) | ★ 515 | Jotsy is a self-hosted, free and open-source note taking app with a goal of simplicity in mind |

</details>

### 7. Git & Version Control (10)

<details>
<summary>Expand 10 verified projects (★ 605 – 32.9k)</summary>

| Project | Stars | Description |
| :--- | :---: | :--- |
| [**jj**](https://github.com/jj-vcs/jj) (`jj-vcs/jj`) | ★ 32.9k | A Git-compatible VCS that is both simple and powerful |
| [**gitbutler**](https://github.com/gitbutlerapp/gitbutler) (`gitbutlerapp/gitbutler`) | ★ 22.1k | The GitButler version control client, backed by Git, powered by Tauri/Rust/Svelte |
| [**onefetch**](https://github.com/o2sh/onefetch) (`o2sh/onefetch`) | ★ 12.1k | Command-line Git information tool |
| [**lore**](https://github.com/EpicGames/lore) (`EpicGames/lore`) | ★ 9.4k | Lore is a next-generation, open source version control system |
| [**zizmor**](https://github.com/zizmorcore/zizmor) (`zizmorcore/zizmor`) | ★ 7.3k | Static analysis for GitHub Actions (and more) |
| [**git-branchless**](https://github.com/arxanas/git-branchless) (`arxanas/git-branchless`) | ★ 4.2k | High-velocity, monorepo-scale workflow for Git |
| [**wrkflw**](https://github.com/bahdotsh/wrkflw) (`bahdotsh/wrkflw`) | ★ 3.4k | Validate and Run GitHub Actions locally. |
| [**gitu**](https://github.com/altsem/gitu) (`altsem/gitu`) | ★ 3.0k | A TUI Git client inspired by Magit |
| [**cocogitto**](https://github.com/cocogitto/cocogitto) (`cocogitto/cocogitto`) | ★ 1.2k | The Conventional Commits toolbox |
| [**ubi**](https://github.com/houseabsolute/ubi) (`houseabsolute/ubi`) | ★ 605 | The Universal Binary Installer |

</details>

### 8. Language Toolchains, DevOps & Task Runners (39)

<details>
<summary>Expand 39 verified projects (★ 631 – 109.1k)</summary>

| Project | Stars | Description |
| :--- | :---: | :--- |
| [**deno**](https://github.com/denoland/deno) (`denoland/deno`) | ★ 109.1k | A modern runtime for JavaScript and TypeScript. |
| [**parcel**](https://github.com/parcel-bundler/parcel) (`parcel-bundler/parcel`) | ★ 44.0k | The zero configuration build tool for the web. 📦🚀 |
| [**mise**](https://github.com/jdx/mise) (`jdx/mise`) | ★ 37.0k | dev tools, env vars, task runner |
| [**yew**](https://github.com/yewstack/yew) (`yewstack/yew`) | ★ 32.9k | Rust / Wasm framework for creating reliable and efficient web applications |
| [**nautilus_trader**](https://github.com/nautechsystems/nautilus_trader) (`nautechsystems/nautilus_trader`) | ★ 32.3k | Production-grade Rust-native trading engine with deterministic event-driven architecture |
| [**Cap**](https://github.com/CapSoftware/Cap) (`CapSoftware/Cap`) | ★ 26.4k | Open source Loom alternative. Beautiful, shareable screen recordings. |
| [**SpacetimeDB**](https://github.com/clockworklabs/SpacetimeDB) (`clockworklabs/SpacetimeDB`) | ★ 25.6k | Development at the speed of light |
| [**RustPython**](https://github.com/RustPython/RustPython) (`RustPython/RustPython`) | ★ 22.5k | A Python Interpreter written in Rust |
| [**gleam**](https://github.com/gleam-lang/gleam) (`gleam-lang/gleam`) | ★ 22.1k | ⭐️ A friendly language for building type-safe, scalable systems! |
| [**iii**](https://github.com/iii-hq/iii) (`iii-hq/iii`) | ★ 19.0k | Effortlessly compose, extend, observe, discover, and react to every service in real-time for the first time ever. |
| [**relay**](https://github.com/meta/relay) (`meta/relay`) | ★ 19.0k | Relay is a JavaScript framework for building data-driven React applications. |
| [**wasmtime**](https://github.com/bytecodealliance/wasmtime) (`bytecodealliance/wasmtime`) | ★ 19.0k | A lightweight WebAssembly runtime that is fast, secure, and standards-compliant |
| [**mold**](https://github.com/rui314/mold) (`rui314/mold`) | ★ 17.8k | mold 🦠: A Modern Linker in Rust 🦀 |
| [**volta**](https://github.com/volta-cli/volta) (`volta-cli/volta`) | ★ 13.1k | Volta: JS Toolchains as Code. ⚡ |
| [**perspective**](https://github.com/perspective-dev/perspective) (`perspective-dev/perspective`) | ★ 12.1k | A data visualization and analytics component, especially well-suited for large and/or streaming datasets. |
| [**BabelDOC**](https://github.com/funstory-ai/BabelDOC) (`funstory-ai/BabelDOC`) | ★ 10.0k | Yet Another Document Translator |
| [**databend**](https://github.com/databendlabs/databend) (`databendlabs/databend`) | ★ 9.5k | Data Agent Ready Warehouse : One for Analytics, Search, AI, Python Sandbox. — rebuilt from scratch. Unified architecture on... |
| [**microsandbox**](https://github.com/superradcompany/microsandbox) (`superradcompany/microsandbox`) | ★ 9.4k | 🧱 easy, fast, programmable and local-first microVM runtime and library |
| [**monty**](https://github.com/pydantic/monty) (`pydantic/monty`) | ★ 9.3k | A secure Python sandbox, written in Rust, for code written by AI. |
| [**wasm-bindgen**](https://github.com/wasm-bindgen/wasm-bindgen) (`wasm-bindgen/wasm-bindgen`) | ★ 9.2k | Facilitating high-level interactions between Wasm modules and JavaScript |
| [**napi-rs**](https://github.com/napi-rs/napi-rs) (`napi-rs/napi-rs`) | ★ 8.2k | A framework for building compiled Node.js add-ons in Rust via Node-API |
| [**youki**](https://github.com/youki-dev/youki) (`youki-dev/youki`) | ★ 7.7k | A container runtime written in Rust |
| [**wasm-pack**](https://github.com/wasm-bindgen/wasm-pack) (`wasm-bindgen/wasm-pack`) | ★ 7.3k | 📦✨ your favorite rust -> wasm workflow tool! |
| [**rustfmt**](https://github.com/rust-lang/rustfmt) (`rust-lang/rustfmt`) | ★ 7.1k | Format Rust code |
| [**lldap**](https://github.com/lldap/lldap) (`lldap/lldap`) | ★ 6.7k | Light LDAP implementation |
| [**spin**](https://github.com/spinframework/spin) (`spinframework/spin`) | ★ 6.6k | Spin is the open source developer tool for building and running serverless applications powered by WebAssembly. |
| [**panda**](https://github.com/chakra-ui/panda) (`chakra-ui/panda`) | ★ 6.3k | 🐼 Universal, Type-Safe, CSS-in-JS Framework for Design Systems ⚡️ |
| [**libsignal**](https://github.com/signalapp/libsignal) (`signalapp/libsignal`) | ★ 6.2k | Home to the Signal Protocol as well as other cryptographic primitives which make Signal possible. |
| [**PyOxidizer**](https://github.com/indygreg/PyOxidizer) (`indygreg/PyOxidizer`) | ★ 6.2k | A modern Python application packaging and distribution tool |
| [**Piik**](https://github.com/TNTcraftHIM/Piik) (`TNTcraftHIM/Piik`) | ★ 5.2k | Free, open-source screen sharing for private live streams with friends. Watch together in a browser or self-host Piik... |
| [**libreddit**](https://github.com/libreddit/libreddit) (`libreddit/libreddit`) | ★ 5.2k | Private front-end for Reddit |
| [**nixpacks**](https://github.com/railwayapp/nixpacks) (`railwayapp/nixpacks`) | ★ 3.6k | App source + Nix packages + Docker = Image |
| [**pyapp**](https://github.com/ofek/pyapp) (`ofek/pyapp`) | ★ 2.0k | Runtime installer for Python applications |
| [**click**](https://github.com/databricks/click) (`databricks/click`) | ★ 1.5k | The "Command Line Interactive Controller for Kubernetes" |
| [**artifact-keeper**](https://github.com/artifact-keeper/artifact-keeper) (`artifact-keeper/artifact-keeper`) | ★ 1.4k | Open-source universal artifact registry. Drop-in Artifactory/Nexus alternative with 40+ package formats, security scanning... |
| [**wakaru**](https://github.com/pionxzh/wakaru) (`pionxzh/wakaru`) | ★ 1.1k | 🔪📦 Javascript decompiler for modern frontend |
| [**chhoto-url**](https://github.com/SinTan1729/chhoto-url) (`SinTan1729/chhoto-url`) | ★ 1.0k | A simple, blazingly fast, self-hosted URL shortener with no unnecessary features; written in Rust |
| [**hopp**](https://github.com/gethopp/hopp) (`gethopp/hopp`) | ★ 757 | The best OSS remote pair programming app. |
| [**python-launcher**](https://github.com/brettcannon/python-launcher) (`brettcannon/python-launcher`) | ★ 631 | Python launcher for Unix |

</details>

### 9. Databases, Search & Self-Hosted Infrastructure (29)

<details>
<summary>Expand 29 verified projects (★ 536 – 37.2k)</summary>

| Project | Stars | Description |
| :--- | :---: | :--- |
| [**rustfs**](https://github.com/rustfs/rustfs) (`rustfs/rustfs`) | ★ 37.2k | RustFS is an open-source, S3-compatible high-performance object storage system supporting migration and coexistence with other... |
| [**surrealdb**](https://github.com/surrealdb/surrealdb) (`surrealdb/surrealdb`) | ★ 33.4k | A scalable, distributed, collaborative, document-graph database, for the realtime web |
| [**neon**](https://github.com/neondatabase/neon) (`neondatabase/neon`) | ★ 23.5k | Neon: Serverless Postgres. We separated storage and compute to offer autoscaling, code-like database branching, and scale to zero. |
| [**prime-agent**](https://github.com/PrimeIntellect-ai/prime-agent) (`PrimeIntellect-ai/prime-agent`) | ★ 23.1k | A self-improving RLM agent for coding workflows and long-running autonomous tasks. |
| [**sonic**](https://github.com/valeriansaliou/sonic) (`valeriansaliou/sonic`) | ★ 21.4k | 🦔 Fast, lightweight & schema-less search backend. An alternative to Elasticsearch that runs on a few MBs of RAM. |
| [**stalwart**](https://github.com/stalwartlabs/stalwart) (`stalwartlabs/stalwart`) | ★ 16.9k | All-in-one Mail & Collaboration server. Secure, scalable and fluent in every protocol (IMAP, JMAP, SMTP, CalDAV, CardDAV, WebDAV). |
| [**tantivy**](https://github.com/quickwit-oss/tantivy) (`quickwit-oss/tantivy`) | ★ 16.6k | Tantivy is a full-text search engine library inspired by Apache Lucene and written in Rust |
| [**komodo**](https://github.com/moghtech/komodo) (`moghtech/komodo`) | ★ 13.2k | 🦎 a tool to build and deploy software on many servers 🦎 |
| [**quickwit**](https://github.com/quickwit-oss/quickwit) (`quickwit-oss/quickwit`) | ★ 11.9k | Cloud-native OSS search engine for observability |
| [**prql**](https://github.com/PRQL/prql) (`PRQL/prql`) | ★ 11.0k | PRQL is a modern language for transforming data — a simple, powerful, pipelined SQL replacement |
| [**wealthfolio**](https://github.com/wealthfolio/wealthfolio) (`wealthfolio/wealthfolio`) | ★ 10.0k | A beautiful, private, local-first personal finance tracker. Investments, net worth, spending, and simulations. |
| [**paradedb**](https://github.com/paradedb/paradedb) (`paradedb/paradedb`) | ★ 9.6k | One Postgres for your application data, full-text search, vector retrieval, and aggregations. Home of the pg_search extension. |
| [**tailspin**](https://github.com/bensadeh/tailspin) (`bensadeh/tailspin`) | ★ 8.2k | 🌀 A log file highlighter |
| [**toydb**](https://github.com/erikgrinaker/toydb) (`erikgrinaker/toydb`) | ★ 7.3k | Distributed SQL database in Rust, written as an educational project |
| [**tracing**](https://github.com/tokio-rs/tracing) (`tokio-rs/tracing`) | ★ 7.2k | Application level tracing for Rust. |
| [**rivet**](https://github.com/rivet-dev/rivet) (`rivet-dev/rivet`) | ★ 7.1k | The orchestrator for agentic workloads. A fast, high-density and scalable orchestrator for every workload an agent needs. |
| [**pgrust**](https://github.com/malisper/pgrust) (`malisper/pgrust`) | ★ 6.6k | Postgres rewritten in Rust, now faster than Postgres and Clickhouse |
| [**RediSearch**](https://github.com/RediSearch/RediSearch) (`RediSearch/RediSearch`) | ★ 6.2k | A query and indexing engine for Redis, providing secondary indexing, full-text search, vector similarity search and aggregations. |
| [**IronCalc**](https://github.com/ironcalc/IronCalc) (`ironcalc/IronCalc`) | ★ 4.3k | Main engine of the IronCalc ecosystem |
| [**mCaptcha**](https://github.com/mCaptcha/mCaptcha) (`mCaptcha/mCaptcha`) | ★ 2.5k | A no-nonsense CAPTCHA system with seamless UX - Backend component |
| [**core**](https://github.com/secluso/core) (`secluso/core`) | ★ 1.7k | A privacy-preserving Raspberry Pi home security camera that uses advanced end-to-end encryption. |
| [**wastebin**](https://github.com/matze/wastebin) (`matze/wastebin`) | ★ 892 | wastebin is a pastebin 📝 |
| [**bartib**](https://github.com/nikolassv/bartib) (`nikolassv/bartib`) | ★ 858 | A simple timetracker for the command line. It saves a log of all tracked activities as a plaintext file and allows you to... |
| [**rsky**](https://github.com/blacksky-algorithms/rsky) (`blacksky-algorithms/rsky`) | ★ 728 | An AT Protocol implementation prioritizing community safety and self-governance, written in Rust. |
| [**envelope**](https://github.com/mattrighetti/envelope) (`mattrighetti/envelope`) | ★ 662 | An environment variables cli tool backed by SQLite |
| [**paste**](https://github.com/anna-is-cute/paste) (`anna-is-cute/paste`) | ★ 616 | A sensible, modern pastebin. |
| [**flavours**](https://github.com/Misterio77/flavours) (`Misterio77/flavours`) | ★ 588 | 🎨💧 An easy to use base16 scheme manager that integrates with any workflow. |
| [**nettu-scheduler**](https://github.com/fmeringdal/nettu-scheduler) (`fmeringdal/nettu-scheduler`) | ★ 562 | A self-hosted calendar and scheduler server. |
| [**rustmailer**](https://github.com/rustmailer/rustmailer) (`rustmailer/rustmailer`) | ★ 536 | A self-hosted Email Middleware for IMAP, SMTP, Gmail API, Graph API — built for developers |

</details>

---

## ⚡ Quick Start: Modern Unix Stack

Want to try the most popular Rust CLI replacements right away?

### Install via Homebrew (macOS / Linux)
```bash
brew install ripgrep fd bat eza zoxide delta bottom procs dust xh sd tealdeer starship
```

### Install via Scoop (Windows)
```powershell
scoop install ripgrep fd bat eza zoxide delta bottom dust xh sd tealdeer starship
```

### Install via Cargo
```bash
cargo install ripgrep fd-find bat eza zoxide git-delta bottom procs du-dust xh sd tealdeer starship
```

### Drop-in Shell Aliases (`~/.zshrc` or `~/.bashrc`)
```bash
alias ls="eza --icons=auto"
alias ll="eza -la --icons=auto --git"
alias cat="bat"
alias grep="rg"
alias find="fd"
alias top="btm"
alias ps="procs"
alias du="dust"

# Smarter cd
eval "$(zoxide init zsh)"   # or bash / fish
# Fast prompt
eval "$(starship init zsh)" # or bash / fish
```

---

## 🤝 Contributing

Found an awesome Rust rewrite of an everyday app that should be on this list?
Read [CONTRIBUTING.md](CONTRIBUTING.md) and open a Pull Request!

---

<div align="center">

**If this list helped you discover a faster tool, consider giving it a ⭐ to help others find it!**

</div>
