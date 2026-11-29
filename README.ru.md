<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Paçoca" src="assets/banner-dark.svg" width="720">
  </picture>
</p>

[English](README.md) | [Português (Brasil)](README.pt-BR.md) | [Español](README.es.md) | **Русский** | [简体中文](README.zh.md)

---

Энтузиаст систем Android из Рио-де-Жанейро, Бразилия. Занимаюсь инструментами root и загрузки, модулями KernelSU, обратной разработкой и инфраструктурой на базе Termux. Большая часть разрабатывается и тестируется прямо на устройстве, Galaxy S10e с root.

## Направления

* **Загрузка и root в Android:** модули KernelSU и Magisk, настройка на ранней стадии загрузки, восстановление после bootloop.
* **Обратная разработка:** jadx, apktool, Frida, байт-код Hermes, хуки Xposed/LSPosed.
* **Сборка ядер:** кросс-компиляция вендорского ядра MediaTek (MT6771) с LLVM, полностью из Termux.
* **Инструменты для обмена сообщениями:** экспериментальный форк CLI для WhatsApp.
* **Инструменты для консолей:** утилиты для сохранений и трофеев PS3 и словарей предиктивного ввода.

## Избранные Проекты

**Загрузка и root в Android**

* [ksu-disable-zram-boot](https://github.com/opassoca/ksu-disable-zram-boot): отключает swap ZRAM на ранней стадии загрузки, чтобы устройство работало только на физической памяти.
* [ksu-per-app-sound-routing](https://github.com/opassoca/ksu-per-app-sound-routing): при каждой загрузке заново применяет встроенную в One UI маршрутизацию звука по приложениям.

**Обратная разработка и эмуляция**

* [aliucord-revived](https://github.com/opassoca/aliucord-revived): голосовые звонки со сквозным шифрованием (DAVE) для Aliucord в виде плагинов поверх официального ядра.
* [bada-wave3-emulation](https://github.com/opassoca/bada-wave3-emulation): ARM-раннер на основе Unicorn и заметки для прошивки Samsung Bada 2.0 (в разработке).

**Инструменты для консолей**

* [gta4-ps3-dlc-gxt-ptbr](https://github.com/opassoca/gta4-ps3-dlc-gxt-ptbr): адаптирует текст GXT на бразильском португальском для эпизодов GTA IV из формата PC под PS3, с проверяемой установкой по FTP.
* [pfdtool-static-multiarch](https://github.com/opassoca/pfdtool-static-multiarch): статические сборки musl (aarch64, armhf, x86_64) pfdtool/sfopatcher для редактирования сохранений и трофеев PS3.

## Форки с Изменениями

* [wacli](https://github.com/opassoca/wacli): экспериментальный форк CLI для WhatsApp на Go. Добавляет приватность, группы и сообщества, каналы, бизнес-каталог, «сырые» IQ-команды и импорт из Baileys.
* [eZiTextTools](https://github.com/opassoca/eZiTextTools): порт для PS3, извлекающий и объединяющий словари предиктивного ввода Zi8. Upstream PR: [quatric/eZiTextTools#1](https://github.com/quatric/eZiTextTools/pull/1).
* [mtk-easy-su](https://github.com/opassoca/mtk-easy-su): пересобирает bootstrap root без загрузки для Magisk v25+. Upstream PR: [JunioJsv/mtk-easy-su#241](https://github.com/JunioJsv/mtk-easy-su/pull/241).

## Сообщения об Ошибках в Upstream

* [Vector #915](https://github.com/JingMatrix/Vector/issues/915): SIGABRT менеджера на Samsung Knox из-за неудачного поиска `seapp_contexts` для подменённого имени процесса.
* [openclaude #1892](https://github.com/Twigpine/openclaude/issues/1892), [#1896](https://github.com/Twigpine/openclaude/issues/1896), [#1924](https://github.com/Twigpine/openclaude/issues/1924), [#1925](https://github.com/Twigpine/openclaude/issues/1925), [#2126](https://github.com/Twigpine/openclaude/issues/2126): проблемы провайдера NVIDIA NIM (потоковые рассуждения, неподдерживаемый параметр tool-stream, использование и цены, запасная модель по умолчанию, лимит окна контекста).

## В Работе

Собственное ядро KernelSU Next для Moto G8 Play (MT6771). Дерево уже собирает полный `zImage-dtb`; открытая проблема: проверить загрузку на устройстве.

## Стек

Shell (sh/bash), Python, Kotlin, C и Kbuild. Termux, KernelSU Next, Zygisk Next, Vector, Frida, jadx, apktool, Gradle.

В работе я использую ассистентов программирования на основе LLM (Claude Code, Gemini CLI, Antigravity CLI).

## Контакты

Эл. почта: opassocatutors@gmail.com

Telegram или Discord: **@opassoca**
