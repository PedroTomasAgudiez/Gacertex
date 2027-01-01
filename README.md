# GacerTex

**Editor de LaTeX nativo para Windows, escrito en [Blood](https://github.com/anomalyco/blood).**
**A native Windows LaTeX editor written in [Blood](https://github.com/anomalyco/blood).**

[Español](#español) · [English](#english)

![GacerTex workspace, paper theme](docs/screenshots/editor-light.png)

---

## Español

GacerTex es un editor de LaTeX para Windows con una interfaz editorial inspirada en
[wearetwoo.com/menu](https://wearetwoo.com/menu): tipografía Inter Tight muy ajustada, paleta de
papel y tinta, líneas de 1 px, una hoja inferior negra que asoma 32 px y se despliega al pasar el
ratón, y una lista de documentos recientes con miniaturas al hover. Todo el programa está escrito
en Blood y dibuja su ventana con Direct3D 12 y DirectWrite (`pkg/ui`), sin Electron ni webview.

### Funciones

- **Editor + vista previa** en dos paneles: escribes a la izquierda y ves la página compilada a la
  derecha, con navegación de páginas y zoom del 45 % al 400 %. El 100 % ajusta la página al ancho
  del panel; al ampliar más, la página se puede arrastrar con el ratón (o desplazar en horizontal
  con el trackpad/rueda) y una barra fina indica la porción visible. Al hacer clic en el porcentaje
  se vuelve al 100 %.
- **Compilación con `latexmk`**: por defecto `latexmk -pdf` (pdflatex con UTF-8/T1), probado con
  texto en español (tildes, eñes, `¿¡`, comillas angulares y `babel` en español). También puedes
  cambiar a `latexmk -xelatex` o `latexmk -lualatex` desde el menú.
- **Diagnósticos clicables**: el registro de LaTeX se analiza en busca de errores
  (`archivo:línea: mensaje`), errores `!` y avisos (referencias, cajas *overfull/underfull*). Al
  hacer clic en una fila, el cursor del editor salta a esa línea.
- **Plantillas bilingües**: artículo, informe y carta, en español o inglés según el idioma activo.
- **Dos temas**: *Papel* (claro) y *Tinta* (oscuro). La barra inferior del menú usa el contraste
  invertido de cada tema (negra en Papel, gris clara en Tinta) y el menú desplegado siempre usa la
  hoja oscura editorial. Se cambian desde la cabecera o desde el menú y se recuerdan entre sesiones.
- **Bilingüe**: toda la interfaz y las plantillas cambian entre español e inglés al instante.
- **Recientes con miniaturas**: la portada muestra los últimos documentos; al pasar el ratón por una
  fila aparece la miniatura de la primera página y la línea divisoria se vuelve tinta.
- **Ajustes persistentes** en `%APPDATA%\GacerTex\settings.conf`; caché de compilación, miniaturas
  y fuentes en `%LOCALAPPDATA%\GacerTex`.

### Capturas

| Portada (papel) | Portada (tinta) |
|---|---|
| ![Home paper](docs/screenshots/home-light.png) | ![Home ink](docs/screenshots/home-dark.png) |

| Menú desplegable | Plantillas |
|---|---|
| ![Menu](docs/screenshots/menu.png) | ![Templates](docs/screenshots/templates.png) |

| Espacio de trabajo (tinta) | Diagnósticos |
|---|---|
| ![Workspace ink](docs/screenshots/editor-dark.png) | ![Diagnostics](docs/screenshots/diagnostics.png) |

### Requisitos

- Windows 10/11 x86-64.
- [Blood](https://github.com/anomalyco/blood) 0.0.30 o posterior, con LLVM/Clang y las bibliotecas
  MSVC/Windows SDK (consulta [docs/windows-bootstrap.md](https://github.com/anomalyco/blood/blob/dev/docs/windows-bootstrap.md)).
- [TeX Live](https://tug.org/texlive/) con `latexmk`, `pdftoppm` y `pdfinfo` en el `PATH` (probado
  con TeX Live 2026). GacerTex también busca `latexmk.exe` en `C:\texlive\<año>\bin\windows`.

### Ejecutar

Desde la raíz del repositorio:

```powershell
blood test                                   # 42 pruebas (incluye compilación real con TeX Live)
blood check && blood lint                    # 0 hallazgos
blood build gacertex.main -o build\gacertex.exe
.\build\gacertex.exe                         # o: blood run gacertex.main
```

La primera ejecución copia las fuentes incluidas (`assets/fonts`) a
`%LOCALAPPDATA%\GacerTex\fonts`, de modo que después puedes lanzar el ejecutable desde cualquier
directorio. Si las fuentes no se encuentran, se usan `Segoe UI Variable` y `Cascadia Mono`.

Abre `examples/articulo.tex` desde la portada o con `.\build\gacertex.exe --open examples\articulo.tex --compile`
para ver el flujo completo.

### Uso

- **Portada**: *Nuevo documento* crea un artículo a partir de la plantilla; *Abrir archivo* usa el
  diálogo nativo de Windows; las filas de *Documentos recientes* reabren el archivo.
- **Hoja inferior «Menú»**: asoma 32 px; al pasar el ratón crece a 56 px y al hacer clic se
  despliega desde abajo ocupando ~68 % de la ventana, dejando visibles arriba la cabecera y parte
  del código y del documento (atenuados), con filas numeradas y animación escalonada. Un clic en
  la zona visible o `Esc` la cierran:
  `01 Nuevo documento · 02 Abrir archivo · 03 Guardar · 04 Compilar · 05 Exportar PDF ·
  06 Plantillas · 07 Motor · 08 Tema · 09 Idioma`.
- **Vista previa**: `−` y `+` cambian el zoom en pasos del 15 % (hasta 400 %); con más del 100 %
  puedes arrastrar la página horizontalmente o usar un gesto horizontal del trackpad; hacer clic en
  el porcentaje restablece el 100 % (ajuste al ancho). La calidad de rasterizado sube con el zoom.
- **Atajos**: `Ctrl+N` nuevo, `Ctrl+O` abrir, `Ctrl+S` guardar, `Ctrl+Enter` compilar, `Esc` cerrar
  el menú.
- **Exportar PDF** copia el PDF compilado junto al `.tex` con el mismo nombre.
- Si el documento tiene cambios sin guardar, las acciones que lo reemplazarían muestran el aviso
  «Guarda los cambios antes de continuar».

### Cómo está hecho

- `main.blood`: bucle propio sobre `ui.Scene`/`ui.Window` (necesario para subir páginas PDF a la
  GPU y alternar el tema nativo), reloj de pared para los temporizadores y flags de desarrollo.
- `state.blood`: `State`, `Msg`, `MenuAction` y la función pura `app_on`.
- `views.blood`: dibujo declarativo (cabecera, portada, hoja inferior, editor, vista previa,
  diagnósticos, avisos).
- `effects.blood`: fuentes, preferencias, diálogos nativos (`ui.desktop`), guardar/abrir/exportar,
  compilación síncrona con `latexmk` y rasterizado con `pdftoppm` + `image.decode` + subida GPU.
- `theme.blood`, `i18n.blood`, `latex_engine.blood`, `latex_log.blood`, `latex_templates.blood`,
  `settings.blood`: paleta y tipografía, textos ES/EN, argumentos de `latexmk`, analizador de
  registros, plantillas y códec de preferencias.

Pruebas: `ui_tests.blood` conduce la interfaz real sin ventana (`ui.FakeShell` + `ui.OutlineText`)
y `integration_tests.blood` compila documentos reales con TeX Live en directorios temporales.

#### Flags de desarrollo

`--shot <png>` (captura y sale), `--open <tex>`, `--compile`, `--menu`, `--templates`, `--ink`,
`--en`, `--fresh` (ignora los ajustes guardados), `--hover <x> <y>` (simula el puntero para
capturas), `--zoom <pct>` y `--pan <pt>` (vista previa ampliada). Se usaron para generar las
imágenes de `docs/screenshots`.

### Estado y siguientes pasos

GacerTex está en fase inicial (v0.1.0). Esta primera versión cubre el flujo completo de edición,
compilación, diagnóstico y vista previa con la estética editorial. Siguientes pasos previstos:
resaltado de sintaxis LaTeX y números de línea, índice de secciones, compilación automática al
guardar, SyncTeX (ir y volver entre fuente y PDF) y proyectos multi-archivo.

### Créditos y licencia

- Código bajo licencia [MIT](LICENSE).
- Tipografías incluidas: **Inter Tight** y **JetBrains Mono**, bajo SIL Open Font License 1.1
  (licencias en `assets/fonts/`).
- Inspiración visual: [wearetwoo.com/menu](https://wearetwoo.com/menu).
- Construido con [Blood](https://github.com/anomalyco/blood).

---

## English

GacerTex is a LaTeX editor for Windows with an editorial interface inspired by
[wearetwoo.com/menu](https://wearetwoo.com/menu): tightly tracked Inter Tight type, a paper-and-ink
palette, 1 px hairlines, a black bottom sheet that peeks 32 px and grows on hover, and a recent
documents list with hover thumbnails. The whole program is written in Blood and draws its window
with Direct3D 12 and DirectWrite (`pkg/ui`); there is no Electron or webview.

### Features

- **Editor + preview** in two panes: write on the left, see the compiled page on the right, with
  page navigation and zoom from 45 % to 400 %. 100 % fits the page to the pane width; beyond that
  the page can be dragged with the mouse (or scrolled horizontally with a trackpad/wheel) and a
  thin bar shows the visible slice. Clicking the percentage returns to 100 %.
- **Builds with `latexmk`**: defaults to `latexmk -pdf` (pdflatex with UTF-8/T1), tested with
  Spanish text (accents, ñ, `¿¡`, angle quotes and Spanish `babel`). Switch to `latexmk -xelatex`
  or `latexmk -lualatex` from the menu.
- **Clickable diagnostics**: the LaTeX transcript is parsed for errors (`file:line: message`),
  `!` errors and warnings (references, overfull/underfull boxes). Clicking a row moves the editor
  caret to that line.
- **Bilingual templates**: article, report and letter, in Spanish or English following the active
  language.
- **Two themes**: *Paper* (light) and *Ink* (dark). The bottom menu bar uses each theme's inverted
  contrast (black in Paper, light grey in Ink) while the expanded menu always uses the dark
  editorial sheet. Switch from the header or the menu; the choice is remembered.
- **Bilingual UI**: every label and template switches between Spanish and English instantly.
- **Recent documents with thumbnails**: the home view lists recent files; hovering a row reveals
  the first-page thumbnail and turns its hairline to ink.
- **Persistent settings** in `%APPDATA%\GacerTex\settings.conf`; build cache, thumbnails and font
  cache live under `%LOCALAPPDATA%\GacerTex`.

### Requirements

- Windows 10/11 x86-64.
- [Blood](https://github.com/anomalyco/blood) 0.0.30 or newer with LLVM/Clang and the MSVC/Windows
  SDK libraries (see [docs/windows-bootstrap.md](https://github.com/anomalyco/blood/blob/dev/docs/windows-bootstrap.md)).
- [TeX Live](https://tug.org/texlive/) with `latexmk`, `pdftoppm` and `pdfinfo` on `PATH` (tested
  with TeX Live 2026). GacerTex also probes `C:\texlive\<year>\bin\windows`.

### Run

From the repository root:

```powershell
blood test                                   # 42 tests (includes real TeX Live compilation)
blood check && blood lint                    # 0 findings
blood build gacertex.main -o build\gacertex.exe
.\build\gacertex.exe                         # or: blood run gacertex.main
```

On first launch the bundled fonts (`assets/fonts`) are copied to
`%LOCALAPPDATA%\GacerTex\fonts`, so the executable can later be started from any directory. If no
font files are found, `Segoe UI Variable` and `Cascadia Mono` are used instead.

Open `examples/articulo.tex` from the home view, or run
`.\build\gacertex.exe --open examples\articulo.tex --compile`, to see the full flow.

### Usage

- **Home**: *New document* starts from the article template; *Open file* uses the native Windows
  dialog; *Recent documents* rows reopen their file.
- **Bottom “Menu” sheet**: peeks 32 px, grows to 56 px on hover, and slides up on click to cover
  about 68 % of the window, leaving the header and the top of the code and the document visible
  above it (dimmed), with numbered rows and a staggered entrance. Clicking the visible area or
  pressing `Esc` closes it:
  `01 New document · 02 Open file · 03 Save · 04 Typeset · 05 Export PDF · 06 Templates ·
  07 Engine · 08 Theme · 09 Language`.
- **Preview**: `−` and `+` change zoom in 15 % steps (up to 400 %); past 100 % you can drag the page
  horizontally or use a horizontal trackpad gesture; clicking the percentage resets to 100 % (fit
  to pane width). Raster resolution follows the zoom so text stays sharp.
- **Shortcuts**: `Ctrl+N` new, `Ctrl+O` open, `Ctrl+S` save, `Ctrl+Enter` typeset, `Esc` close menu.
- **Export PDF** copies the compiled PDF next to the `.tex` with the same name.
- Replacing a document with unsaved changes is refused with the notice “Save your changes before
  continuing”.

### How it is built

- `main.blood`: a custom loop over `ui.Scene`/`ui.Window` (needed to upload PDF pages to the GPU
  and switch the native theme), a wall clock for timers and development flags.
- `state.blood`: `State`, `Msg`, `MenuAction` and the pure `app_on` update.
- `views.blood`: declarative drawing (header, home, bottom sheet, editor, preview, diagnostics,
  toast).
- `effects.blood`: fonts, preferences, native dialogs (`ui.desktop`), save/open/export, synchronous
  `latexmk` builds and `pdftoppm` + `image.decode` + GPU upload rasterization.
- `theme.blood`, `i18n.blood`, `latex_engine.blood`, `latex_log.blood`, `latex_templates.blood`,
  `settings.blood`: palette and typography, ES/EN strings, `latexmk` arguments, log parser,
  templates and preferences codec.

Tests: `ui_tests.blood` drives the real UI headlessly (`ui.FakeShell` + `ui.OutlineText`) and
`integration_tests.blood` compiles real documents with TeX Live in temporary directories.

#### Development flags

`--shot <png>` (capture and exit), `--open <tex>`, `--compile`, `--menu`, `--templates`, `--ink`,
`--en`, `--fresh` (ignore saved preferences), `--hover <x> <y>` (simulate the pointer for captures),
`--zoom <pct>` and `--pan <pt>` (zoomed preview). They were used to produce `docs/screenshots`.

### Status and roadmap

GacerTex is early software (v0.1.0). This first version covers the full edit, compile, diagnose and
preview loop with the editorial look. Planned next: LaTeX syntax highlighting and line numbers, a
section outline, build on save, SyncTeX (source ↔ PDF jumps) and multi-file projects.

### Credits and license

- Code under the [MIT](LICENSE) license.
- Bundled fonts: **Inter Tight** and **JetBrains Mono**, under the SIL Open Font License 1.1
  (licenses in `assets/fonts/`).
- Visual inspiration: [wearetwoo.com/menu](https://wearetwoo.com/menu).
- Built with [Blood](https://github.com/anomalyco/blood).
