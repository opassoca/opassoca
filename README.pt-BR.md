<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Paçoca" src="assets/banner-dark.svg" width="720">
  </picture>
</p>

[English](README.md) | **Português (Brasil)** | [Español](README.es.md) | [Русский](README.ru.md) | [简体中文](README.zh.md)

---

Entusiasta de sistemas Android no Rio de Janeiro, Brasil. Trabalho com ferramentas de root e boot, módulos KernelSU, engenharia reversa e infraestrutura baseada em Termux. A maior parte é desenvolvida e testada no próprio aparelho, um Galaxy S10e com root.

## Foco

* **Boot e root no Android:** módulos KernelSU e Magisk, configuração no início do boot, recuperação de bootloop.
* **Engenharia reversa:** jadx, apktool, Frida, bytecode Hermes, hooks Xposed/LSPosed.
* **Builds de kernel:** compilação cruzada de um kernel MediaTek (MT6771) do fabricante com LLVM, inteiramente a partir do Termux.
* **Ferramentas de mensagens:** um fork experimental de uma CLI de WhatsApp.
* **Ferramentas para console:** utilitários de saves/troféus do PS3 e de dicionário de texto preditivo.

## Projetos Selecionados

**Boot e root no Android**

* [ksu-disable-zram-boot](https://github.com/opassoca/ksu-disable-zram-boot): desativa o swap ZRAM no início do boot para o aparelho rodar só com a RAM física.
* [ksu-per-app-sound-routing](https://github.com/opassoca/ksu-per-app-sound-routing): reaplica a separação nativa de som por app do One UI a cada boot.

**Engenharia reversa e emulação**

* [aliucord-revived](https://github.com/opassoca/aliucord-revived): chamadas de voz com criptografia de ponta a ponta (DAVE) para o Aliucord, como plugins sobre o núcleo oficial.
* [bada-wave3-emulation](https://github.com/opassoca/bada-wave3-emulation): runner ARM baseado em Unicorn e notas para o firmware Samsung Bada 2.0 (em andamento).

**Ferramentas para console**

* [gta4-ps3-dlc-gxt-ptbr](https://github.com/opassoca/gta4-ps3-dlc-gxt-ptbr): adapta o texto GXT em português do Brasil dos episódios de GTA IV, do formato PC para o PS3, com instalação por FTP conferida.
* [pfdtool-static-multiarch](https://github.com/opassoca/pfdtool-static-multiarch): builds estáticos musl (aarch64, armhf, x86_64) do pfdtool/sfopatcher para editar saves e troféus do PS3.

## Forks com Alterações

* [wacli](https://github.com/opassoca/wacli): fork experimental da CLI de WhatsApp em Go. Adiciona privacidade, grupos e comunidades, canais, catálogo comercial, comandos IQ brutos e importação do Baileys.
* [eZiTextTools](https://github.com/opassoca/eZiTextTools): port para PS3 que extrai e mescla dicionários de texto preditivo Zi8. PR upstream: [quatric/eZiTextTools#1](https://github.com/quatric/eZiTextTools/pull/1).
* [mtk-easy-su](https://github.com/opassoca/mtk-easy-su): reconstrói o bootstrap de root sem boot para Magisk v25+. PR upstream: [JunioJsv/mtk-easy-su#241](https://github.com/JunioJsv/mtk-easy-su/pull/241).

## Relatos de Bugs Upstream

* [Vector #915](https://github.com/JingMatrix/Vector/issues/915): SIGABRT do gerenciador no Samsung Knox, causado por uma consulta `seapp_contexts` que falha para o nome de processo falsificado.
* [openclaude #1892](https://github.com/Twigpine/openclaude/issues/1892), [#1896](https://github.com/Twigpine/openclaude/issues/1896), [#1924](https://github.com/Twigpine/openclaude/issues/1924), [#1925](https://github.com/Twigpine/openclaude/issues/1925), [#2126](https://github.com/Twigpine/openclaude/issues/2126): problemas do provedor NVIDIA NIM (raciocínio em streaming, parâmetro de tool-stream não suportado, uso e preços, fallback de modelo padrão, limite da janela de contexto).

## Em Andamento

Kernel KernelSU Next personalizado para o Moto G8 Play (MT6771). A árvore já compila um `zImage-dtb` completo; validar o boot no aparelho é o problema em aberto.

## Stack

Shell (sh/bash), Python, Kotlin, C e Kbuild. Termux, KernelSU Next, Zygisk Next, Vector, Frida, jadx, apktool, Gradle.

Uso assistentes de programação com LLM (Claude Code, Gemini CLI, Antigravity CLI) no meu fluxo de trabalho.

## Contato

E-mail: opassocatutors@gmail.com

Telegram ou Discord: **@opassoca**
