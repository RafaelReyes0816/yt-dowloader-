# YT-DownLoader del Jaeger

**YT-DownLoader del Jaeger** es una aplicación de escritorio en Python que te permite descargar audio (mp3) o video (mp4) de múltiples plataformas, con una interfaz moderna, cola de descargas y soporte de autenticación.

<img src="assets/icons/icon.png" width="128" alt="Logo">

## Plataformas compatibles

YouTube, Instagram, Facebook, TikTok, Twitch, Vimeo, Twitter/X y Reddit.

## Características

- **Descarga audio** en formato mp3 (calidad seleccionable: 128–320 kbps).
- **Descarga video** en formato mp4 (resoluciones YouTube: 360p hasta 2160p/4K; otras plataformas: calidad genérica).
- **Cola de descargas** con soporte para múltiples archivos simultáneos, botón de cancelar por item y "Detener todo".
- **Descarga paralela** opcional (1–3 descargas simultáneas, configurable en preferencias).
- **Autenticación vía navegador**: si un video requiere sesión (privado, miembros, age-gated), la app puede usar cookies de Firefox/Chrome/Brave/Edge automáticamente sin almacenar credenciales.
- **Ventana de diagnóstico**: verificación de ffmpeg, navegador disponible, runtime JavaScript (opcional), versión de yt-dlp instalada vs. última en PyPI, con botón de actualización.
- **Privacidad de URLs**: las URLs se muestran enmascaradas en la cola, el registro de actividad y el diagnóstico (por defecto activado).
- **Atajos de teclado**: `Ctrl+Return` agregar URL, `Ctrl+L` limpiar campo, `Ctrl+D` activar/desactivar auto-URL del portapapeles.
- **Detección automática** de URLs copiadas al portapapeles.
- **Barra de progreso** por item con fases visibles: Descargando / Convirtiendo.
- **Verificación de actualizaciones** de la app al iniciar (via GitHub Releases).

## Instalación

### Descargar ejecutable (recomendado)

Descarga la última versión desde [Releases](https://github.com/RafaelReyes0816/yt-dowloader-/releases). No requiere Python instalado.

| Plataforma | Notas |
|---|---|
| **Windows** | El ejecutable incluye ffmpeg. Solo descargar y ejecutar. |
| **Linux** | Instalar ffmpeg: `sudo apt install ffmpeg` |
| **macOS** | Instalar ffmpeg: `brew install ffmpeg` |

### Ejecutar desde código fuente

```bash
git clone https://github.com/RafaelReyes0816/yt-dowloader-.git
cd yt-dowloader-
pip install -r requirements.txt
python yt-dowloader.py
```

**Requisitos del sistema:**
- Python 3.11 o superior (yt-dlp exige 3.11+ desde su versión 2026.10).
- `ffmpeg` instalado y en PATH (requerido para conversión a mp3 y muxing de mp4).
- Linux: `sudo apt install python3-tk` si tkinter no viene incluido.
- Linux (opcional, solo para usar la sesión del navegador de Chrome/Edge/Brave):
  las cookies de esos navegadores se descifran con **libsecret** a través del módulo
  `secretstorage`, que ya viene incluido en `requirements.txt` y en los builds.
  Necesitas el servicio de claves en marcha (`gnome-keyring`/`kwallet`) y, si tu
  distro lo separa, `sudo apt install libsecret-1-0`.
  Firefox, Zen, Waterfox y LibreWolf **no** necesitan nada de esto (se leen sin
  cifrado del sistema y sin cerrar el navegador).
- **Deno** (opcional): los clientes internos de yt-dlp para YouTube (`web`, `tv`,
  `mweb`…) necesitan un runtime JavaScript para resolver el challenge del
  sitio. La app usa clientes que **no** lo requieren (`android_vr`,
  `ios_producer`, `visionos`), así que las descargas funcionan sin Deno; si lo
  instalas, yt-dlp lo detecta solo y mejora la cobertura de formatos. La
  ventana de Diagnóstico indica si está presente.

## Actualizaciones automáticas

La app revisa las [Releases](https://github.com/RafaelReyes0816/yt-dowloader-/releases) al arrancar y, si hay una versión nueva, ofrece **descargarla e instalarla** sin salir del programa:

1. Descarga el paquete de tu sistema y **verifica su integridad con SHA256** (contra el archivo `SHA256SUMS` del release).
2. Si la verificación **no coincide**, o si no puede obtener la suma, el paquete **no se instala**: se descarta y se te avisa en la ventana de actualización (si prefieres, instálalo a mano desde la página de la release).
3. Lanza la instalación y reinicia la app sola. La integridad se comprueba **otra vez justo antes de instalar**, y el archivo descargado se borra al terminar.

Comportamiento por sistema:

| Sistema | Instalación | Lo que verás |
|---|---|---|
| **Windows** | Ejecuta el instalador en silencio (`/S`) | Una confirmación de administrador (UAC) |
| **Linux** | Instala el `.deb` con `pkexec` | Te pide tu contraseña de administrador |
| **macOS** | Abre el `.dmg` | Arrastra la app a Aplicaciones (el binario no está firmado) |

En **Opciones → Actualizar** puedes elegir `Preguntar` (por defecto), `Automático` (descarga e instala sin preguntar) o `Desactivado`. También hay un botón **Buscar actualizaciones** en la ventana de Diagnóstico.

> Si instalaste la versión *portable* en Linux (`tar.gz`) en vez del `.deb`, la actualización instala el `.deb` en `/opt` (es el paquete oficial que la app verifica y ejecuta).

## Build standalone (ejecutable sin Python)

```bash
pip install pyinstaller yt-dlp customtkinter
pyinstaller yt-dowloader.spec
```

El ejecutable se genera en `dist/`. El spec es **multiplataforma** — PyInstaller detecta el SO automáticamente.

## CI/CD

El workflow de GitHub Actions (`.github/workflows/build.yml`) construye ejecutables para Linux, Windows y macOS automáticamente al hacer push de un tag `v*`:

```bash
git tag v3.8.3
git push origin v3.8.3
```

Los ejecutables se publican en [Releases](https://github.com/RafaelReyes0816/yt-dowloader-/releases) vía `softprops/action-gh-release` (7 archivos: instalador y portable por sistema), junto con un archivo `SHA256SUMS` que usa el auto-update para verificar la integridad de las descargas.

## Arquitectura

```
yt-dowloader.py   ─ UI (CustomTkinter): App, VentanaDiagnostico,
                     VentanaActualizacion, QueueCard, SegmentedControl,
                     PillToggle, Annunciador, SpinnerRing
core.py           ─ Lógica pura (testable): descarga, verificación, errores,
                     preferencias, auto-update. Sin UI ni network en import.
theme.py          ─ Design tokens (colores, fuentes, radios) + GLYPHS
yt-dowloader.spec ─ Configuración de PyInstaller (multiplataforma)
assets/icons/     ─ icon.png / icon.ico / icon.icns
core_tests/       ─ Tests unitarios (pytest) + tests live de plataformas,
                     smoke de UI (smoke_ui.py), diagnóstico de cookies
                     (diagnostico_cookies.py) y chequeo E2E previo a release
                     (pre_release_check.py)
```

## Tests

```bash
# Suite completa (unitarios, sin red)
.venv/bin/python -m pytest -q

# Un test concreto
.venv/bin/python -m pytest core_tests/test_core.py -k test_orden_clientes_fallback -q

# Tests live (golpean URLs reales, solo bajo demanda)
.venv/bin/python -m pytest core_tests/test_plataformas_live.py -m live -v
```

El CI ejecuta la suite por defecto antes de cada release; un fallo bloquea la build.
Además ejecuta un **smoke test de la UI** (bloqueante) que arranca la app en un
entorno virtual (`xvfb`) y comprueba que la ventana, la cola, el layout
responsive y el auto-update (que no debe instalar nada sin verificar) funcionan:

```bash
xvfb-run -a .venv/bin/python core_tests/smoke_ui.py
```

Para diagnosticar el uso de cookies por navegador (no es un test, es un script
standalone):

```bash
.venv/bin/python core_tests/diagnostico_cookies.py [URL]
```

### Chequeo previo a una release (E2E)

La suite offline no puede detectar los fallos que solo aparecen al descargar de
verdad (p. ej. YouTube sirviendo AV1, que VLC no abre dentro de un mp4). Antes de
taggear, ejecuta el chequeo E2E sobre una red **sin** bloqueo de "I'm not a bot":

```bash
.venv/bin/python core_tests/pre_release_check.py                      # video + audio + subtitulos
.venv/bin/python core_tests/pre_release_check.py --url "https://..." --res 1080p
.venv/bin/python core_tests/pre_release_check.py --navegador firefox
.venv/bin/python core_tests/pre_release_check.py --solo subtitulos
```

Verifica que el mp4 es H.264 + AAC en contenedor mp4, que el mp3 es válido, que
el archivo de YouTube lleva el sufijo ` [id]` y que el `.vtt` de los subtítulos
cae **junto** al medio (no en una subcarpeta). Devuelve código de salida 1 si
algo falla: **no taggear** en ese caso. Necesita `ffmpeg`/`ffprobe` y una red
**sin** bloqueo de bot.

## Notas

- El typo `dowloader` (sin 'n') es **intencional** — coincide con el nombre de salida del spec de PyInstaller. No renombrar sin actualizar el spec.
- La interfaz está 100% en español.
- `GITHUB_REPO` en `core.py` debe coincidir con el path del repositorio en GitHub para que el auto-update funcione.
- El `.deb` de Linux se publica solo para `amd64`. En un equipo `arm64` la actualización automática no podrá instalarlo.

---

Desarrollado por Rafael Reyes (Jaeger).
