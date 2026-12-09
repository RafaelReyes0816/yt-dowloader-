# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> Documentos complementarios en el repo (léelos cuando toques el área correspondiente):
> `AGENTS.md` = reglas del repo (contratos de tipos de error, quirks de CustomTkinter, flow de release).
> `MEMORY.md` = checkpoint versionado de la última release (estado, CI, pendientes de seguridad).
> `README.md` = documentación para el usuario final.

## Qué es esto

App de escritorio Python (CustomTkinter) que descarga mp3/mp4 de 8 plataformas con yt-dlp:
cola de descargas con paralelismo opcional, cancelación, sesión de navegador (cookies) y auto-actualización
vía GitHub Releases. **Interfaz y mensajes 100% en español**; los identificadores de código van en inglés.

## Comandos

El venv `.venv/` ya existe con las dev-deps (pytest, customtkinter, yt-dlp, pyinstaller, curl_cffi).
Usa siempre `.venv/bin/...` — no `pip install` global. **Pillow NO está en el venv**: el icono de la ventana
cae en silencio, no es un bug.

```bash
# Ejecutar la app (el módulo tiene guiones: no se puede importar por nombre)
.venv/bin/python yt-dowloader.py

# Suite offline (lo que corre CI; 304 passed, 16 live deselected)
.venv/bin/python -m pytest -q

# Un test / una clase / un -k
.venv/bin/python -m pytest core_tests/test_core.py -k test_orden_clientes_fallback -q
.venv/bin/python -m pytest core_tests/test_core.py::TestClasificadorErrores -q

# Tests live (16 tests contra URLs públicas reales; solo bajo demanda, con red sin bloqueo de bot)
.venv/bin/python -m pytest core_tests/test_plataformas_live.py -m live -v

# Chequeo de sintaxis (obligatorio antes de commitear — no hay linter/formatter/typecheck)
.venv/bin/python -m py_compile yt-dowloader.py core.py theme.py

# Smoke de UI headless (bloqueante en CI)
xvfb-run -a .venv/bin/python core_tests/smoke_ui.py

# Chequeo E2E previo a una release: mp4 H.264+AAC, mp3 válido, sufijo [id], .vtt junto al medio
.venv/bin/python core_tests/pre_release_check.py
.venv/bin/python core_tests/pre_release_check.py --url "https://..." --res 1080p --navegador firefox --solo subtitulos

# Diagnóstico de cookies/navegadores (script standalone, NO lo recoge pytest)
.venv/bin/python core_tests/diagnostico_cookies.py [URL]

# Build del ejecutable (spec multiplataforma; salida en dist/)
.venv/bin/pyinstaller yt-dowloader.spec
```

`pytest.ini` fija `testpaths = core_tests`, `pythonpath = .` y `addopts = -m "not live"` → los tests live
se saltan por defecto y **CI solo corre la suite offline**; un fallo bloquea la release.

`core_tests/diagnostico_cookies.py`, `core_tests/smoke_ui.py` y `core_tests/pre_release_check.py` **no son
tests** (sin prefijo `test_` → pytest nunca los recoge). Son scripts standalone que el CI invoca aparte.

## Arquitectura

Tres módulos, una frontera estricta:

| Archivo | Rol |
|---|---|
| `core.py` (~1430 líneas) | Lógica pura: **sin UI ni red en import**. Download, verificación, clasificación de errores, preferencias, browsers, auto-update. Es lo único testeable sin mockear red. |
| `yt-dowloader.py` (~2450 líneas) | UI CustomTkinter: `App`, `VentanaDiagnostico`, `VentanaActualizacion`, `QueueCard`, `SegmentedControl`, `PillToggle`, `Annunciador`, `SpinnerRing`. |
| `theme.py` | Design tokens: `COLORS`, `FONTS`, `SPACING`, `RADII`, `GLYPHS`, `BREAKPOINTS`, `LAYOUT`, `PLATAFORMA_BADGE`. Único sitio donde viven colores/fuentes. |

### Flujo de una descarga

```
App._agregar_a_cola          → crea item {url, modo, calidad, cancel_flag, ydl_holder, card}
App._procesar_cola           → ThreadPoolExecutor si pref max_paralelas > 1, si no secuencial
App._procesar_item           → verificar_url()  →  descargar_musica()
                                 ↓ (fallo con tipo "cookies"/"private"/…)
                               navegadores_para_reintento() → reintenta por navegador
core.descargar_musica        → _construir_opciones_descarga() + construir_opciones_cookies()
                                 → yt_dlp.YoutubeDL.download()
core.ClasificadorErrores     → excepción → {tipo, mensaje, sugerencia, detalle}
```

### Taxonomía de tipos de error (el contrato más importante)

`ClasificadorErrores.clasificar(exc, plataforma)` devuelve un `tipo` string. Ese `tipo` es la **única**
puerta de decisión del resto de la app, y hay helpers en `core.py` para no duplicar la lógica:

- `reintentar_con_sesion(tipo)` → True si el fallo se puede atacar con cookies de navegador.
- `debe_abortar_descarga(tipo)` → True si hay que parar (no tiene sentido reintentar).

**La UI debe usar estos helpers, nunca sets inline de tipos.** Tipos existentes: `private`, `members_only`,
`age_restricted`, `sign_in`, `cookies`, `bot`, `geo`, `unavailable`, `extractor`, `formato`, `http`, `red`,
`invalid_url`, `ffmpeg`, `not_found`, `desconocido`, `cancelada`.

### Escalera anti-bot

1. `verificar_url`/`descargar_musica` → primer intento normal.
2. Si el tipo es `bot`: `_descargar_fallback_bot` recorre `CLIENTES_FALLBACK_BOT`
   (`android_vr`, `ios_producer`, `visionos`, `android`) y luego los navegadores detectados.
3. `impersonate` se añade **solo** si `_objetivo_impersonacion()` devuelve un target
   (ver abajo). Sin `curl_cffi`, yt-dlp lanza `YoutubeDLError` (no `DownloadError`) y la escalera muere en silencio.

**`impersonate` NO puede ser un string.** yt-dlp exige un objeto `ImpersonateTarget`
(`yt_dlp.networking.impersonate`); pasar `"chrome"` lanza `AssertionError` dentro de
`YoutubeDL.__init__`, que no es `DownloadError` → la escalera se lo traga en sus
`except Exception` y **nunca prueba ningún cliente**. `_objetivo_impersonacion()` construye
y valida el target (cacheado); devuelve `None` si no se puede.

**Los clientes de la escalera NO pueden requerir runtime JS.** yt-dlp marca
`REQUIRE_JS_PLAYER=True` en `web`, `web_safari`, `web_embedded`, `web_music`,
`web_creator`, `mweb`, `tv`, `tv_downgraded`, `tv_samsung`, `tv_simply`: sin Deno fallan
con "No video formats found". La app no empaqueta Deno, así que la escalera usa solo
clientes que funcionan sin él (`android`, `android_vr`, `ios_producer`, `visionos`).
Deno es opcional y la app lo informa en Diagnóstico (`core.runtime_js_disponible()`).


### Sesión de navegador

- `ORDEN_NAVEGADORES` es **Gecko-first** (`zen, firefox, waterfox, librewolf, brave, vivaldi, opera, chrome, edge`):
  los forks Chromium fallan en Windows moderno por DPAPI / `secretstorage`.
- yt-dlp **no conoce** `zen`/`waterfox`/`librewolf` por nombre → `construir_opciones_cookies` los lee como
  `("firefox", <perfil>, None, None)`.
- `perfil_gecko(navegador)` parsea `profiles.ini` o escanea `Profiles/` y elige el `cookies.sqlite` **más
  reciente** — nunca asume `Default`.
- Cookies que no se pueden descifrar (`failed to decrypt with DPAPI` / app-bound) → tipo `cookies` +
  `es_error_cookies_descifrado()`: cerrar el navegador NO lo arregla; el reintento se limita a Gecko
  (`navegadores_para_reintento(..., solo_gecko=True)`).
- **No se almacenan credenciales**, solo cookies vía `cookiesfrombrowser`.

### Auto-update (falla cerrado)

`core.preparar_comando_actualizacion(ruta, esperado, so)` → `(cmd, error)` es la **única** vía
para obtener un comando de instalación:

- **Sin SHA256 esperado no hay comando** — el update se cancela *antes de descargar*.
- Si el hash no coincide, el artefacto se **borra** y no se instala.
- `VentanaActualizacion._ejecutar` la llama **dos veces** (antes y después del `askyesno`
  modal): el artefacto vive en un directorio escribible por el usuario durante ese diálogo.
- El artefacto se borra tras instalar (`core.limpiar_actualizacion()`). En macOS **no** se
  borra el `.dmg` (el usuario debe arrastrar la app y allí no hay elevación de privilegios).
- No existe ruta "instalar sin verificar". No llames a `comando_actualizacion()` desde la UI.

### Cancelación

- `cancel_flag` es un `threading.Event`; se comprueba en el **progress hook Y en el postprocessor hook**
  (la fase de conversión a mp3 también es cancelable).
- `ydl_holder` (dict) expone el `YoutubeDL` activo para un stop inmediato.
- `_limpiar_cola` aborta cada item con `_cancelar_item_fuerte` y sube `_cola_run_id`; el `finally` del worker
  solo reactiva los botones si `run_id == self._cola_run_id` (guard anti-carrera).

### Layout responsivo (v3.7.0+)

`_build_ui` construye `body` → `panel_izq` (input + opciones) + `panel_der` (cola); header/annunciador/
statusbar viven en `self`. `<Configure>` → debounce de 80 ms (`_resize_job`) → `_aplicar_layout_por_ancho`:
`< BREAKPOINTS["dos_columnas"]` (1080 px) → 1 columna apilada; `>=` → 2 columnas (sidebar fijo 360 px,
cola flexible). `_aplicar_layout` solo re-coloca los **mismos** frames (nunca recrea widgets).
`_reflow_fila`/`_reflow_opciones`/`_reflow_botones_cola` re-envuelven toggles y botones según
`winfo_reqwidth()` vs ancho del contenedor. `_limitar_ancho_cards` capta las QueueCard a 900 px.

### Preferencias y rutas

`~/.yt-downloader/config.json` (prefs), `~/.yt-downloader/updates/` (descargas de auto-update),
destino de descargas `~/Downloads/Mi_musica` (pref `carpeta`, creado en runtime por `descargar_musica`).
`cargar_preferencias()` valida que el JSON sea dict y sanea valores inválidos.

## Invariantes que rompen la app si se tocan

- **H.264 en 360p–1080p**: `RESOLUCIONES_YOUTUBE` usa `[ext=mp4][vcodec^=avc1]+bestaudio[ext=m4a]` con
  fallback. yt-dlp sirve AV1/VP9 por defecto y VLC/WMP no lo abren dentro de un mp4 (issues #1/#2).
  **1440p/2160p NO deben llevar `[ext=mp4]` ni el filtro avc1** — 2K/4K solo se sirven en VP9/AV1.
- **`outtmpl` es siempre un string plano** (nunca dict). YouTube: `%(title)s [%(id)s].%(ext)s` (unicidad);
  resto de plataformas: `%(title)s.%(ext)s`. Con subtítulos el `.vtt` cae **junto al medio**, sin subcarpeta.
- **Toda actualización de UI pasa por `self.after(0, ...)`** — Tkinter no es thread-safe y los workers nunca
  tocan widgets directamente.
- **Las constantes viven en `core.py`** (`CALIDADES_AUDIO`, `CALIDADES_VIDEO`, `RESOLUCIONES_*`,
  `PLATAFORMAS_CONFIG`, `TIMEOUT_RED`=20). La UI no las hardcodea.
- **`GITHUB_REPO` en `core.py:13`** debe coincidir con el path real del repo o el auto-update se rompe.
- El typo **`dowloader` (sin 'n') es intencional**: coincide con el nombre de salida del spec de PyInstaller.
- **Línea v3.4.x revertida (2026-10-18)** (selectores de idioma de audio/subtítulos, subtítulos incrustados,
  tmpdir "sin restos", sufijo `[id]` en todas las plataformas) y **feature v3.5.0 de pistas de audio
  adicionales eliminada en v3.8.0**: **no reaplicarlas desde el historial sin preguntar** — causaron los
  issues #1/#2 y la causa raíz nunca se confirmó.
  Excepción ya aprobada: `core_tests/pre_release_check.py` se recreó **desde cero** en v3.8.1 y solo verifica.

## Release

1. Bump de `__version__` (línea 2 de `yt-dowloader.py`). Commits en español: `feat vX.Y.Z: ...` / `fix vX.Y.Z: ...`.
2. Verificar: `pytest -q` + `py_compile` + (obligatorio) `core_tests/pre_release_check.py` sobre una red **sin
   bloqueo de bot**. La suite offline no puede detectar bugs de descarga real — así se coló la regresión AV1/VLC.
3. `git tag vX.Y.Z && git push origin vX.Y.Z` — **push del tag**; los tags lightweight no suben con `--follow-tags`.
4. El tag `v*` dispara `.github/workflows/build.yml`: Linux/Windows/macOS (Python 3.12), corre la suite offline
   y el smoke UI en Linux (ambos bloqueantes), empaqueta NSIS `.exe`, `.deb` + tar.gz, `.dmg` + `.app` zip, y
   publica 7 assets + `SHA256SUMS`. Un `workflow_dispatch` sobre una rama construye pero no publica.
5. Actualizar `MEMORY.md` en el commit final de la tanda (versión, hash, estado de CI, nº de tests).

**CI no puede cazar bugs de descarga real** — siempre verifica a mano un mp3 y un mp4 reales y espera
`h264/avc1` + `aac` en el mp4.

## Seguridad

Se aplicó una revisión de seguridad (2026-09-14 y 2026-12-09). La última tanda (v3.8.3) reforzó
el auto-update: verifica el SHA256, **falla cerrado** (no instala nada que no pueda verificar),
re-verifica justo antes de instalar con privilegios y borra el artefacto después.

Los hallazgos concretos, su severidad y los puntos que quedan abiertos están en **`SEGURIDAD.md`**,
un fichero **local y sin trackear** (el repo es público, así que está en `.gitignore` a propósito).
Léelo antes de tocar el updater, el manejo de URLs o el fichero de preferencias.

## Quirks de CustomTkinter 6.0.0 (te van a morder)

- `CTkEntry.bind(evento, cb)` **no** se aplica al widget exterior: reenvía al Entry interno (`._entry`).
  Para `event_generate` apunta a `url_entry._entry`.
- `cola_scroll` y la raíz de `App` usan **`grid`**, no `pack`.
- `QueueCard.__init__(master, url, plataforma, modo, on_cancel=None, on_retry=None, on_remove=None,
  ocultar_urls=False, **kwargs)`; el label de la URL es **`url_label`**.
- `VentanaDiagnostico.__init__(master, url="", navegador="", navegador_pref="")` — **no** tiene kwarg `ffmpeg_ok`.
- `lift()` en `__init__` falla en silencio antes de mapear la ventana → cualquier Toplevel nuevo usa
  `transient(self.master)` + `self.after(120, self._encima)` (`deiconify`+`lift`+`focus_force`+`-topmost`).

## Skills del proyecto

`.opencode/skills/` (`tdd`, `frontend-design`, `web-design-guidelines`, `security-best-practices`), indexadas en
`SKILLS_PROYECTO.md`. El flujo de trabajo del repo es **red → green → refactor**: escribe primero el test que
falla en `core_tests/test_core.py`, luego la implementación mínima en `core.py` (nunca lógica en la UI), luego
consolida (constantes a `core.py`, código muerto fuera). Cambios en `.opencode/` requieren reiniciar opencode.
