<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Paçoca" src="assets/banner-dark.svg" width="720">
  </picture>
</p>

[English](README.md) | [Português (Brasil)](README.pt-BR.md) | [Español](README.es.md) | [Русский](README.ru.md) | **简体中文**

---

来自巴西里约热内卢的 Android 系统爱好者。我从事 root 与启动工具、KernelSU 模块、逆向工程以及基于 Termux 的基础设施开发。大部分工作都在设备本身上开发和测试，设备是一台已 root 的 Galaxy S10e。

## 关注方向

* **Android 启动与 root：** KernelSU 和 Magisk 模块、早期启动配置、bootloop 恢复。
* **逆向工程：** jadx、apktool、Frida、Hermes 字节码、Xposed/LSPosed hook。
* **内核构建：** 使用 LLVM 完全在 Termux 中交叉编译厂商的联发科（MT6771）内核。
* **消息工具：** 一个实验性的 WhatsApp CLI 分支。
* **游戏主机工具：** PS3 存档/奖杯和预测输入词典工具。

## 精选项目

**Android 启动与 root**

* [ksu-disable-zram-boot](https://github.com/opassoca/ksu-disable-zram-boot)：在启动早期禁用 ZRAM 交换，使设备只使用物理内存。
* [ksu-per-app-sound-routing](https://github.com/opassoca/ksu-per-app-sound-routing)：每次启动时重新应用 One UI 原生的按应用声音路由。

**逆向工程与模拟**

* [aliucord-revived](https://github.com/opassoca/aliucord-revived)：为 Aliucord 提供端到端加密（DAVE）语音通话，以插件形式运行在官方核心之上。
* [bada-wave3-emulation](https://github.com/opassoca/bada-wave3-emulation)：基于 Unicorn 的 ARM 运行器，以及三星 Bada 2.0 固件的笔记（进行中）。

**游戏主机工具**

* [gta4-ps3-dlc-gxt-ptbr](https://github.com/opassoca/gta4-ps3-dlc-gxt-ptbr)：将 GTA IV 资料片的 PC 格式巴西葡萄牙语 GXT 文本适配到 PS3，并通过带校验的 FTP 安装。
* [pfdtool-static-multiarch](https://github.com/opassoca/pfdtool-static-multiarch)：pfdtool/sfopatcher 的静态 musl 构建（aarch64、armhf、x86_64），用于编辑 PS3 存档和奖杯。

## 带修改的分支

* [wacli](https://github.com/opassoca/wacli)：Go 版 WhatsApp CLI 的实验性分支。新增隐私、群组与社区、频道、商业目录、原始 IQ 命令和 Baileys 导入。
* [eZiTextTools](https://github.com/opassoca/eZiTextTools)：用于提取和合并 Zi8 预测输入词典的 PS3 移植版。上游 PR：[quatric/eZiTextTools#1](https://github.com/quatric/eZiTextTools/pull/1)。
* [mtk-easy-su](https://github.com/opassoca/mtk-easy-su)：为 Magisk v25+ 重建无需启动的 root 引导程序。上游 PR：[JunioJsv/mtk-easy-su#241](https://github.com/JunioJsv/mtk-easy-su/pull/241)。

## 上游问题报告

* [Vector #915](https://github.com/JingMatrix/Vector/issues/915)：Samsung Knox 上管理器出现 SIGABRT，原因是针对伪造的进程名查询 `seapp_contexts` 失败。
* [openclaude #1892](https://github.com/Twigpine/openclaude/issues/1892)、[#1896](https://github.com/Twigpine/openclaude/issues/1896)、[#1924](https://github.com/Twigpine/openclaude/issues/1924)、[#1925](https://github.com/Twigpine/openclaude/issues/1925)、[#2126](https://github.com/Twigpine/openclaude/issues/2126)：NVIDIA NIM 提供商问题（流式推理、不受支持的 tool-stream 参数、用量与定价、默认模型回退、上下文窗口限制）。

## 进行中

为 Moto G8 Play（MT6771）定制的 KernelSU Next 内核。源码树现已能构建完整的 `zImage-dtb`；在设备上验证启动是尚未解决的问题。

## 技术栈

Shell（sh/bash）、Python、Kotlin、C 和 Kbuild。Termux、KernelSU Next、Zygisk Next、Vector、Frida、jadx、apktool、Gradle。

我在工作流程中使用 LLM 编程助手（Claude Code、Gemini CLI、Antigravity CLI）。

## 联系方式

邮箱：opassocatutors@gmail.com

Telegram 或 Discord：**@opassoca**
