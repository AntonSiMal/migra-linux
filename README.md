<div align="center">

# 🐧 Migra Linux

### **Da el salto de Windows o macOS a Linux sin miedo, sin perder archivos y en un solo lugar.**

[[https://img.shields.io/badge/🚀_Abrir_Guía_Interactiva-GitHub_Pages-E95420?style=for-the-badge]](https://antonsimal.github.io/migra-linux/)
[[https://img.shields.io/badge/Licencia-MIT-blue?style=for-the-badge]](https://github.com/AntonSiMal/migra-linux/blob/main/LICENSE)
[[https://img.shields.io/badge/HTML5-Un_solo_archivo-success?style=for-the-badge]](https://github.com/AntonSiMal/migra-linux)
[[https://img.shields.io/badge/Idioma-Español-orange?style=for-the-badge]](https://github.com/AntonSiMal/migra-linux)

[[https://img.shields.io/github/stars/AntonSiMal/migra-linux?style=flat-square&label=Estrellas]](https://github.com/AntonSiMal/migra-linux/stargazers)
[[https://img.shields.io/github/issues/AntonSiMal/migra-linux?style=flat-square&label=Issues]](https://github.com/AntonSiMal/migra-linux/issues)
[[https://img.shields.io/github/last-commit/AntonSiMal/migra-linux?style=flat-square&label=Actualizado]](https://github.com/AntonSiMal/migra-linux/commits/main)

**[Explorar funciones](#-qué-hace-esta-guía)** · **[Cómo usarla](#-cómo-empezar-en-4-pasos)** · **[Perfiles del script](#-perfiles-listos-para-usar)** · **[Reportar un problema](https://github.com/AntonSiMal/migra-linux/issues)**

</div>

---

## ✨ ¿Qué hace esta guía?

**Migra Linux** es una aplicación web interactiva pensada para que cualquier persona —incluso si nunca ha tocado una terminal— pueda elegir su primer Linux, respaldar su equipo actual y dejar sus programas listos desde el primer día.

| Módulo | Qué resuelve |
| :--- | :--- |
| 🧭 **Asistente inteligente** | Recomienda distros según tu **RAM, GPU, uso y experiencia**, incluyendo opciones estilo **macOS** y **Windows 11**. |
| 🗂️ **Catálogo y equivalentes** | Compara apps de Windows/macOS con sus equivalentes nativos, web o con Wine (**Brave, JoPDF, PdfCraft, OnlyOffice, WhatsApp, Proton VPN, Intel/AMD, HP/Dell/Lenovo** y más). |
| ⚡ **Generador de script (`.sh`)** | Arma tu instalador para **11 familias** (Debian/Ubuntu, Fedora, Arch, openSUSE, FreeBSD, Alpine, Void, Gentoo, NixOS y más). |
| 💾 **Respaldo y restauración** | Genera scripts para **Windows (`.ps1`)**, **macOS (`.sh`)** y **Linux (`.sh`)** detectando **OneDrive / Google Drive / iCloud**, más **`restaurar-en-linux.sh`**. |
| 🔌 **USB arrancable con Ventoy** | Guía paso a paso para meter varias ISOs en una sola memoria y probarlas en modo *Live* antes de instalar. |
| 🧠 **Progreso automático** | Guarda tu avance, respuestas, apps elegidas y configuración en tu navegador (`localStorage`). |

---

## 🚀 Cómo empezar en 4 pasos

1. **Abre la guía:** entra a **[antonsimal.github.io/migra-linux](https://antonsimal.github.io/migra-linux/)** desde cualquier navegador.
2. **Responde el asistente:** descubre qué distribución se adapta mejor a tu computadora.
3. **Respalda antes de cambiar nada:** descarga el script de tu sistema actual (**Windows, macOS o Linux**) y revisa el reporte de archivos en la nube.
4. **Crea tu USB y ejecuta tu script:** prueba Linux en vivo con **Ventoy**, instala y corre tu script personalizado para dejar todo listo.

---

## 🧩 Perfiles listos para usar

<details>
<summary><b>🏠 Básicos (Principiante) — “como si no hubieras migrado”</b></summary>
<br>

Incluye **Brave** (priorizado), **OnlyOffice** (interfaz familiar tipo Microsoft Office), **JoPDF** (edición de PDF), **PdfCraft / ArtCraft** (solo visualizar), **WhatsApp Web**, **LocalSend**, **KDE Connect**, **iPhone/iPad por USB** (`usbmuxd` + `iFuse`), **Android por USB** (`ADB` + `MTP` + `scrcpy`), **VLC + códecs**, **PeaZip**, **Flameshot**, **CopyQ** (`Win + V`), tipografías de Windows, **impresoras + HP HPLIP**, microcódigo **Intel/AMD**, **Wine** (`i386` + `winetricks` + Vulkan) y **Timeshift**.

</details>

<details>
<summary><b>🪶 8 GB RAM (Ligero + ZRAM) y soporte para HDD</b></summary>
<br>

- **ZRAM + EarlyOOM:** comprime memoria en RAM antes de ralentizar el sistema.
- **Modo disco mecánico (HDD):** activa **`preload`**, regla `udev` con planificador **`BFQ`** y ajusta `swappiness` (desactivando `fstrim` automáticamente).
- **FlyTux Linux Optimizer (opcional):** integración para Debian/Ubuntu con análisis seguro `--score` y script de reversión `FlyTuxRevert.sh`.

</details>

<details>
<summary><b>⚙️ Dependencias, complementos y apps predeterminadas automáticas</b></summary>
<br>

- Instala utilidades base según lo que elijas: **`git`**, **`curl`/`wget`**, **`libfuse2t64`**, **`dkms`/headers**.
- **VirtualBox:** añade `virtualbox-ext-pack`, `guest-additions-iso` y tu usuario a `vboxusers`.
- **OBS Studio:** `v4l2loopback-dkms` para cámara virtual.
- **Gaming:** `gamemode`, `mangohud` y herramientas Vulkan.
- **VS Code:** instala automáticamente **GitHub Copilot** y **GitHub Copilot Chat** (nativo o Flatpak).
- **Sin duplicados + predeterminadas:** permite elegir solo una app principal por categoría (navegador, oficina, visor PDF, VPN, WhatsApp, reproductor de video, contraseñas y notas) y las configura vía `xdg-mime` / `xdg-settings`.

</details>

<details>
<summary><b>🔗 Proyectos relacionados de AntonSiMal</b></summary>
<br>

- [Select-PC](https://antonsimal.github.io/Select-PC/) — Ayuda rápida para conocer las piezas de tu PC.
- [Flytux-Linux-Optimizer](https://github.com/AntonSiMal/Flytux-Linux-Optimizer) — Optimización cognitiva y reversible para Debian/Ubuntu.
- [Dolby-Atmos-Linux](https://github.com/AntonSiMal/Dolby-Atmos-Linux) — Audio envolvente con Easy Effects y PipeWire.
- [Them-macOS-Installer-for-Linux](https://github.com/AntonSiMal/Them-macOS-Installer-for-Linux) — Apariencia estilo macOS Tahoe para Linux.

</details>

---

## 🔒 Privacidad y recomendaciones

- **Progreso local:** tus respuestas, checklist y selección de apps se guardan únicamente en tu navegador (`localStorage`).
- **Contador de visitas:** la página integra un contador externo (`contador.websiteout.com`).
- **Buenas prácticas:** revisa siempre el contenido de cualquier script antes de ejecutarlo con `sudo`.

---

## 🤝 ¿Quieres contribuir?

¡Toda ayuda es bienvenida!

- [🐞 Reportar un error o enlace roto](https://github.com/AntonSiMal/migra-linux/issues/new)
- [💡 Sugerir una app o mejora](https://github.com/AntonSiMal/migra-linux/issues/new)
- **Pull Requests:** si agregas una distro, app o ajuste, indica de qué familia es compatible y su enlace oficial.

---

<div align="center">

**Si esta guía te ahorró tiempo o te ayudó a dar el salto, déjale una ⭐ en GitHub.**

Distribuido bajo licencia **MIT**.

</div>
