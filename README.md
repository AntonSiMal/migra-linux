# Migra Linux

Guía interactiva en un solo archivo HTML5 para pasar de **Windows** o **macOS** a **Linux** de forma segura y sin complicaciones técnicas.

## Qué incluye

- **Asistente por hardware y uso:** recomienda distribuciones según tu memoria RAM, GPU, experiencia previa y preferencias (incluyendo opciones inspiradas en macOS y Windows 11, y referencias de *Ventanilla de Linux* por Sec2john).
- **Explorador y equivalentes de apps:** comparativa clara entre herramientas de Windows/macOS y sus equivalentes nativos, web o con Wine (priorizando **Brave**, **JoPDF** para edición de PDF, **PdfCraft / ArtCraft** para visualización, **OnlyOffice**, **LocalSend**, **KDE Connect**, **WhatsApp**, **Proton VPN**, **Intel/AMD**, **HP/Dell/Lenovo** y más).
- **Generador inteligente de script (`.sh`):**
  - Compatible con múltiples familias (**Debian/Ubuntu, Fedora, Arch, openSUSE, FreeBSD, Alpine, Void, Gentoo, NixOS**, entre otras).
  - **Perfil `Básicos (Principiante)`** pensado para que el cambio se sienta transparente desde el día uno (OnlyOffice, JoPDF, PdfCraft, Brave, WhatsApp Web, LocalSend, KDE Connect, Android/iPhone por USB, VLC + códecs, fuentes de Windows, impresoras + HP HPLIP, microcódigo Intel/AMD, Wine y Timeshift).
  - **Perfiles de rendimiento:** preset **8 GB RAM** con **ZRAM + EarlyOOM**, modo **disco mecánico (HDD)** con `preload` y `BFQ`, y soporte opcional para **FlyTux Linux Optimizer** (Debian/Ubuntu).
  - **Dependencias y complementos automáticos:** instala `git`, `curl`, `FUSE`, `dkms`/headers, **VirtualBox Extension Pack**, `v4l2loopback` para OBS, `winetricks`/Vulkan, `gamemode`/`mangohud`, `ffmpeg`, **GitHub Copilot** en VS Code y `usbmuxd`/`adb`/`scrcpy` para iPhone y Android.
  - **Apps predeterminadas y sin duplicados:** configura `xdg-mime`/`xdg-settings` y evita instalar herramientas repetidas en la misma categoría (navegador, oficina, visor PDF, VPN, WhatsApp, reproductor de video, contraseñas y notas).
- **Respaldo previo y restauración multi-SO:** scripts para **Windows (`.ps1`)**, **macOS (`.sh`)** y **Linux (`.sh`)** con detección de carpetas en la nube (**OneDrive, Google Drive e iCloud**), además de un script seguro de **restauración en el nuevo Linux**.
- **Guía de USB arrancable con Ventoy:** pasos seguros para probar varias ISOs en una sola memoria antes de instalar.
- **Guardado automático local:** conserva tu progreso, respuestas y selección de apps en el navegador (`localStorage`).

## Cómo usarla

1. Abre la web publicada en GitHub Pages (o abre `index.html` directamente en tu navegador).
2. Completa el asistente o ve directo a **Terminal** y **Checklist**.
3. Ejecuta primero el script de respaldo previo antes de modificar tu equipo.

## Privacidad y notas honestas

- El progreso del usuario se guarda de forma local en su navegador mediante `localStorage`.
- La página incluye un contador externo de visitas (`contador.websiteout.com`).
- Revisa siempre cualquier script antes de ejecutarlo con permisos de administrador (`sudo`).

## Contribuciones

¿Encontraste un enlace caído, un paquete desactualizado o quieres sugerir una mejora? Abre un *Issue* o envía un *Pull Request*.

## Licencia

Distribuido bajo licencia **MIT**.
