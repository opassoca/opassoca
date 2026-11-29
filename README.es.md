<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Paçoca" src="assets/banner-dark.svg" width="720">
  </picture>
</p>

[English](README.md) | [Português (Brasil)](README.pt-BR.md) | **Español** | [Русский](README.ru.md) | [简体中文](README.zh.md)

---

Aficionado a los sistemas Android en Río de Janeiro, Brasil. Trabajo con herramientas de root y arranque, módulos KernelSU, ingeniería inversa e infraestructura basada en Termux. Casi todo se desarrolla y prueba en el propio dispositivo, un Galaxy S10e con root.

## Enfoque

* **Arranque y root en Android:** módulos KernelSU y Magisk, configuración en las primeras fases del arranque, recuperación de bootloops.
* **Ingeniería inversa:** jadx, apktool, Frida, bytecode Hermes, hooks Xposed/LSPosed.
* **Compilación de kernels:** compilación cruzada de un kernel MediaTek (MT6771) del fabricante con LLVM, íntegramente desde Termux.
* **Herramientas de mensajería:** un fork experimental de una CLI de WhatsApp.
* **Herramientas para consolas:** utilidades de partidas guardadas y trofeos de PS3 y de diccionarios de texto predictivo.

## Proyectos Destacados

**Arranque y root en Android**

* [ksu-disable-zram-boot](https://github.com/opassoca/ksu-disable-zram-boot): desactiva el swap ZRAM al inicio del arranque para que el dispositivo funcione solo con RAM física.
* [ksu-per-app-sound-routing](https://github.com/opassoca/ksu-per-app-sound-routing): vuelve a aplicar en cada arranque el enrutamiento de sonido por app nativo de One UI.

**Ingeniería inversa y emulación**

* [aliucord-revived](https://github.com/opassoca/aliucord-revived): llamadas de voz con cifrado de extremo a extremo (DAVE) para Aliucord, como plugins sobre el núcleo oficial.
* [bada-wave3-emulation](https://github.com/opassoca/bada-wave3-emulation): runner ARM basado en Unicorn y notas para el firmware Samsung Bada 2.0 (en curso).

**Herramientas para consolas**

* [gta4-ps3-dlc-gxt-ptbr](https://github.com/opassoca/gta4-ps3-dlc-gxt-ptbr): adapta el texto GXT en portugués de Brasil de los episodios de GTA IV, del formato PC al PS3, con instalación por FTP verificada.
* [pfdtool-static-multiarch](https://github.com/opassoca/pfdtool-static-multiarch): compilaciones estáticas musl (aarch64, armhf, x86_64) de pfdtool/sfopatcher para editar partidas guardadas y trofeos de PS3.

## Forks con Cambios

* [wacli](https://github.com/opassoca/wacli): fork experimental de la CLI de WhatsApp en Go. Añade privacidad, grupos y comunidades, canales, catálogo de empresa, comandos IQ sin procesar e importación de Baileys.
* [eZiTextTools](https://github.com/opassoca/eZiTextTools): port para PS3 que extrae y fusiona diccionarios de texto predictivo Zi8. PR upstream: [quatric/eZiTextTools#1](https://github.com/quatric/eZiTextTools/pull/1).
* [mtk-easy-su](https://github.com/opassoca/mtk-easy-su): reconstruye el bootstrap de root sin arranque para Magisk v25+. PR upstream: [JunioJsv/mtk-easy-su#241](https://github.com/JunioJsv/mtk-easy-su/pull/241).

## Informes de Errores Upstream

* [Vector #915](https://github.com/JingMatrix/Vector/issues/915): SIGABRT del gestor en Samsung Knox, causado por una consulta `seapp_contexts` fallida para el nombre de proceso falsificado.
* [openclaude #1892](https://github.com/Twigpine/openclaude/issues/1892), [#1896](https://github.com/Twigpine/openclaude/issues/1896), [#1924](https://github.com/Twigpine/openclaude/issues/1924), [#1925](https://github.com/Twigpine/openclaude/issues/1925), [#2126](https://github.com/Twigpine/openclaude/issues/2126): problemas del proveedor NVIDIA NIM (razonamiento en streaming, parámetro de tool-stream no admitido, uso y precios, modelo por defecto de respaldo, límite de la ventana de contexto).

## En Curso

Kernel KernelSU Next personalizado para el Moto G8 Play (MT6771). El árbol ya compila un `zImage-dtb` completo; validar el arranque en el dispositivo es el problema abierto.

## Stack

Shell (sh/bash), Python, Kotlin, C y Kbuild. Termux, KernelSU Next, Zygisk Next, Vector, Frida, jadx, apktool, Gradle.

Uso asistentes de programación con LLM (Claude Code, Gemini CLI, Antigravity CLI) en mi flujo de trabajo.

## Contacto

Correo: opassocatutors@gmail.com

Telegram o Discord: **@opassoca**
