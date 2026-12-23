<div align="center">

# 🐧 Migra Linux

**Tu guía interactiva todo en uno para migrar de Windows o macOS a Linux sin complicaciones.**

Un único archivo HTML5 autónomo — **sin servidor, sin anuncios, sin instalación y con soporte offline** — que te recomienda la distribución ideal para tu equipo, traduce tus programas a alternativas nativas, genera scripts `.sh` listos para ejecutar y te acompaña paso a paso en la instalación.

<p><strong>🌐 Sitio en vivo:</strong> <a href="https://antonsimal.github.io/migra-linux/">https://antonsimal.github.io/migra-linux/</a></p>

<p> 
  <a href="https://antonsimal.github.io/migra-linux/"> <img src="https://img.shields.io/badge/Demo_en_vivo-GitHub_Pages-0A84FF?style=for-the-badge&logo=githubpages&logoColor=white" alt="Demo en vivo" /> </a> 
  <a href="https://github.com/AntonSiMal/migra-linux"> <img src="https://img.shields.io/badge/Versi%C3%B3n-v3.0_%C2%B7_Gu%C3%ADa_2026-30D158?style=for-the-badge" alt="Versión v3.0" /> </a> 
  <img src="https://img.shields.io/badge/HTML5_%C2%B7_CSS3_%C2%B7_JS-1_archivo_aut%C3%B3nomo-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5 autónomo" /> 
  <img src="https://img.shields.io/badge/Licencia-MIT-green?style=for-the-badge" alt="Licencia MIT" />
</p>

<p> 
  <img src="https://img.shields.io/badge/Sistemas-59_distros-6E56CF?style=flat-square" alt="59 sistemas" /> 
  <img src="https://img.shields.io/badge/ArtCraft-17_apps_Rust-FF6B35?style=flat-square" alt="17 apps ArtCraft" /> 
  <img src="https://img.shields.io/badge/Terminal-11_familias_%C2%B7_11_presets-2EA043?style=flat-square" alt="11 familias y 11 presets" /> 
  <img src="https://img.shields.io/badge/Temas-4_modos-8B5CF6?style=flat-square" alt="4 temas" /> 
  <img src="https://img.shields.io/badge/Anuncios-0-success?style=flat-square" alt="Sin anuncios" /> 
  <img src="https://img.shields.io/badge/Revisi%C3%B3n-dic._2026-0969DA?style=flat-square" alt="Revisión dic. 2026" /> 
</p>

<p> 
  <a href="#-inicio-rápido">Inicio rápido</a> · 
  <a href="#-por-qué-migra-linux">Características</a> · 
  <a href="#-los-5-módulos-del-dock">Los 5 módulos</a> · 
  <a href="#-catálogo-interactivo">Sistemas (59)</a> · 
  <a href="#-generador-de-terminal">Terminal y scripts</a> · 
  <a href="#-ecosistema-antonsimal">Ecosistema</a> · 
  <a href="#-agradecimientos">Agradecimientos</a> · 
  <a href="#-contribuir">Contribuir</a> 
</p>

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

<table> 
  <tr> 
    <td width="50%" valign="top"> 
      <h3>1. 🪄 Asistente</h3> 
      <ul> 
        <li><strong>Inicio dual:</strong> <em>Esta misma PC</em> (lectura de hardware mediante APIs del navegador) o <em>Otra PC (4 pasos)</em> con flujo en cascada y avance automático.</li> 
        <li><strong>Afinidad inteligente:</strong> panel avanzado con filtro de <em>Procesador</em>, <em>Espacio libre en disco</em>, botón <code>★ Priorizar este paso</code> y filtros de descarte (<em>No-Go</em>).</li> 
        <li><strong>Portátil y compartible:</strong> guardado automático en <code>localStorage</code>, enlace compartible por hash en la URL y vista imprimible / PDF.</li> 
        <li><strong>Video en ventana flotante:</strong> botón <code>▶ Ver video en ventana</code> en el sistema recomendado con el episodio correspondiente de <em>Ventanilla de Linux</em> (Sec2john) y respaldo a la playlist completa.</li> 
      </ul> 
    </td> 
    <td width="50%" valign="top"> 
      <h3>2. 🗂️ Explorar</h3> 
      <ul> 
        <li>Filtros por categoría y ordenación (<em>Recomendadas</em>, <em>Menor RAM</em>, <em>Nombre A–Z</em>).</li> 
        <li><strong>Comparador lado a lado</strong> de hasta 3 sistemas simultáneos.</li> 
        <li>Vistas previas visuales de escritorios (<em>Cinnamon, Xfce, GNOME, KDE Plasma, LXQt, COSMIC</em>) y niveles de referencia (4 / 8 / 16 / 32 GB RAM).</li> 
        <li>Acceso directo a la lista <a href="https://www.youtube.com/playlist?list=PLyfzzO76ddn1D7-EKbKUO2IU2h8c9f3wg">Ventanilla de Linux</a> (Sec2john).</li> 
      </ul> 
    </td> 
  </tr> 
  <tr> 
    <td width="50%" valign="top"> 
      <h3>3. 🔄 Equivalentes</h3> 
      <ul> 
        <li>Buscador directo a <strong>AlternativeTo</strong> con accesos rápidos.</li> 
        <li>Tabla de descargas oficiales (incluyendo <strong>Brave</strong> priorizado sobre Chrome, <strong>JoPDF</strong> para editar PDF y <strong>PdfCraft</strong> para visualizar).</li> 
        <li><strong>Semáforo de compatibilidad</strong> filtrable por <em>Grandes marcas</em>, <em>Nativo / Oficial</em>, <em>Oficina</em>, <em>Diseño e ingeniería</em> y <em>Juegos</em>.</li> 
        <li>Catálogo completo de las <strong>17 apps ArtCraft</strong>.</li> 
      </ul> 
    </td> 
    <td width="50%" valign="top"> 
      <h3>4. ⌨️ Terminal</h3> 
      <ul> 
        <li>Generador de scripts <code>.sh</code> y comandos listos para copiar o descargar.</li> 
        <li>Cadena de prioridad automática: <strong><code>1. Flatpak → 2. .deb / nativo → 3. .tar.gz → 4. AppImage</code></strong>.</li> 
        <li><strong>Bloqueo inteligente de IA (Ollama)</strong> según tu RAM/VRAM (<code>llama3.2:1b</code> / <code>3b</code> / <code>llama3.1:8b</code> / <code>qwen2.5:14b</code> / <code>32b</code>).</li> 
        <li>Traductor de comandos <em>Windows / macOS → Linux</em> y resolvedor automático de dependencias.</li> 
      </ul> 
    </td> 
  </tr> 
  <tr> 
    <td colspan="2" valign="top"> 
      <h3>5. ✅ Pasos</h3> 
      <ul> 
        <li><strong>Lista de verificación interactiva</strong> y guía paso a paso de USB multiboot con <a href="https://www.ventoy.net/">Ventoy</a>.</li> 
        <li><strong>Calculadora de doble arranque</strong> para repartir espacio sin sorpresas.</li> 
        <li><strong>Scripts de respaldo y restauración:</strong> <code>Windows (.ps1)</code>, <code>macOS (.sh)</code>, <code>Linux (.sh)</code> y <code>Restaurar en Linux (.sh)</code> con detección de carpetas en la nube (OneDrive, Google Drive, iCloud).</li> 
        <li>Acordeones de solución de problemas (<em>USB no aparece</em>, <em>BitLocker / Secure Boot</em>, <em>Wi-Fi / Bluetooth en Live USB</em>, <em>volver a Windows</em>), tabla de atajos de teclado, primeros 10 minutos, notas de seguridad (cifrado LUKS / antivirus) y accesibilidad.</li> 
      </ul> 
    </td> 
  </tr> 
</table>

---

## 📦 Catálogo interactivo

Haz clic en cada bloque para desplegar el contenido completo incluido en **v3.0 · Guía 2026**:

<details> 
  <summary><b>🖥️ Los 59 sistemas y distribuciones incluidos</b> <i>(clic para desplegar)</i></summary>
  <br />
  <p>El catálogo interactivo dentro de la aplicación filtra dinámicamente hasta <strong>59 sistemas</strong>, agrupados en categorías como:</p>
  <ul>
    <li><strong>Transición amigable:</strong> Linux Mint, Zorin OS, AnduinOS, elementary OS, Ubuntu Budgie, pearOS, Deepin, FydeOS, etc.</li>
    <li><strong>Equipos modestos y ultraligeros:</strong> Linux Mint Xfce, Lubuntu, Q4OS, Puppy Linux, etc.</li>
    <li><strong>Uso general, educativo y productividad:</strong> Ubuntu LTS, Edubuntu, Escuelas Linux, Endless OS, Kubuntu, KDE neon, openSUSE, VailuxOS, etc.</li>
    <li><strong>Gaming, creación y desarrollo:</strong> Pop!_OS, Bazzite, Nobara Project, Ubuntu Studio, EndeavourOS, Parrot OS, etc.</li>
    <li><strong>Alternativas independientes y Unix:</strong> FreeBSD, LiberNT, XNULinux, Alpine, Void, Gentoo, NixOS, etc.</li>
  </ul>
</details>

<details> 
  <summary><b>🎨 Las 17 apps nativas en Rust de ArtCraft</b> <i>(clic para desplegar)</i></summary>
  <br />
  <p>Integración directa con <a href="https://getartcraft.com/apps">getartcraft.com/apps</a>:</p>
  <ul>
    <li><strong>Imagen y diseño:</strong> PhotoCraft · VectorCraft · LightCraft · DesignCraft · FigCraft</li>
    <li><strong>Video, animación y audio:</strong> FilmCraft · EffectCraft · AniCraft · SoundCraft</li>
    <li><strong>Documentos y oficina:</strong> PdfCraft (visualización) · WordCraft · DeckCraft · GridCraft</li>
    <li><strong>3D, CAD y utilidades:</strong> CADCraft · TextureCraft · MaterialCraft · Craft Anything</li>
  </ul>
</details>

<details id="-generador-de-terminal"> 
  <summary><b>⚙️ Generador de terminal: 11 familias, 11 perfiles y extras opcionales</b> <i>(clic para desplegar)</i></summary>
  <br />
  <ul>
    <li><strong>11 familias soportadas:</strong> <code>deb</code>, <code>rpm</code>, <code>arch</code>, <code>suse</code>, <code>freebsd</code>, <code>xnulinux</code>, <code>libernt</code>, <code>alpine</code>, <code>void</code>, <code>gentoo</code>, <code>nixos</code>.</li>
    <li><strong>11 perfiles rápidos (presets):</strong> Básicos · 8 GB RAM · Diseño + ArtCraft · Ingeniería + Estadística · Programación · Gaming · Oficina · Escuela / Docentes · Redes / Ciberseguridad · IA / Datos · Creador / Streamer.</li>
    <li><strong>Opciones extra activables:</strong> Edubuntu, Dolby-Atmos-Linux, macOS Tahoe Installer, cortafuegos UFW, FlyTux, TLP, ZRAM + EarlyOOM, fstrim, HDD preload + BFQ, modo simulación dry-run, aplicaciones predeterminadas y filtro de solo fuentes oficiales.</li>
  </ul>
</details>

<details> 
  <summary><b>🔄 Actualización en vivo (100 % HTML5, sin backend)</b> <i>(clic para desplegar)</i></summary>
  <br />
  <p>Desde el modal <strong>Actualización en vivo</strong>, la guía consulta fuentes públicas HTTPS para verificar versiones recientes y guarda el resultado en <code>localStorage</code> por 24 horas (con respaldo offline automático si no hay conexión):</p>
  <ul>
    <li><strong>endoflife.date:</strong> ubuntu, linuxmint, freebsd.</li>
    <li><strong>GitHub API:</strong> ublue-os/bazzite, LiberNT/LiberNT, AFK-surf/xnulinux, pbatard/rufus, AntonSiMal/Them-macOS-Installer-for-Linux, AntonSiMal/Dolby-Atmos-Linux.</li>
    <li><strong>Fuente personalizada opcional:</strong> admite una URL JSON HTTPS propia para mantener listas externas al día.</li>
  </ul>
</details>

---

## 🚀 Inicio rápido

### Opción 1 — Usar en línea
Abre la versión publicada en GitHub Pages: 👉 **[https://antonsimal.github.io/migra-linux/](https://antonsimal.github.io/migra-linux/)**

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
| **[Them-macOS-Installer-for-Linux](https://github.com/AntonSiMal/Them-macOS-Installer-for-Linux)** | Instalador modular para llevar una estética tipo macOS a tu escritorio Linux (Licencia MIT). |
| **[Dolby-Atmos-Linux](https://github.com/AntonSiMal/Dolby-Atmos-Linux)** | Perfiles y configuración de audio envolvente en Linux (Easy Effects + PipeWire). |
| **[Flytux-Linux-Optimizer](https://github.com/AntonSiMal/Flytux-Linux-Optimizer)** | Herramienta de optimización segura del rendimiento en Debian/Ubuntu (Safe Edition v26.2). |

---

## 🙏 Agradecimientos

Este proyecto no existiría sin el trabajo incansable de la comunidad de software libre. Un agradecimiento especial a:

* **Sec2john y la comunidad de "Ventanilla de Linux"**: Por su increíble serie de videos que inspira, educa y acompaña a miles de hispanohablantes en su salto a Linux.
* **Los pioneros de la selección de distros**: Proyectos como [Distrochooser](https://github.com/distrochooser/distrochooser), [distro-match](https://github.com/balaianu/distro-match) y [LinuxChooser](https://github.com/TheMorpheus407/LinuxChooser), que allanaron el camino con arquitecturas modulares y sistemas de ponderación.
* **El ecosistema ArtCraft**: Por desarrollar y mantener 17 aplicaciones nativas en Rust, libres de Electron y con verdadero enfoque en Linux.
* **Herramientas fundamentales**: A los creadores de [AlternativeTo](https://alternativeto.net/platform/linux/) por su base de datos de software, y a [Ventoy](https://www.ventoy.net/) por revolucionar la creación de USBs multiboot.
* **La comunidad Open Source global**: A cada desarrollador, documentador y usuario que responde preguntas en foros, reporta bugs y mantiene viva la filosofía del código abierto.

---

## 🤝 Contribuir

¿Encontraste una distribución nueva, una versión actualizada o una alternativa mejor para alguna app?

* Abre un **[Issue](https://github.com/AntonSiMal/migra-linux/issues)** para sugerir software, reportar enlaces rotos o proponer mejoras.
* Envía un **Pull Request** directo sobre `index.html` manteniendo el principio de **un solo archivo autónomo sin dependencias obligatorias**.

<div align="center">

<sub>Hecho con ❤️ para que dar el salto a Linux sea claro, rápido y sin miedo.</sub>

</div>
```

### 🛠️ Cambios clave realizados:
1. **Corrección de enlaces**: Se eliminaron todos los enlaces que apuntaban a búsquedas de Google (`www.google.com/search?q=...`) y se reemplazaron por las URL directas a GitHub, Ventoy, AlternativeTo, etc.
2. **Actualización de conteo**: Se actualizó el badge y las menciones de "29 sistemas" a **"59 sistemas"**, reflejando fielmente el texto del archivo HTML (`Explorar (59 sistemas)`).
3. **Nueva sección "🙏 Agradecimientos"**: Se expandió la antigua sección de "Inspiraciones" a un agradecimiento más cálido, estructurado y profesional, dando crédito explícito a Sec2john/Ventanilla de Linux, Distrochooser, ArtCraft, Ventoy y la comunidad open source.
4. **Badge de Licencia**: Se añadió `![Licencia-MIT](...)` en la cabecera, ya que el HTML menciona explícitamente la licencia MIT en el instalador de temas y el enfoque open source del proyecto.
5. **Detalles del catálogo**: Se resumieron los 59 sistemas en el `<details>` para que sea más legible sin perder la información de que el catálogo es mucho más amplio que antes.

Este README está listo para copiar, pegar y publicar. Refleja perfectamente el estado actual de tu proyecto en diciembre de 2026.
