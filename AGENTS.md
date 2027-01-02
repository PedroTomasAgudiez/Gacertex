# GacerTex

Native Windows LaTeX editor written in Blood (`package.blood` + `.blood` files). Editorial UI
with Inter Tight display type, six built-in customisable themes (Paper, Ink, Manuscript,
Chalkboard, Blueprint, Espresso), named saved themes, a relocatable menu sheet (bottom, top or
left sidebar) that peeks and expands on hover/click, and recent documents with hover thumbnails.
All aesthetic options live under the *Personalización* / *Customization* sheet
(`SheetView.Customize`).

## Workflow

- Run `blood check` and `blood test` after edits. `blood test` includes real TeX Live integration
  tests in `integration_tests.blood` (takes ~20 s), including a SyncTeX forward/inverse round trip
  and real `latex` + `dvipng` formula rasterization.
- `blood lint` must stay at 0 findings (all catch arms name their failures).
- Build: `blood build gacertex.main -o build\gacertex.exe` (run from the repo root so
  `assets/fonts` is found; fonts are also cached under `%LOCALAPPDATA%\GacerTex\fonts`).
- Headless UI tests live in `ui_tests.blood` (`ui.FakeShell` + `ui.OutlineText`).

## Layout

| File | Role |
|---|---|
| `main.blood` | window bootstrap, `ui.Scene` loop, wall-clock ticks, caret scroll reveal, editor scroll mirror, formula render thread slot, dev flags (`--shot`, `--open`, `--compile`, `--outline`, `--log`, `--formula`, `--complete`, `--menu`, `--templates`, `--positions`, `--customize`, `--themes`, `--save-theme`, `--colors`, `--theme`, `--menu-pos`, `--ink`, `--en`, `--fresh`, `--hover`, `--zoom`, `--pan`) |
| `state.blood` | `State`, `Msg`, `MenuAction`, `MenuPos`, `ThemeEditorState`, `ThemeSaveState`, pure `app_on` update, editor input/selection/clipboard model + math delimiter auto-close (`editor_type_text`), command completion state/acceptance, automatic environment end mirroring (`sync_begin_end`), compile log state/toggle/copy and `compile_log_height`, menu docking/content-size helpers, Customization/Themes/ThemeColors/SaveTheme sheet flow, active built-in/saved theme resolution (`active_theme_colors`, `active_theme_palette`, `active_theme_is_dark`), theme color editing and save/delete/apply of saved themes, draggable editor/preview split, custom/built-in template sheet and position-picker state, outline and SyncTeX dispatch, `sync_formula_preview`, `reveal_editor_caret`, diagnostics jump |
| `views.blood` | pure draw: header, home/recent list, relocatable menu sheet/left sidebar, Personalización sheet, menu position picker, themes gallery with color strips and saved rows, save-theme form, theme color customizer (role list, RGB sliders, hex field), editor/preview panes + draggable splitter, collapsible build-log dropdown in the editor header, outline panel, floating formula tab, command completion popup, diagnostics, toast |
| `editor_view.blood` / `editor_core.blood` | custom syntax-highlighted code editor view (rows, gutter, selection, caret, pointer/key input) and pure wrap/caret/offset math over `ui.doc.Document` |
| `latex_syntax.blood` / `latex_outline.blood` / `latex_math.blood` / `latex_completions.blood` / `latex_log.blood` | pure LaTeX lexer (`SynToken`, math/comments/braces/commands), section outline parser, math-span scanner and standalone formula TeX wrapper, command and environment-name completion catalogs/context/filter (`filter_for_context`, `filter_env_completions`); log diagnostics parser and `log_display_lines` viewer rows |
| `formula_render.blood` | background `latex` + `dvipng` worker thread (`RenderSlot`, `FormulaRenderJob`), PNG upload and cache under `%LOCALAPPDATA%\GacerTex\formula\cache` |
| `effects.blood` | fonts, preferences, native dialogs (`ui.desktop`), save/open/export, custom template load/save/open-folder (`%APPDATA%\GacerTex\templates`), build on save, `compile_now` (captures `compile_log` plus parsed diagnostics), `rasterize_now`, thumbnail cache, SyncTeX `view`/`edit` (`sync_forward_now`, `sync_inverse_now`) |
| `theme.blood` / `theme_colors.blood` / `i18n.blood` | six built-in theme kinds and palettes (Paper, Ink, Manuscript, Chalkboard, Blueprint, Café), `palette_for` derived from `ThemeCustom`, type scale, layout constants (sheet height/width, left rail), syntax colors, formula slip colors, face slots; `ThemeColors`/`ColorRole` roles, hex parse/format, built-in defaults and per-theme custom palettes, `SavedTheme` names/colors/limits/sanitising and codec; Spanish/English strings |
| `latex_engine.blood` / `latex_log.blood` / `latex_templates.blood` / `settings.blood` | pure latexmk/SyncTeX args, log parser, bilingual templates, prefs codec (`menu=`, `colors_<tema>=`, `saved=<name>\t<colors>`, `active_theme=`, `active_colors=`, `recent=`) |
| `assets/fonts/` | bundled Inter Tight + JetBrains Mono (SIL OFL, licenses alongside) |
| `assets/gacertex.ico` / `assets/gacertex.png` / `assets/social-preview.png` | multi-size Windows app icon, 512 px README header PNG and 1280x640 GitHub social-preview card (blackboard-bold `\mathbb{G}` on a paper tile), embedded through `package.blood` `windows` metadata |

## Conventions

- Draw functions are pure: no I/O or state mutation. Update (`app_on`) only sets flags on `State`;
  `run_effects` performs I/O, process spawns and image uploads between frames.
- Never drop errors silently: catch arms name `std.sys.IoError`, `std.Malformed`,
  `image.Error.*` or `ui.desktop.Error.*`.
- Use the owner packages (`ui`, `ui.tokens`, `ui.doc`, `ui.authority`, `ui.desktop`, `image`, `motion`)
  instead of duplicating helpers.
- UI strings go through `i18n.blood`; colors and type sizes through `theme.blood`.
- New aesthetic customization options belong under the *Personalización* sheet
  (`SheetView.Customize`), persist in `settings.blood`, and use `theme.blood` / `theme_colors.blood`
  instead of hardcoded colors.
