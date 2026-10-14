<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Paçoca" src="assets/banner-dark.svg" width="720">
  </picture>
</p>

Android systems tinkerer in Rio de Janeiro, Brazil. I work on root and boot tooling, KernelSU modules, reverse engineering and Termux-based infrastructure. Most of it is developed and tested on-device, on a rooted Galaxy S10e.

## Focus

- **Android boot and root:** KernelSU and Magisk modules, early-boot configuration, bootloop recovery.
- **Reverse engineering:** jadx, apktool, Frida, Hermes bytecode, Xposed/LSPosed hooks.
- **Kernel builds:** cross-compiling a vendor MediaTek (MT6771) kernel with LLVM, entirely from Termux.
- **LLM developer tooling:** provider proxies, installers and an experimental WhatsApp CLI fork.
- **Console tooling:** PS3 save/trophy and predictive-text dictionary utilities.

## Selected projects

**KernelSU modules**

- [ksu-disable-zram-boot](https://github.com/opassoca/ksu-disable-zram-boot): disables ZRAM swap early in boot so the device runs on physical RAM only.
- [ksu-per-app-sound-routing](https://github.com/opassoca/ksu-per-app-sound-routing): re-applies One UI's native per-app sound routing on every boot.
- [ksu-hosts-blocklist](https://github.com/opassoca/ksu-hosts-blocklist): systemless hosts blocklist for junk-content and AI-related sites that keeps API gateways and AI apps reachable.

**Android and Termux**

- [gemini-android-client](https://github.com/opassoca/gemini-android-client): unofficial Kotlin/WebView Gemini client with your own API key and a native bridge for alarms, timers, calendar events and the camera.
- [termux-smart-cache](https://github.com/opassoca/termux-smart-cache): clears npm, Gradle and Cargo caches at shell startup and restores them when a build needs them.
- [rea-termux](https://github.com/opassoca/rea-termux): Termux-compatible fork of morluto/rea; admits Android/Termux as a Linux-compatible host for doctor, JADX and process ownership (upstream: [issue #3047](https://github.com/morluto/rea/issues/3047)).

**LLM tooling**

- [antigravity-provider-proxy](https://github.com/opassoca/antigravity-provider-proxy): local proxy that connects Antigravity CLI and Claude Code to alternative LLM providers (NVIDIA NIM, OpenRouter, DeepSeek, Mistral, Groq, Ollama).
- [agy-termux-toolkit](https://github.com/opassoca/agy-termux-toolkit): documentation archive and design blueprints for the Antigravity CLI ecosystem on Termux.

**PS3**

- [pfdtool-static-multiarch](https://github.com/opassoca/pfdtool-static-multiarch): static musl builds (aarch64, armhf, x86_64) of pfdtool/sfopatcher for save and trophy editing.

## More tools

- [aistudio-chat-exporter](https://github.com/opassoca/aistudio-chat-exporter): userscript that exports Google AI Studio conversations to the Claude chat JSON format.
- [bada-wave3-emulation](https://github.com/opassoca/bada-wave3-emulation): Unicorn-based ARM runner and reverse-engineering notes for Samsung Bada 2.0 (work in progress).
- [emuhub](https://github.com/opassoca/emuhub): Gradle-free Android app shell for the Wave 3 emulation effort (ROM inspection only).
- [mixcapture-xposed](https://github.com/opassoca/mixcapture-xposed): LSPosed module that mixes one app audio output into another app microphone input.
- [termux-fdtoverlay](https://github.com/opassoca/termux-fdtoverlay): dtc fdtoverlay with bundled libfdt, buildable on Termux.
- [termux-wifi-panel](https://github.com/opassoca/termux-wifi-panel): ncurses panel to list and connect to saved Wi-Fi networks (root).
- [termux-tailscale-heal](https://github.com/opassoca/termux-tailscale-heal): Recovery script for tailscaled on Termux, with optional Funnel re-assert.
- [node-eventloop-watchdog](https://github.com/opassoca/node-eventloop-watchdog): Preload module that logs Node.js event-loop stalls and GC activity.
- [android-termux-field-notes](https://github.com/opassoca/android-termux-field-notes): Tested troubleshooting notes for Termux on rooted Android.
- [lmstudio-tailscale-forward](https://github.com/opassoca/lmstudio-tailscale-forward): TCP forwarder to an LM Studio server over Tailscale userspace SOCKS5.
- [nim-key-rotation-proxy](https://github.com/opassoca/nim-key-rotation-proxy): NVIDIA NIM proxies that rotate API keys on rate limits.
- [ps3-webman-tools](https://github.com/opassoca/ps3-webman-tools): background PKG download queue and read-only benchmark for webMAN MOD consoles.
- [llm-trace-corpus-tools](https://github.com/opassoca/llm-trace-corpus-tools): analysis tools for Claude Code sessions and Claude.ai chat exports.
- [claude-sync](https://github.com/opassoca/claude-sync) and [claude-chat-tools](https://github.com/opassoca/claude-chat-tools): claude.ai backup sync and helpers for the exports.
- [bluemail-cleaner](https://github.com/opassoca/bluemail-cleaner): Gmail IMAP audit and cleanup scripts.
- [baileys-pairing-bot](https://github.com/opassoca/baileys-pairing-bot): minimal WhatsApp bot with pairing-code login.
- [TorrentFlix](https://github.com/opassoca/TorrentFlix): Node.js torrent streaming web app with Gemini-powered search and recommendations.
- [apex-bootloop-guard](https://github.com/opassoca/apex-bootloop-guard): boot-health module for APEX-related bootloops on One UI.

## Forks with changes

- [wacli](https://github.com/opassoca/wacli): experimental fork of the Go WhatsApp CLI. Adds privacy, groups and communities, channels, business catalog, raw IQ commands and Baileys import.
- [eZiTextTools](https://github.com/opassoca/eZiTextTools): PS3 port that extracts and merges Zi8 predictive-text dictionaries. Upstream PR: [quatric/eZiTextTools#1](https://github.com/quatric/eZiTextTools/pull/1).
- [mtk-easy-su](https://github.com/opassoca/mtk-easy-su): rebuilds the bootless-root bootstrap for Magisk v25+. Upstream PR: [JunioJsv/mtk-easy-su#241](https://github.com/JunioJsv/mtk-easy-su/pull/241).

## Upstream bug reports

- [Vector #915](https://github.com/JingMatrix/Vector/issues/915): manager SIGABRT on Samsung Knox, caused by a failed `seapp_contexts` lookup for the spoofed process name.
- [openclaude #1892](https://github.com/Twigpine/openclaude/issues/1892), [#1896](https://github.com/Twigpine/openclaude/issues/1896), [#1924](https://github.com/Twigpine/openclaude/issues/1924), [#1925](https://github.com/Twigpine/openclaude/issues/1925), [#2126](https://github.com/Twigpine/openclaude/issues/2126): NVIDIA NIM provider problems (streamed reasoning, unsupported tool-stream parameter, usage and pricing, default model fallback, context window limit).

## In progress

Custom KernelSU Next kernel for the Moto G8 Play (MT6771). The tree now builds a complete `zImage-dtb`; validating boot on the device is the open problem.

## Stack

Shell (sh/bash), Python, Kotlin, C and Kbuild. Termux, KernelSU Next, Zygisk Next, Vector, Frida, jadx, apktool, Gradle.

I use LLM coding assistants (Claude Code, Gemini CLI, Antigravity CLI) in my workflow.

## Contact

Telegram or Discord: **@opassoca**
