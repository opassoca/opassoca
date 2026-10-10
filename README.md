# Paçoca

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
- [ksu-hosts-blocklist](https://github.com/opassoca/ksu-hosts-blocklist): systemless hosts blocklist that keeps API gateways and AI apps reachable.

**Android and Termux**

- [gemini-android-client](https://github.com/opassoca/gemini-android-client): unofficial Kotlin/WebView client replicating the Gemini app UI, with native tools and API-key auth.
- [termux-smart-cache](https://github.com/opassoca/termux-smart-cache): clears npm, Gradle and Cargo caches at shell startup and restores them when a build needs them.

**LLM tooling**

- [antigravity-provider-proxy](https://github.com/opassoca/antigravity-provider-proxy): local proxy that runs Antigravity CLI and Claude Code against alternative LLM providers.
- [agy-termux-toolkit](https://github.com/opassoca/agy-termux-toolkit): installer and aliases that wire those CLIs to the proxy on Termux.

**PS3**

- [pfdtool-static-multiarch](https://github.com/opassoca/pfdtool-static-multiarch): static musl builds (aarch64, armhf, x86_64) of pfdtool/sfopatcher for save and trophy editing.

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
