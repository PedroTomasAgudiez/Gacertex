<p align="center">
  <img src="assets/gacertex.png" alt="GacerTex" width="112" height="112">
</p>

<h1 align="center">GacerTex</h1>

<p align="center">
  <strong>Editor de LaTeX nativo para Windows, escrito en <a href="https://github.com/anomalyco/blood">Blood</a>.</strong><br>
  <strong>A native Windows LaTeX editor written in <a href="https://github.com/anomalyco/blood">Blood</a>.</strong>
</p>

<p align="center">
  <a href="#español">Español</a> · <a href="#english">English</a>
</p>

![GacerTex workspace, paper theme](docs/screenshots/editor-light.png)

---

## Español

GacerTex es un editor de LaTeX para Windows con una interfaz editorial: tipografía Inter Tight
muy ajustada, paleta de papel y tinta (totalmente personalizable), líneas de 1 px, una hoja de menú
que asoma y se despliega al pasar el ratón (y que puedes anclar abajo, arriba o como panel lateral
izquierdo), y una lista de documentos recientes con miniaturas al hover. Todo el programa
está escrito en Blood y dibuja su ventana con Direct3D 12 y DirectWrite (`pkg/ui`), sin Electron ni
webview.

### Funciones

- **Editor de código con resaltado LaTeX**: números de línea, resaltado de comandos, llaves,
  matemáticas y comentarios, ajuste de línea, selección con el ratón, portapapeles
  (`Ctrl+C`/`X`/`V`/`A`) y deshacer/rehacer (`Ctrl+Z`/`Ctrl+Y`). Al escribir `$`, `$$`, `\(` o
  `\[` se inserta automáticamente el cierre correspondiente (`$`, `$$`, `\)`, `\]`) con el cursor
  en medio; teclear `$` salta el cierre insertado, y un segundo `$` sobre el par vacío lo convierte
  en fórmula en bloque. El botón *Esquema* de la cabecera
  del editor despliega el índice de secciones; al hacer clic en una entrada, el cursor salta a esa
  línea y el editor se desplaza hasta mostrarla.
- **Autocompletado de comandos LaTeX**: al escribir `\` aparece una lista flotante junto al cursor
  con los comandos recomendados; al seguir escribiendo se filtra por prefijo y, dentro de una
  fórmula, prioriza comandos matemáticos como `\frac`, `\sqrt`, `\sum` o `\int`. `↑`/`↓` mueven la
  selección, `Tab` o `Enter` aceptan, `Esc` cierra y un clic en una fila también la acepta. Algunos
  comandos insertan llaves con el cursor dentro, como `\begin{}`, `\frac{}{}` o `\sqrt{}`.
- **Vista previa de fórmulas en vivo**: mientras editas dentro de una fórmula LaTeX (`$…$`,
  `$$…$$`, `\(…\)`, `\[…\]` o entornos como `equation`, `align`, `gather`, `multline`,
  `eqnarray` o `displaymath`) aparece una pestaña flotante junto a la fórmula con un prerrender de
  cómo quedará. Se compila con `latex` + `dvipng` en segundo plano tras una breve pausa, se guarda
  en caché y se muestra sobre una pequeña hoja de papel clara en ambos temas. Si la fórmula está
  incompleta avisa con «Fórmula incompleta»; si no hay TeX Live, con «Sin TeX Live». La pestaña
  solo se muestra mientras el editor tiene el foco y el cursor sigue dentro de la fórmula.
- **Editor + vista previa** en dos paneles: escribes a la izquierda y ves la página compilada a la
  derecha, con navegación de páginas y zoom del 45 % al 400 %. La línea divisoria entre ambos se
  puede arrastrar con el ratón para dar más espacio al editor o a la vista previa. El 100 % ajusta
  la página al ancho del panel; al ampliar más, la página se puede arrastrar con el ratón (o
  desplazar en horizontal con el trackpad/rueda) y una barra fina indica la porción visible. Al
  hacer clic en el porcentaje se vuelve al 100 %.
- **Compilación con `latexmk` y compilación automática al guardar**: por defecto
  `latexmk -pdf` (pdflatex con UTF-8/T1), probado con texto en español (tildes, eñes, `¿¡`,
  comillas angulares y `babel` en español). También puedes cambiar a `latexmk -xelatex` o
  `latexmk -lualatex` desde el menú. Al guardar un documento con TeX Live disponible se recompila
  automáticamente y se actualizan diagnósticos y vista previa.
- **SyncTeX bidireccional**: con un documento guardado y compilado, el botón *SyncTeX* de la
  cabecera de la vista previa salta a la página correspondiente a la línea del cursor (búsqueda
  directa); un clic sobre la página de la vista previa lleva el cursor a la línea fuente que
  corresponde a ese punto (búsqueda inversa) y la hace visible en el editor.
- **Diagnósticos clicables**: el registro de LaTeX se analiza en busca de errores
  (`archivo:línea: mensaje`), errores `!` y avisos (referencias, cajas *overfull/underfull*). Al
  hacer clic en una fila, el cursor del editor salta a esa línea y el editor se desplaza hasta
  mostrarla.
- **Plantillas bilingües y propias**: artículo, informe y carta, en español o inglés según el
  idioma activo. Desde *Plantillas → Guardar como plantilla* puedes guardar el documento actual
  como plantilla personalizada; tus archivos `.tex` se guardan en
  `%APPDATA%\GacerTex\templates` y aparecen en la misma hoja de plantillas para crear documentos
  nuevos con un clic. *Abrir carpeta de plantillas* abre esa carpeta en el Explorador.
- **Personalización**: todas las opciones estéticas se reúnen en *Menú → Personalización*:
  - **Tema**: alterna entre *Papel* (claro) y *Tinta* (oscuro). La barra y el menú desplegado usan
    el contraste invertido del tema activo (negro en Papel, gris claro en Tinta). También se cambia
    desde la cabecera de la portada y se recuerda entre sesiones.
  - **Posición del menú**: ancla el menú **abajo** (por defecto), **arriba** o como **panel lateral
    izquierdo**. La barra asoma en ese borde, se despliega al hacer clic y el menú abierto se adapta
    a cada orientación.
  - **Colores del tema**: personalizador con pestañas *Papel* y *Tinta* para elegir libremente ocho
    colores por tema: fondo, papel, tinta, texto secundario, líneas, fondo del menú, texto del menú
    y acento matemático. Se ajustan con deslizadores R/G/B o escribiendo un código HEX (`#RRGGBB`,
    `RRGGBB` o `#RGB`), con vista previa en vivo; los demás matices (texto atenuado, líneas del
    menú, colores de sintaxis, sombras) se derivan automáticamente. *Restablecer tema* recupera la
    paleta original del tema activo y todo se guarda en `settings.conf`.
- **Bilingüe**: toda la interfaz y las plantillas cambian entre español e inglés al instante.
- **Recientes con miniaturas**: la portada muestra los últimos documentos; al pasar el ratón por una
  fila aparece la miniatura de la primera página y la línea divisoria se vuelve tinta.
- **Ajustes persistentes** (incluidos los colores propios de Papel y Tinta, `colors_paper` y
  `colors_ink`) en `%APPDATA%\GacerTex\settings.conf`; caché de compilación, miniaturas y fuentes en
  `%LOCALAPPDATA%\GacerTex`.

### Capturas

| Portada (papel) | Portada (tinta) |
|---|---|
| ![Home paper](docs/screenshots/home-light.png) | ![Home ink](docs/screenshots/home-dark.png) |

| Menú desplegable | Plantillas |
|---|---|
| ![Menu](docs/screenshots/menu.png) | ![Templates](docs/screenshots/templates.png) |

| Menú lateral (izquierda) | Menú superior |
|---|---|
| ![Left menu](docs/screenshots/menu-left.png) | ![Top menu](docs/screenshots/menu-top.png) |

| Espacio de trabajo (tinta) | Esquema de secciones |
|---|---|
| ![Workspace ink](docs/screenshots/editor-dark.png) | ![Outline](docs/screenshots/outline.png) |

| Vista previa de fórmula | Diagnósticos |
|---|---|
| ![Formula preview](docs/screenshots/formula.png) | ![Diagnostics](docs/screenshots/diagnostics.png) |

| Personalización | Colores del tema |
|---|---|
| ![Customization](docs/screenshots/customize.png) | ![Theme colors](docs/screenshots/colors.png) |

### Requisitos

- Windows 10/11 x86-64.
- [Blood](https://github.com/anomalyco/blood) 0.0.30 o posterior, con LLVM/Clang y las bibliotecas
  MSVC/Windows SDK (consulta [docs/windows-bootstrap.md](https://github.com/anomalyco/blood/blob/dev/docs/windows-bootstrap.md)).
  El instalador de Blood lo deja en `%LOCALAPPDATA%\Programs\Blood` y añade `bin` al `PATH`; abre
  una terminal nueva después de instalarlo.
- [TeX Live](https://tug.org/texlive/) con `latexmk`, `pdftoppm`, `pdfinfo`, `synctex`, `latex` y
  `dvipng` en el `PATH` (probado con TeX Live 2026). GacerTex también busca `latexmk.exe` en
  `C:\texlive\<año>\bin\windows`.

### Instalación desde el repositorio

Todavía no hay instalador ni release precompilada: si partes del repositorio hay que compilarlo con
Blood. Con los requisitos anteriores instalados:

```powershell
git clone https://github.com/PedroTomasAgudiez/Gacertex.git
cd Gacertex

blood check
blood test                                   # 106 pruebas (incluye compilación real con TeX Live)
blood build gacertex.main -o build\gacertex.exe
.\build\gacertex.exe                         # o: blood run gacertex.main
```

La primera ejecución copia las fuentes incluidas (`assets/fonts`) a
`%LOCALAPPDATA%\GacerTex\fonts`, de modo que después puedes lanzar el ejecutable desde cualquier
directorio. Si las fuentes no se encuentran, se usan `Segoe UI Variable` y `Cascadia Mono`. Los
ajustes se guardan en `%APPDATA%\GacerTex\settings.conf`, las plantillas propias en
`%APPDATA%\GacerTex\templates` y la caché de compilación, miniaturas y fórmulas en
`%LOCALAPPDATA%\GacerTex`.

Abre `examples/articulo.tex` desde la portada o con `.\build\gacertex.exe --open examples\articulo.tex --compile`
para ver el flujo completo, o `examples/formulas.tex` (por ejemplo con `--formula`) para probar la
vista previa de fórmulas en vivo.

### Uso

- **Portada**: *Nuevo documento* crea un documento con la plantilla predeterminada (`Default.tex`);
  *Abrir archivo* usa el diálogo nativo de Windows; las filas de *Documentos recientes* reabren el
  archivo.
- **Plantillas**: en el menú *Plantillas* están las tres integradas y tus plantillas propias.
  *Guardar como plantilla* pide un nombre y guarda el documento actual en
  `%APPDATA%\GacerTex\templates`; *Abrir carpeta de plantillas* la muestra en el Explorador para
  editar, renombrar o borrar tus `.tex`.
- **Hoja de menú reubicable**: por defecto asoma 32 px abajo; al pasar el ratón crece a 56 px y al
  hacer clic se despliega ocupando ~68 % de la ventana, dejando visible el resto (atenuado), con
  filas numeradas y animación escalonada. En *Personalización → Posición del menú* puedes cambiarla
  a una barra superior o a un riel lateral izquierdo que se ensancha como panel al hacer clic. Un
  clic en la zona visible o `Esc` la cierran:
  `01 Nuevo documento · 02 Abrir archivo · 03 Guardar · 04 Compilar · 05 Exportar PDF ·
  06 Plantillas · 07 Motor · 08 Idioma · 09 Personalización`.
- **Personalización**: *Menú → Personalización* agrupa las opciones estéticas:
  `01 Tema · 02 Posición del menú · 03 Colores del tema`. *Colores del tema* abre el editor de
  paleta: elige *Papel* o *Tinta* (la pestaña activa cambia también el tema de la ventana), selecciona
  uno de los ocho roles (Fondo, Papel, Tinta, Texto secundario, Líneas, Menú · fondo, Menú · texto o
  Acento), mueve los deslizadores R/G/B o escribe un HEX válido en el campo; el cambio se aplica al
  instante y se guarda solo. Las pestañas con `*` indican qué tema tiene colores propios y
  *Restablecer tema* vuelve a la paleta original del tema activo.
- **Editor**: el botón *Esquema* abre o cierra el índice de secciones; hacer clic en una línea del
  editor coloca el cursor y arrastrar selecciona texto. Al escribir o saltar a una línea, el
  editor se desplaza para mantener visible el cursor. Escribir `$`, `$$`, `\(` o `\[` completa el
  cierre automáticamente. Escribir `\` abre el autocompletado de comandos; `Tab`/`Enter` aceptan la
  sugerencia y `Esc` lo cierra. Si el cursor está dentro de una fórmula, aparece una pestaña
  flotante con su prerrender; se oculta al salir de la fórmula, abrir el menú o perder el foco del
  editor.
- **División de paneles**: arrastra la línea vertical entre el editor y la vista previa para
  cambiar el reparto de anchura; se mantiene entre 28 % y 72 % para que ambos paneles sigan siendo
  utilizables.
- **Vista previa**: `−` y `+` cambian el zoom en pasos del 15 % (hasta 400 %); con más del 100 %
  puedes arrastrar la página horizontalmente o usar un gesto horizontal del trackpad; hacer clic en
  el porcentaje restablece el 100 % (ajuste al ancho). La calidad de rasterizado sube con el zoom.
  El botón *SyncTeX* hace búsqueda directa desde la línea del cursor; un clic sin arrastrar sobre
  la página hace búsqueda inversa hacia la línea fuente.
- **Atajos**: `Ctrl+N` nuevo, `Ctrl+O` abrir, `Ctrl+S` guardar y recompilar, `Ctrl+Enter`
  compilar, `Ctrl+Z`/`Ctrl+Y` deshacer/rehacer, `Ctrl+C`/`X`/`V`/`A` portapapeles, `Esc` cerrar el
  menú.
- **Exportar PDF** copia el PDF compilado junto al `.tex` con el mismo nombre.
- Si el documento tiene cambios sin guardar, las acciones que lo reemplazarían muestran el aviso
  «Guarda los cambios antes de continuar».

### Cómo está hecho

- `main.blood`: bucle propio sobre `ui.Scene`/`ui.Window` (necesario para subir páginas PDF a la
  GPU y alternar el tema nativo), reloj de pared para los temporizadores, desplazamiento del editor
  hasta el cursor, hilo de renderizado de fórmulas y flags de desarrollo.
- `state.blood`: `State`, `Msg`, `MenuAction`, la función pura `app_on`, el modelo del editor
  (selección, teclado, portapapeles, esquema, SyncTeX), `sync_formula_preview` y
  `reveal_editor_caret`.
- `views.blood`: dibujo declarativo (cabecera, portada, hoja/panel de menú reubicable, paneles,
  esquema, pestaña flotante de fórmula, vista previa, diagnósticos, avisos).
- `editor_view.blood` + `editor_core.blood`: editor de código propio (filas ajustadas, números de
  línea, resaltado por tokens, selección y cursor) y matemáticas puras de ajuste/cursor sobre
  `ui.doc.Document`.
- `latex_syntax.blood` + `latex_outline.blood` + `latex_math.blood`: tokenizador LaTeX, analizador
  de secciones y detector de tramos matemáticos (`$…$`, `$$…$$`, `\(…\)`, `\[…\]` y entornos) con
  generación del documento TeX independiente para cada fórmula.
- `formula_render.blood`: renderizado en segundo plano con `latex` + `dvipng` en un hilo propio,
  subida a la GPU y caché de PNG transparentes en `%LOCALAPPDATA%\GacerTex\formula\cache`.
- `effects.blood`: fuentes, preferencias, diálogos nativos (`ui.desktop`), guardar/abrir/exportar,
  compilación síncrona con `latexmk`, compilación automática al guardar, rasterizado con
  `pdftoppm` + `image.decode` + subida GPU y SyncTeX (`synctex view`/`edit`).
- `theme.blood` + `theme_colors.blood`, `i18n.blood`, `latex_engine.blood`, `latex_log.blood`,
  `latex_templates.blood`, `settings.blood`: paletas y tipografía, modelo de colores propios (roles,
  HEX y paleta derivada), textos ES/EN, argumentos de `latexmk`/SyncTeX/`latex`/`dvipng`,
  analizador de registros, plantillas y códec de preferencias.

El ejecutable se enlaza con `/SUBSYSTEM:WINDOWS` (`package.blood`), así que al abrirlo no aparece
ninguna ventana de consola de cmd.

Pruebas: `ui_tests.blood` conduce la interfaz real sin ventana (`ui.FakeShell` + `ui.OutlineText`)
y `integration_tests.blood` compila documentos reales con TeX Live en directorios temporales y
comprueba guardado, compilación, SyncTeX de ida y vuelta y rasterizado de fórmulas.

#### Flags de desarrollo

`--shot <png>` (captura y sale), `--open <tex>`, `--compile`, `--outline`, `--formula` (coloca el
cursor en una fórmula para la captura), `--complete` (abre el autocompletado al final del
documento), `--menu`, `--templates`, `--positions` (abre el selector de posición del menú),
`--customize` (abre Personalización), `--colors` (abre los colores del tema),
`--menu-pos <bottom|top|left>` (ancla el menú en ese borde), `--ink`, `--en`, `--fresh` (ignora los
ajustes guardados), `--hover <x> <y>` (simula el puntero para capturas), `--zoom <pct>` y
`--pan <pt>` (vista previa ampliada). Se usaron para generar las imágenes de `docs/screenshots`.

### Estado y siguientes pasos

GacerTex está en desarrollo (v0.3.0). Esta versión cubre el editor avanzado (resaltado LaTeX con
números de línea, esquema de secciones, vista previa de fórmulas en vivo, compilación automática al
guardar y SyncTeX bidireccional), la compilación, los diagnósticos y la vista previa con la
estética editorial. Siguiente paso previsto: proyectos multi-archivo (`\input`/`\include` y varios
documentos por carpeta).

### Créditos y licencia

- Código bajo licencia [GPL-3.0-only](LICENSE) (GNU General Public License v3.0, solo esa
  versión).
- Blood y `pkg/ui` se usan bajo su licencia MIT; las tipografías incluidas **Inter Tight** y
  **JetBrains Mono** siguen bajo SIL Open Font License 1.1 (licencias en `assets/fonts/`).
- Icono de la aplicación: `\mathbb{G}` (AMS blackboard bold) sobre una ficha de papel.
- Construido con [Blood](https://github.com/anomalyco/blood).

---

## English

GacerTex is a LaTeX editor for Windows with an editorial interface: tightly tracked Inter Tight
type, a paper-and-ink palette (fully customizable), 1 px hairlines, a menu sheet that peeks and
grows on hover (and can be docked at the bottom, top or as a left sidebar), and a recent documents
list with hover thumbnails. The whole program is written in Blood and draws its window
with Direct3D 12 and DirectWrite (`pkg/ui`); there is no Electron or webview.

### Features

- **LaTeX command autocomplete**: typing `\` opens a floating list of recommended commands next to
  the caret; typing further filters by prefix and, inside math, prioritizes math commands such as
  `\frac`, `\sqrt`, `\sum` or `\int`. `↑`/`↓` move the selection, `Tab` or `Enter` accept, `Esc`
  closes, and clicking a row also accepts. Some commands insert braces with the caret inside, such
  as `\begin{}`, `\frac{}{}` or `\sqrt{}`.
- **LaTeX code editor with syntax highlighting**: line numbers, highlighting for commands,
  braces, math and comments, soft wrap, mouse selection, clipboard (`Ctrl+C`/`X`/`V`/`A`) and
  undo/redo (`Ctrl+Z`/`Ctrl+Y`). Typing `$`, `$$`, `\(` or `\[` automatically inserts the matching
  closer (`$`, `$$`, `\)`, `\]`) with the caret in between; typing `$` skips over the inserted
  closer, and a second `$` on the empty pair turns it into display math. The *Outline* button in
  the editor header opens the section outline; clicking an entry jumps to that line and scrolls
  the editor to reveal it.
- **Live formula preview**: while editing inside a LaTeX formula (`$…$`, `$$…$$`, `\(…\)`,
  `\[…\]` or environments such as `equation`, `align`, `gather`, `multline`, `eqnarray` or
  `displaymath`) a floating tab appears next to the formula with a prerender of how it will look.
  It compiles with `latex` + `dvipng` in the background after a short pause, caches the result and
  draws it on a small light paper slip in both themes. Incomplete formulas show “Incomplete
  formula”; missing TeX Live shows “No TeX Live”. The tab is visible only while the editor is
  focused and the caret stays inside the formula.
- **Editor + preview** in two panes: write on the left, see the compiled page on the right, with
  page navigation and zoom from 45 % to 400 %. Drag the divider between the panes with the mouse
  to give more room to the editor or the preview. 100 % fits the page to the pane width; beyond
  that the page can be dragged with the mouse (or scrolled horizontally with a trackpad/wheel) and
  a thin bar shows the visible slice. Clicking the percentage returns to 100 %.
- **`latexmk` builds and build on save**: defaults to `latexmk -pdf` (pdflatex with UTF-8/T1),
  tested with Spanish text (accents, ñ, `¿¡`, angle quotes and Spanish `babel`). Switch to
  `latexmk -xelatex` or `latexmk -lualatex` from the menu. Saving a document with TeX Live
  available rebuilds automatically and refreshes diagnostics and preview.
- **Two-way SyncTeX**: with a saved, compiled document, the *SyncTeX* button in the preview header
  jumps to the page matching the caret line (forward search); clicking the preview page moves the
  caret to the matching source line (inverse search) and reveals it in the editor.
- **Clickable diagnostics**: the LaTeX transcript is parsed for errors (`file:line: message`),
  `!` errors and warnings (references, overfull/underfull boxes). Clicking a row moves the editor
  caret to that line and scrolls the editor to reveal it.
- **Bilingual and custom templates**: article, report and letter, in Spanish or English following
  the active language. Use *Templates → Save as template* to save the current document as a custom
  template; your `.tex` files live in `%APPDATA%\GacerTex\templates` and appear in the same
  templates sheet for one-click new documents. *Open templates folder* opens that folder in
  Explorer.
- **Customization**: all aesthetic options live under *Menu → Customization*:
  - **Theme**: switches between *Paper* (light) and *Ink* (dark). The bar and the expanded menu use
    the active theme's inverted contrast (black in Paper, light grey in Ink). It can also be
    switched from the home header and is remembered between sessions.
  - **Menu position**: docks the menu at the **bottom** (default), the **top** or as a **left
    sidebar**. The bar peeks from that edge and unfolds on click, and the open menu adapts to each
    orientation.
  - **Theme colors**: a customizer with *Paper* and *Ink* tabs to freely choose eight colors per
    theme: background, paper, ink, secondary text, hairlines, menu background, menu text and math
    accent. Adjust them with R/G/B sliders or by typing a HEX code (`#RRGGBB`, `RRGGBB` or `#RGB`),
    with live preview; the remaining shades (dimmed text, menu hairlines, syntax colors, shadows)
    are derived automatically. *Reset theme* restores the built-in palette for the active theme and
    everything is saved in `settings.conf`.
- **Bilingual UI**: every label and template switches between Spanish and English instantly.
- **Recent documents with thumbnails**: the home view lists recent files; hovering a row reveals
  the first-page thumbnail and turns its hairline to ink.
- **Persistent settings** (including custom Paper and Ink colors, `colors_paper` and `colors_ink`)
  in `%APPDATA%\GacerTex\settings.conf`; build cache, thumbnails and font cache live under
  `%LOCALAPPDATA%\GacerTex`.

### Requirements

- Windows 10/11 x86-64.
- [Blood](https://github.com/anomalyco/blood) 0.0.30 or newer with LLVM/Clang and the MSVC/Windows
  SDK libraries (see [docs/windows-bootstrap.md](https://github.com/anomalyco/blood/blob/dev/docs/windows-bootstrap.md)).
  The Blood installer places it in `%LOCALAPPDATA%\Programs\Blood` and adds `bin` to `PATH`; open a
  new terminal after installing it.
- [TeX Live](https://tug.org/texlive/) with `latexmk`, `pdftoppm`, `pdfinfo`, `synctex`, `latex`
  and `dvipng` on `PATH` (tested with TeX Live 2026). GacerTex also probes
  `C:\texlive\<year>\bin\windows`.

### Install from the repository

There is no installer or prebuilt release yet: when starting from the repository you build it with
Blood. With the requirements above installed:

```powershell
git clone https://github.com/PedroTomasAgudiez/Gacertex.git
cd Gacertex

blood check
blood test                                   # 106 tests (includes real TeX Live compilation)
blood build gacertex.main -o build\gacertex.exe
.\build\gacertex.exe                         # or: blood run gacertex.main
```

On first launch the bundled fonts (`assets/fonts`) are copied to
`%LOCALAPPDATA%\GacerTex\fonts`, so the executable can later be started from any directory. If no
font files are found, `Segoe UI Variable` and `Cascadia Mono` are used instead. Settings live in
`%APPDATA%\GacerTex\settings.conf`, custom templates in `%APPDATA%\GacerTex\templates`, and the
build, thumbnail and formula caches in `%LOCALAPPDATA%\GacerTex`.

Open `examples/articulo.tex` from the home view, or run
`.\build\gacertex.exe --open examples\articulo.tex --compile`, to see the full flow, or
`examples/formulas.tex` (for instance with `--formula`) to try the live formula preview.

### Usage

- **Home**: *New document* starts from the default template (`Default.tex`); *Open file* uses the
  native Windows dialog; *Recent documents* rows reopen their file.
- **Templates**: the *Templates* menu lists the three built-ins plus your own templates. *Save as
  template* asks for a name and saves the current document into `%APPDATA%\GacerTex\templates`;
  *Open templates folder* shows it in Explorer so you can edit, rename or delete your `.tex` files.
- **Relocatable menu sheet**: by default it peeks 32 px at the bottom; on hover it grows to 56 px
  and on click it unfolds to cover about 68 % of the window, leaving the rest visible (dimmed),
  with numbered rows and a staggered entrance. Under *Customization → Menu position* you can move
  it to a top bar or to a left rail that widens into a sidebar panel when clicked. Clicking the
  visible area or pressing `Esc` closes it:
  `01 New document · 02 Open file · 03 Save · 04 Typeset · 05 Export PDF · 06 Templates ·
  07 Engine · 08 Language · 09 Customization`.
- **Customization**: *Menu → Customization* groups the aesthetic options:
  `01 Theme · 02 Menu position · 03 Theme colors`. *Theme colors* opens the palette editor: pick
  *Paper* or *Ink* (the active tab also switches the window theme), select one of the eight roles
  (Background, Paper, Ink, Secondary text, Hairlines, Menu · background, Menu · text or Accent),
  drag the R/G/B sliders or type a valid HEX code in the field; changes apply instantly and save
  automatically. Tabs marked with `*` have custom colors, and *Reset theme* restores the built-in
  palette for the active theme.
- **Editor**: the *Outline* button toggles the section outline; clicking in the editor places the
  caret and dragging selects text. Typing or jumping to a line scrolls the editor to keep the
  caret visible. Typing `$`, `$$`, `\(` or `\[` auto-closes the math delimiter. Typing `\` opens
  command autocomplete; `Tab`/`Enter` accept the suggestion and `Esc` closes it. When the caret is
  inside a formula, a floating preview tab appears with its prerender; it hides when leaving the
  formula, opening the menu or blurring the editor.
- **Pane divider**: drag the vertical line between the editor and the preview to change the width
  split; it stays between 28 % and 72 % so both panes remain usable.
- **Preview**: `−` and `+` change zoom in 15 % steps (up to 400 %); past 100 % you can drag the page
  horizontally or use a horizontal trackpad gesture; clicking the percentage resets to 100 % (fit
  to pane width). Raster resolution follows the zoom so text stays sharp. The *SyncTeX* button does
  forward search from the caret line; a plain click on the page does inverse search to the source
  line.
- **Shortcuts**: `Ctrl+N` new, `Ctrl+O` open, `Ctrl+S` save and rebuild, `Ctrl+Enter` typeset,
  `Ctrl+Z`/`Ctrl+Y` undo/redo, `Ctrl+C`/`X`/`V`/`A` clipboard, `Esc` close menu.
- **Export PDF** copies the compiled PDF next to the `.tex` with the same name.
- Replacing a document with unsaved changes is refused with the notice “Save your changes before
  continuing”.

### How it is built

- `main.blood`: a custom loop over `ui.Scene`/`ui.Window` (needed to upload PDF pages to the GPU
  and switch the native theme), a wall clock for timers, editor caret scrolling, the formula
  renderer thread and development flags.
- `state.blood`: `State`, `Msg`, `MenuAction`, the pure `app_on` update, the editor model
  (selection, keyboard, clipboard, outline, SyncTeX), `sync_formula_preview` and
  `reveal_editor_caret`.
- `views.blood`: declarative drawing (header, home, relocatable menu sheet/sidebar, panes, outline,
  floating formula tab, preview, diagnostics, toast).
- `editor_view.blood` + `editor_core.blood`: custom code editor (wrapped rows, line numbers,
  token highlighting, selection and caret) plus pure wrap/caret math over `ui.doc.Document`.
- `latex_syntax.blood` + `latex_outline.blood` + `latex_math.blood`: LaTeX tokenizer, section
  outline parser and math-span detector (`$…$`, `$$…$$`, `\(…\)`, `\[…\]` and environments) with
  standalone TeX document generation for each formula.
- `formula_render.blood`: background `latex` + `dvipng` rendering on a dedicated thread, GPU
  upload and a transparent PNG cache under `%LOCALAPPDATA%\GacerTex\formula\cache`.
- `effects.blood`: fonts, preferences, native dialogs (`ui.desktop`), save/open/export, synchronous
  `latexmk` builds, build on save, `pdftoppm` + `image.decode` + GPU upload rasterization and
  SyncTeX (`synctex view`/`edit`).
- `theme.blood` + `theme_colors.blood`, `i18n.blood`, `latex_engine.blood`, `latex_log.blood`,
  `latex_templates.blood`, `settings.blood`: palettes and typography, custom color model (roles,
  HEX and derived palette), ES/EN strings, `latexmk`/SyncTeX/`latex`/`dvipng` arguments, log
  parser, templates and preferences codec.

The executable links with `/SUBSYSTEM:WINDOWS` (`package.blood`), so opening it never spawns a cmd
console window.

Tests: `ui_tests.blood` drives the real UI headlessly (`ui.FakeShell` + `ui.OutlineText`) and
`integration_tests.blood` compiles real documents with TeX Live in temporary directories and checks
saving, builds, two-way SyncTeX and formula rasterization.

#### Development flags

`--shot <png>` (capture and exit), `--open <tex>`, `--compile`, `--outline`, `--formula` (place the
caret inside a formula for the capture), `--complete` (open autocomplete at the end of the
document), `--menu`, `--templates`, `--positions` (open the menu position picker), `--customize`
(open Customization), `--colors` (open Theme colors), `--menu-pos <bottom|top|left>` (dock the menu
on that edge), `--ink`, `--en`, `--fresh` (ignore saved preferences), `--hover <x> <y>` (simulate
the pointer for captures), `--zoom <pct>` and `--pan <pt>` (zoomed preview). They were used to
produce `docs/screenshots`.

### Status and roadmap

GacerTex is in development (v0.3.0). This version covers the advanced editor (LaTeX highlighting
with line numbers, section outline, live formula preview, build on save and two-way SyncTeX),
builds, diagnostics and preview with the editorial look. Planned next: multi-file projects
(`\input`/`\include` and several documents per folder).

### Credits and license

- Code under the [GPL-3.0-only](LICENSE) license (GNU General Public License v3.0, version 3
  only).
- Blood and `pkg/ui` are used under their MIT license; bundled fonts **Inter Tight** and
  **JetBrains Mono** remain under the SIL Open Font License 1.1 (licenses in `assets/fonts/`).
- Application icon: `\mathbb{G}` (AMS blackboard bold) on a paper tile.
- Built with [Blood](https://github.com/anomalyco/blood).
