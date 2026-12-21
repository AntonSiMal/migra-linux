<div align="center">

# 🐧 Migra Linux

**Tu guía interactiva todo en uno para migrar de Windows o macOS a Linux sin complicaciones.**

Un único archivo HTML5 autónomo — **sin servidor, sin anuncios, sin instalación y con soporte offline** — que te recomienda la distribución ideal para tu equipo, traduce tus programas a alternativas nativas, genera scripts `.sh` listos para ejecutar y te acompaña paso a paso en la instalación.

<p><strong>🌐 Sitio en vivo:</strong> <a href="https://antonsimal.github.io/migra-linux/">https://antonsimal.github.io/migra-linux/</a></p>

<p> <a href="https://antonsimal.github.io/migra-linux/"> <img src="https://img.shields.io/badge/Demo_en_vivo-GitHub_Pages-0A84FF?style=for-the-badge&logo=githubpages&logoColor=white" alt="Demo en vivo" /> </a> <a href="https://github.com/AntonSiMal/migra-linux"> <img src="https://img.shields.io/badge/Versi%C3%B3n-v3.0\_%C2%B7_Gu%C3%ADa_2026-30D158?style=for-the-badge" alt="Versión v3.0" /> </a> <img src="https://img.shields.io/badge/HTML5\_%C2%B7_CSS3\_%C2%B7_JS-1_archivo_aut%C3%B3nomo-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5 autónomo" /> </p>

<p> <img src="https://img.shields.io/badge/Sistemas-29_distros-6E56CF?style=flat-square" alt="29 sistemas" /> <img src="https://img.shields.io/badge/ArtCraft-17_apps_Rust-FF6B35?style=flat-square" alt="17 apps ArtCraft" /> <img src="https://img.shields.io/badge/Terminal-11_familias\_%C2%B7_11_presets-2EA043?style=flat-square" alt="11 familias y 11 presets" /> <img src="https://img.shields.io/badge/Temas-4_modos-8B5CF6?style=flat-square" alt="4 temas" /> <img src="https://img.shields.io/badge/Anuncios-0-success?style=flat-square" alt="Sin anuncios" /> <img src="https://img.shields.io/badge/Revisi%C3%B3n-dic.\_2026-0969DA?style=flat-square" alt="Revisión dic. 2026" /> </p>

<p> <a href="#-inicio-rápido">Inicio rápido</a> · <a href="#-por-qué-migra-linux">Características</a> · <a href="#-los-5-módulos-del-dock">Los 5 módulos</a> · <a href="#-catálogo-interactivo">Sistemas (29)</a> · <a href="#-generador-de-terminal">Terminal y scripts</a> · <a href="#-ecosistema-antonsimal">Ecosistema</a> · <a href="#-contribuir">Contribuir</a> </p>

</div>

---

## ✨ ¿Por qué Migra Linux?

Elegir tu primera distribución Linux suele terminar en horas de foros contradictorios. **Migra Linux** concentra todo el recorrido —desde detectar tu hardware hasta tu primer script de instalación y respaldo— en una interfaz limpia con **4 apariencias** (`☀️ Híbrido`, `🌙 Oscuro`, `🍎 macOS`, `🪟 Windows`).

| Qué resuelve | Cómo lo hace |
| :--- | :--- |
| **No sé qué distro elegir** | Asistente guiado con detección automática de tu PC (OS, RAM, CPU, GPU) o modo manual de 4 pasos, más filtros de *arquitectura*, *disco*, *prioridad ×2* y *descarte (No-Go)*. |
| **¿Qué pasará con mis programas?** | Buscador integrado de **AlternativeTo**, semáforo de compatibilidad por categorías y catálogo nativo de **17 apps ArtCraft** en Rust. |
| **Me da miedo la terminal** | Generador visual de scripts `.sh` y comandos *one-liner* para **11 familias de sistemas** con **11 perfiles rápidos** y modo *dry-run* de simulación. |
| **¿Cómo respaldo e instalo sin perder datos?** | Checklist interactivo, guía de **Ventoy**, **calculadora de doble arranque**, scripts de respaldo/restauración multi-SO y soluciones a fallos frecuentes (BIOS, Secure Boot, BitLocker, Wi-Fi). |
| **¿Cómo se mantiene al día?** | Actualizador en vivo desde el propio navegador mediante APIs públicas HTTPS (`endoflife.date` y GitHub API) con caché local de 24 h y respaldo offline. |

---

## 🧭 Los 5 módulos del dock

La aplicación se organiza en una barra flotante de **5 vistas principales**, más modales de acceso rápido (*Glosario*, *Reportar / Sugerir app*, *Abrir terminal* y *Actualización en vivo*):

<table> <tr> <td width="50%" valign="top"> <h3>1. 🪄 Asistente</h3> <ul> <li><strong>Inicio dual:</strong> <em>Esta misma PC</em> (lectura de hardware mediante APIs del navegador) o <em>Otra PC (4 pasos)</em> con flujo en cascada y avance automático.</li> <li><strong>Afinidad inteligente:</strong> panel avanzado con filtro de <em>Procesador</em>, <em>Espacio libre en disco</em>, botón <code>★ Priorizar este paso</code> y filtros de descarte (<em>No-Go</em>).</li> <li><strong>Portátil y compartible:</strong> guardado automático en <code>localStorage</code>, enlace compartible por hash en la URL y vista imprimible / PDF.</li> <li><strong>Video en ventana flotante:</strong> botón <code>▶ Ver video en ventana</code> en el sistema recomendado con el episodio correspondiente de <em>Ventanilla de Linux</em> (Sec2john) y respaldo a la playlist completa.</li> </ul> </td> <td width="50%" valign="top"> <h3>2. 🗂️ Explorar</h3> <ul> <li>Filtros por categoría y ordenación (<em>Recomendadas</em>, <em>Menor RAM</em>, <em>Nombre A–Z</em>).</li> <li><strong>Comparador lado a lado</strong> de hasta 3 sistemas simultáneos.</li> <li>Vistas previas visuales de escritorios (<em>Cinnamon, Xfce, GNOME, KDE Plasma, LXQt, COSMIC</em>) y niveles de referencia (4 / 8 / 16 / 32 GB RAM).</li> <li>Acceso directo a la lista <a href="https://www.youtube.com/playlist?list=PLyfzzO76ddn1D7-EKbKUO2IU2h8c9f3wg">Ventanilla de Linux</a> (Sec2john).</li> </ul> </td> </tr> <tr> <td width="50%" valign="top"> <h3>3. 🔄 Equivalentes</h3> <ul> <li>Buscador directo a <strong>AlternativeTo</strong> con accesos rápidos.</li> <li>Tabla de descargas oficiales (incluyendo <strong>Brave</strong> priorizado sobre Chrome, <strong>JoPDF</strong> para editar PDF y <strong>PdfCraft</strong> para visualizar).</li> <li><strong>Semáforo de compatibilidad</strong> filtrable por <em>Grandes marcas</em>, <em>Nativo / Oficial</em>, <em>Oficina</em>, <em>Diseño e ingeniería</em> y <em>Juegos</em>.</li> <li>Catálogo completo de las <strong>17 apps ArtCraft</strong>.</li> </ul> </td> <td width="50%" valign="top"> <h3>4. ⌨️ Terminal</h3> <ul> <li>Generador de scripts <code>.sh</code> y comandos listos para copiar o descargar.</li> <li>Cadena de prioridad automática: <strong><code>1. Flatpak → 2. .deb / nativo → 3. .tar.gz → 4. AppImage</code></strong>.</li> <li><strong>Bloqueo inteligente de IA (Ollama)</strong> según tu RAM/VRAM (<code>llama3.2:1b</code> / <code>3b</code> / <code>llama3.1:8b</code> / <code>qwen2.5:14b</code> / <code>32b</code>).</li> <li>Traductor de comandos <em>Windows / macOS → Linux</em> y resolvedor automático de dependencias.</li> </ul> </td> </tr> <tr> <td colspan="2" valign="top"> <h3>5. ✅ Pasos</h3> <ul> <li><strong>Lista de verificación interactiva</strong> y guía paso a paso de USB multiboot con <a href="https://www.ventoy.net/">Ventoy</a>.</li> <li><strong>Calculadora de doble arranque</strong> para repartir espacio sin sorpresas.</li> <li><strong>Scripts de respaldo y restauración:</strong> <code>Windows (.ps1)</code>, <code>macOS (.sh)</code>, <code>Linux (.sh)</code> y <code>Restaurar en Linux (.sh)</code> con detección de carpetas en la nube (OneDrive, Google Drive, iCloud).</li> <li>Acordeones de solución de problemas (<em>USB no aparece</em>, <em>BitLocker / Secure Boot</em>, <em>Wi-Fi / Bluetooth en Live USB</em>, <em>volver a Windows</em>), tabla de atajos de teclado, primeros 10 minutos, notas de seguridad (cifrado LUKS / antivirus) y accesibilidad.</li> </ul> </td> </tr> </table>

---

## 📦 Catálogo interactivo

Haz clic en cada bloque para desplegar el contenido completo incluido en **v3.0 · Guía 2026**:

<details> <summary><b>🖥️ Los 29 sistemas y distribuciones incluidos</b> <i>(clic para desplegar)</i></summary>

<br />

| Grupo | Sistemas incluidos |
| :--- | :--- |
| **Transición amigable (Windows / macOS)** | Linux Mint Cinnamon · Zorin OS · AnduinOS · elementary OS · Ubuntu Budgie · pearOS NiceC0re · Deepin 25.3 · FydeOS |
| **Equipos modestos y ultraligeros** | Linux Mint Xfce · Lubuntu · Q4OS (Trinity) · Puppy Linux |
| **Uso general, educativo y productividad** | Ubuntu LTS · Edubuntu · Escuelas Linux · Endless OS · Kubuntu 26.10 · KDE neon · openSUSE · VailuxOS |
| **Gaming, creación y desarrollo** | Pop!\_OS · Bazzite · Nobara Project · Ubuntu Studio · EndeavourOS · Parrot OS |
| **Alternativas independientes y Unix** | FreeBSD 15.2-RELEASE · LiberNT · XNULinux |

</details>

<details> <summary><b>🎨 Las 17 apps nativas en Rust de ArtCraft</b> <i>(clic para desplegar)</i></summary>

<br />

Integración directa con <a href="https://getartcraft.com/apps">getartcraft.com/apps</a>:

* **Imagen y diseño:** `PhotoCraft` · `VectorCraft` · `LightCraft` · `DesignCraft` · `FigCraft`
* **Video, animación y audio:** `FilmCraft` · `EffectCraft` · `AniCraft` · `SoundCraft`
* **Documentos y oficina:** `PdfCraft` *(visualización PDF)* · `WordCraft` · `DeckCraft` · `GridCraft`
* **3D, CAD y utilidades:** `CADCraft` · `TextureCraft` · `MaterialCraft` · `Craft Anything`

</details>

<details id="-generador-de-terminal"> <summary><b>⚙️ Generador de terminal: 11 familias, 11 perfiles y extras opcionales</b> <i>(clic para desplegar)</i></summary>

<br />

* **11 familias soportadas:** `deb`, `rpm`, `arch`, `suse`, `freebsd`, `xnulinux`, `libernt`, `alpine`, `void`, `gentoo`, `nixos`.
* **11 perfiles rápidos (presets):** `Básicos` · `8 GB RAM` · `Diseño + ArtCraft` · `Ingeniería + Estadística` · `Programación` · `Gaming` · `Oficina` · `Escuela / Docentes` · `Redes / Ciberseguridad` · `IA / Datos` · `Creador / Streamer`.
* **Opciones extra activables:** `Edubuntu`, `Dolby-Atmos-Linux`, `macOS Tahoe Installer`, cortafuegos `UFW`, `FlyTux`, `TLP`, `ZRAM + EarlyOOM`, `fstrim`, `HDD preload + BFQ`, modo simulación `dry-run`, aplicaciones predeterminadas y filtro de solo fuentes oficiales.

</details>

<details> <summary><b>🔄 Actualización en vivo (100 % HTML5, sin backend)</b> <i>(clic para desplegar)</i></summary>

<br />

Desde el modal **Actualización en vivo**, la guía consulta fuentes públicas HTTPS para verificar versiones recientes y guarda el resultado en `localStorage` por 24 horas (con respaldo offline automático si no hay conexión):

* **endoflife.date:** `ubuntu`, `linuxmint`, `freebsd`.
* **GitHub API:** `ublue-os/bazzite`, `LiberNT/LiberNT`, `AFK-surf/xnulinux`, `pbatard/rufus`, `AntonSiMal/Them-macOS-Installer-for-Linux`, `AntonSiMal/Dolby-Atmos-Linux`.
* **Fuente personalizada opcional:** admite una URL JSON HTTPS propia para mantener listas externas al día.

</details>

---

## 🚀 Inicio rápido

### Opción 1 — Usar en línea

Abre la versión publicada en GitHub Pages: 👉 **<https://antonsimal.github.io/migra-linux/>**

### Opción 2 — Usar localmente (offline)

```bash
git clone https://github.com/AntonSiMal/migra-linux.git
cd migra-linux
```

Después abre `index.html` directamente en cualquier navegador moderno. No requiere Node.js, Python, Docker ni servidores locales.

### Publicar en GitHub Pages (si haces un fork)

1. Asegúrate de que el archivo principal HTML se llame **`index.html`** en la raíz del repositorio.
2. En **Settings → Pages**, selecciona la rama `main` y la carpeta `/ (root)`.
3. `index.html` ya incluye `PROJECT_REPO_URL` configurado hacia este repositorio (si haces un fork, actualiza la constante para apuntar a tus propios Issues):

   ```js
   const PROJECT_REPO_URL = 'https://github.com/AntonSiMal/migra-linux';
   ```

---

## 🌐 Ecosistema AntonSiMal

Proyectos complementarios enlazados dentro de **Migra Linux**:

| Proyecto | Qué aporta |
| :--- | :--- |
| **[Select-PC](https://antonsimal.github.io/Select-PC/)** | Guía interactiva para elegir tu próxima laptop según uso y presupuesto. |
| **[Them-macOS-Installer-for-Linux](https://github.com/AntonSiMal/Them-macOS-Installer-for-Linux)** | Instalador modular para llevar una estética tipo macOS a tu escritorio Linux. |
| **[Dolby-Atmos-Linux](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FAntonSiMal%2FDolby-Atmos-Linux)** | Perfiles y configuración de audio envolvente en Linux. |
| **[Flytux-Linux-Optimizer](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FAntonSiMal%2FFlytux-Linux-Optimizer)** | Herramienta de optimización del rendimiento en Linux. |

---

## 🙏 Inspiraciones y créditos

Este proyecto toma ideas de diseño y flujos abiertos de la comunidad:

* [distrochooser](https://github.com/distrochooser/distrochooser) — ponderación de preguntas y filtros de exclusión.
* [distro-match](https://github.com/balaianu/distro-match) — arquitectura modular y filtros de hardware.
* [LinuxChooser](https://github.com/TheMorpheus407/LinuxChooser) — ranking en vivo y guía de escritorios.
* [ArtCraft](https://getartcraft.com/apps) · [AlternativeTo](https://www.google.com/search?q=https%3A%2F%2Falternativeto.net%2Fplatform%2Flinux%2F) · [Ventoy](https://www.google.com/search?q=https%3A%2F%2Fwww.ventoy.net%2F)
* [Ventanilla de Linux](https://www.youtube.com/playlist?list=PLyfzzO76ddn1D7-EKbKUO2IU2h8c9f3wg) *(Sec2john)*

---

## 🤝 Contribuir

¿Encontraste una distribución nueva, una versión actualizada o una alternativa mejor para alguna app?

* Abre un **[Issue](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FAntonSiMal%2Fmigra-linux%2Fissues)** para sugerir software, reportar enlaces rotos o proponer mejoras.
* Envía un **Pull Request** directo sobre `index.html` manteniendo el principio de **un solo archivo autónomo sin dependencias obligatorias**.

<div align="center">

<sub>Hecho para que dar el salto a Linux sea claro, rápido y sin miedo.</sub>

</div>
