# Changelog

All notable changes to **kiro-keybindings** are documented here.


## 2027.01.01

### What Changed
- **COSMIC:** Super + Ctrl + S shows the keys of the COSMIC desktop (package `kiro-cosmic-keybindings`).
- **The overview has its own icon in the dock** on COSMIC and other Wayland desktops, instead of a blank one.
- **Nothing is cut off on small screens on COSMIC.**

### Technical Details
- `cosmic` in `DESKTOP_SHEETS`: the user's `~/.config/cosmic/keybindings.txt`, or the packaged sheet. Checked on COSMIC 1.12.
- `setDesktopFileName`: Qt used `main.py` as the window's app id.
- `minimumWidth` 1180, or the screen width minus 60 when that is smaller.

### Files Modified
- `usr/share/kiro-keybindings/main.py`, `Cheatsheet.qml`

## 2026.12.28

### What Changed
- **One window only.** Pressing Super + Ctrl + S again no longer opens a second overview next to the first (Erik). The open one closes and the new one
  opens on the workspace you are on.

### Technical Details
- `replace_running()`: the process number is in `$XDG_RUNTIME_DIR/kiro-keybindings.pid`; a new start ends the previous one after checking that
  the number still belongs to kiro-keybindings. A lock on the file keeps a held key from leaving two. Not used with `--shot`.

### Files Modified
- `usr/share/kiro-keybindings/main.py`, `CHANGELOG.md`

## 2026.12.19

### What Changed
- **xmonad is detected.** The new kiro-xmonad edition's cheatsheet (`~/.config/xmonad/keybindings.txt`) opens on
  Super+Ctrl+S.

### Technical Details
- `WM_MAP` key `xmonad-x86_64-l`: the running WM is the user's compiled `~/.cache/xmonad/xmonad-x86_64-linux`, and
  `pgrep -x` matches the kernel's 15-character process name, so a plain `xmonad` key would never match.

### Files Modified
- `usr/share/kiro-keybindings/main.py`

## 2026.12.15

### What Changed
- **The sheet fits small screens.** It always opened at 1440x820, so on a 1280x800 screen (found in a KiroTux
  awesome VM) it sat at -80,-10 and the left column was cut off. The window is now never larger than the monitor
  it opens on; screens that are big enough keep the old size. Where it opens is unchanged.

### Technical Details
- `Cheatsheet.qml` `Component.onCompleted`: width/height are capped to `Screen.width - 60` / `Screen.height - 60`
  (room for a bar) before the existing centering, so the window is centred inside the monitor. The body is already a
  `ScrollView`, so cards scroll instead of being clipped. Skipped for `--shot`: the offscreen screen is tiny.
- Checked under Xvfb: 1280x800 gives 1220x740 at 30,30 with all three columns visible; 1920x1080 keeps 1440x820.

### Files Modified
- `usr/share/kiro-keybindings/Cheatsheet.qml`
- `CHANGELOG.md`

## 2026.12.06

### What Changed
- **GNOME shows its own sheet** (from kiro-gnome-keybindings).
- **Cinnamon shows its own sheet** (from kiro-cinnamon-keybindings; X11 and Wayland report `X-Cinnamon`).
- **MATE shows its own sheet** (from kiro-mate-keybindings), like Budgie.
- **Budgie shows its own sheet.** Budgie 10.10 runs on labwc, so the sheet opened the kiro-labwc keys there. A
  Budgie session is now recognised first and shows the Budgie sheet from kiro-budgie-keybindings.

### Technical Details
- `main.py`: `_is_budgie()` (`XDG_CURRENT_DESKTOP` contains Budgie, or `budgie-panel` runs) is checked before the
  compositor list; the sheet is `~/.config/budgie-desktop/keybindings.txt`, else the packaged
  `/usr/share/kiro-budgie-keybindings/keybindings.txt` (users created before the package was installed).
- Checked on a Budgie session: title "budgie-desktop", the Kiro keys plus Budgie's own section.
- The Budgie check became a small `DESKTOP_SHEETS` table (XDG_CURRENT_DESKTOP word -> config dir, packaged sheet):
  budgie, mate, x-cinnamon, gnome. Budgie is listed first: its sessions can also name GNOME.

### Files Modified
- `usr/share/kiro-keybindings/main.py`

## 2026.12.03

### What Changed
- Comment no longer names kiro-hyprland-noctura: kiro-hyprland-noctura is retired (never an official edition; packages and repos deleted).

### Technical Details
- Comment-only change in `main.py`; rides along with the next real update, no rebuild needed.

### Files Modified
- `usr/share/kiro-keybindings/main.py`

## 2026.10.17

### What Changed
- **The PDF button works without a Chromium browser.** PDFs were printed by a headless Chromium-family browser,
  but a normal Kiro install has only Firefox, so the PDF button failed with "no Chromium-family browser found".
  PDFs are now made with WeasyPrint, which the package depends on. A Chromium browser is still used when
  WeasyPrint is missing.
- Key combos no longer wrap onto two lines in the PDF, and long rows keep a gap before their description.

### Technical Details
- `exporter.py`: new `render_pdf_weasyprint()` imports `weasyprint` lazily and returns False when it isn't
  installed; `export()` tries it first, then falls back to `find_browser()` + `render_pdf()`. Print CSS gains
  `.keys { flex-wrap: nowrap; white-space: nowrap; }` and a `.desc` left padding (WeasyPrint's flexbox ignores
  `gap`/`flex-shrink` here). Tested in the niri QEMU VM (kiro-niri-noctalia, Firefox only): 3-page PDF in ~5 s.
- Headless Vivaldi hung until the 60 s timeout in that VM, another reason not to rely on a browser.

### Files Modified
- `usr/share/kiro-keybindings/exporter.py`
- `CLAUDE.md`

## 2026.10.10

### What Changed
- **niri editions show their own keybindings.** For niri the viewer always opened `~/.config/niri/keybindings.txt`,
  but every Kiro niri edition (kiro-niri-dms, kiro-niri-noctalia, kiro-ohmyniri) keeps its config and
  `keybindings.txt` in its own `~/.config/<edition>/` folder. It now reads that folder from `NIRI_CONFIG`, which each
  edition's session wrapper exports, the same way Hyprland editions are found through `--config`.

### Technical Details
- New `_niri_config_dir()`: when `niri` runs, take `NIRI_CONFIG` from this process's environment, else from
  `/proc/<niri pid>/environ`; the folder name is the edition. Without `NIRI_CONFIG` it falls back to `niri`
  (upstream's `~/.config/niri/`). Tested with kiro-niri-dms, kiro-ohmyniri (`~/` path) and no variable.

### Files Modified
- `usr/share/kiro-keybindings/main.py`

## 2026.09.28

### Miracle mapping removed

**What Changed.** Removed the `miracle-wm` process-to-config mapping. Miracle has been dropped from
Kiro: `mir` broke on the boost 1.92 soname bump and can no longer be rebuilt (its `wlcs` build
dependency is gone), so `miracle-wm-git`, `mir` and `kiro-miracle` left nemesis_repo and ATT.

**Technical Details.** One dict entry and its comment. Detection of every other desktop is unchanged.

**Files Modified.**
- `usr/share/kiro-keybindings/main.py`

### Pin ruff to the classic rule set

**What Changed.** Added `ruff.toml` (same as ATT's). ruff 0.16 widened its implicit rule set, so the
global pre-commit hook began failing `up.sh` on untouched code (BLE001, PLW1510, I001...).

**Technical Details.** `select = ["E4", "E7", "E9", "F"]`, `line-length = 120`, `E402` ignored for
`gi.require_version()`. No code changes needed; `ruff check .` passes.

**Files Modified.**
- `ruff.toml` (new)

## 2026.07.18

### What Changed
- **Added herbstluftwm (kiro-hlwm) to WM detection.** New `WM_MAP` entry
  `"herbstluftwm": "herbstluftwm"` so the cheatsheet auto-detects the running
  herbstluftwm process and renders `~/.config/herbstluftwm/keybindings.txt`.
  Part of standing up the kiro-hlwm edition via `/kiro-create-x11-twm`.
- **Fixed: on X11 tiling WMs the cheatsheet had no border and ignored Escape (and
  all keyboard input).** Reported on `dusk`: pressing Esc did nothing and the window
  floated with no frame. Root cause: the window used `Qt.FramelessWindowHint`, which
  makes Qt tag it `_KDE_NET_WM_WINDOW_TYPE_OVERRIDE`. dwm-family WMs (dusk, chadwm, …)
  treat that as an unmanaged override window — so they never draw a border and never
  give it keyboard focus, leaving both the `Esc`-to-close shortcut and the live-search
  field dead. Frameless is now used only on Wayland TWMs; X11 TWMs get a plain
  `Qt.Dialog` the WM manages (floats it, draws its own border, gives it focus).
  Verified live on `dusk` in the Kiro VM: window now carries dusk's 2px border, the
  search field filters, and Esc closes it.

### Technical Details
- `main.py`: new `appFrameless` context property = `app.platformName() != "xcb" and not is_plasma`.
  Gated on the Qt platform name rather than `XDG_SESSION_TYPE` (which reads `tty` under
  dusk over SSH, unreliable). `xcb` = X11 → managed dialog; Wayland → keep frameless.
- `Cheatsheet.qml`: window `flags` now a three-way choice — Plasma `Qt.Window`
  (decorated), Wayland TWM `Qt.FramelessWindowHint | Qt.Dialog`, X11 TWM `Qt.Dialog`.
- Not yet eyes-on: XFCE (X11 stacking — will now show a titlebar on the dialog, likely
  fine) and the Wayland TWM editions (frameless path unchanged, but untested this pass).

### Files Modified
- `usr/share/kiro-keybindings/main.py`
- `usr/share/kiro-keybindings/Cheatsheet.qml`

## 2026.07.09

### What Changed
- **Per-edition Hyprland detection.** All four Kiro Hyprland editions
  (`kiro-hyprland`, `-dms`, `-noctalia`, `-noctura`) run the same `Hyprland`
  process but are launched with `--config` pointing at their own
  `~/.config/<edition>/` folder, where each ships its `keybindings.txt`. The old
  `WM_MAP` mapped `Hyprland → hypr`, so the app looked in `~/.config/hypr/` and
  found nothing on any of them. Detection now reads the running Hyprland's
  `--config` argument and uses that folder's name, so every edition resolves to
  its own cheatsheet. Verified live on `kiro-hyprland-dms`.

### Technical Details
- New `_hypr_config_dir()` reads `/proc/<pid>/cmdline` of the `Hyprland` process
  (pid via `pgrep -x Hyprland`), parses `--config`/`--config=`, and returns the
  parent dir name of the config file. `detect_wm()` special-cases Hyprland via
  this helper before the generic `WM_MAP` scan; falls back to `hypr` (upstream
  default) when no `--config` is present. `resolve_file()` is unchanged — its
  generic `~/.config/<wm>/keybindings.txt` path already does the right thing.

### Files Modified
- `usr/share/kiro-keybindings/main.py`

## 2026.07.06

### What Changed
- **Added `scroll` and `miracle-wm` to `WM_MAP`.** Both KIROTUX editions already ship a
  `keybindings.txt` but were undetectable. `kiro-scroll` ships **scroll** (PaperWM-style sway
  fork, AUR `sway-scroll`); the installed binary is `scroll` and hardcodes `~/.config/scroll/`.
  `kiro-miracle` is the odd one out — a **Mir-based** tiler (AUR `miracle-wm-git`, vendored into
  `nemesis_repo`); binary and config dir are both `miracle-wm`.

### Files Modified
- `usr/share/kiro-keybindings/main.py`

## 2026.07.01

### What Changed
- **Added niri to `WM_MAP`.** `kiro-niri` and `kiro-ohmyniri` both shipped a
  `~/.config/niri/keybindings.txt`, but the app had no `niri` entry at all — `Super+Ctrl+S` on
  either edition showed "Could not detect a supported desktop or window manager" instead of the
  cheatsheet. One `"niri": "niri"` entry covers both: same process name, same config path,
  regardless of which edition's shell (noctalia vs waybar) is running underneath.
- **Added the other six KIROTUX Wayland editions to `WM_MAP`:** wayfire, sway, river, labwc,
  dwl, mango. Same gap as niri — every one of them already ships a `keybindings.txt`, but none
  were detectable. Verified the actual installed binary names via `pacman -Fl` before wiring
  them: `kiro-sway` ships **swayfx**, whose package installs the binary as `sway` (not
  `swayfx`); `kiro-mango`'s package is `mangowm` (upstream `mangowc`), but the binary is `mango`.
  All seven KIROTUX `keybindings.txt` files parse cleanly with `parser.parse()`.

### Files Modified
- `usr/share/kiro-keybindings/main.py`

## 2026.06.30

### What Changed
- **Export the cheatsheet to HTML / PDF from inside the app.** Added two pill buttons (**HTML**,
  **PDF**) to the header. Each regenerates that format from the *currently displayed*
  `keybindings.txt`, writes it next to the source file, and opens it. Previously the HTML/PDF
  were only ever produced out-of-band by `/kiro-keybindings-all-twms-xfce`, so they went stale
  the moment a binding changed — now the user can regenerate a fresh copy on demand.
- **One source of truth for the render logic.** The HTML template + headless-Chromium PDF
  rendering now live in the shipped app (`exporter.py`). The local `~/.bin/kiro-keybindings-html.py`
  was reduced to a thin shim that imports it, so the template and PDF code can no longer drift
  between the GUI and the batch generator.

### Technical Details
- New `usr/share/kiro-keybindings/exporter.py` — ported from `~/.bin/kiro-keybindings-html.py`.
  Public entry `export(txt_path, fmt, out_dir=None) -> Path` (`fmt` ∈ `html`/`pdf`; pdf renders
  the HTML first then prints it). Writes next to the source txt, falling back to `~/` when that
  dir is read-only (bundled/`--dev` case). Two improvements over the original: the logo is read
  live from `assets/logo.png` and base64-embedded (no more hard-coded data-URI blob that could
  drift from the app logo), and `vivaldi`/`vivaldi-stable` were added to the browser probe list
  (Kiro ships Vivaldi).
- `main.py` — `Backend` now takes the resolved source path; added `exportFinished(bool,str,str)`
  signal, `exportBusy` property, and an `export(fmt)` slot that runs the render in a **daemon
  thread** (house rule: never run a subprocess from a GUI callback) then `xdg-open`s the result.
  New `appShot` context property hides the export UI during `--shot`.
- `Cheatsheet.qml` — two header pills via a `Repeater`, styled like the existing mode toggle;
  disabled + dimmed while `exportBusy`; a bottom toast (wired to `exportFinished`) shows
  "Generating…" then the saved path or the error, auto-clearing after 4.5 s. Hidden when `appShot`.
- `~/.bin/kiro-keybindings-html.py` — now a shim that adds the dev app dir to `sys.path` and
  calls `exporter._cli()`; `kiro-keybindings-all.sh` and `/kiro-keybindings-all-twms-xfce` keep
  working unchanged.
- Verified: shim produces valid HTML (logo embedded) + PDF (`%PDF`, 724 KB) from a real
  `keybindings.txt`; QML loads clean offscreen; both pills render in a live windowed run.

### Files Modified
- `usr/share/kiro-keybindings/exporter.py` (new)
- `usr/share/kiro-keybindings/main.py`
- `usr/share/kiro-keybindings/Cheatsheet.qml`
- `~/.bin/kiro-keybindings-html.py` (→ shim, outside this repo)
- `CLAUDE.md`

### Plasma support: fix the data path + unhide the launcher

#### What Changed
- **The cheatsheet now works on KDE Plasma.** `detect_wm()` already mapped `kwin_wayland`/`kwin_x11`
  to `plasma`, but `resolve_file()` then looked for `~/.config/plasma/keybindings.txt` (TWM-style
  `<wm>` subdir) while kiro-plasma-keybindings ships the file at the `.config` **root**
  (`~/.config/keybindings.txt`) — so the app never found it and exited "no keybindings found".
  Special-cased Plasma to read the root path.
- **Unhid the launcher on Plasma.** The app's `.desktop` carried `NotShowIn=KDE` (a deliberate
  guard while no Plasma data shipped). Now that the path resolves to a real, fully-populated
  `keybindings.txt`, the launcher is surfaced on Plasma too.

#### Technical Details
- `main.py` — `resolve_file()` branches on `wm == "plasma"` to build `~/.config/keybindings.txt`
  (no `<wm>` subdir); all TWMs keep the `~/.config/<wm>/keybindings.txt` path. The existing bundled
  fallback (`<share>/plasma.keybindings.txt`) is untouched.
- `kiro-keybindings.desktop` — removed the `NotShowIn=KDE;` line and its now-stale comment.

#### Files Modified
- `usr/share/kiro-keybindings/main.py`
- `usr/share/applications/kiro-keybindings.desktop`

### Launch-failure popup: enumerate *why* the cheatsheet didn't open

#### What Changed
- **A GUI popup now explains a failed launch instead of dying silently.** When started from a
  global shortcut or `.desktop`, the app's old `stderr` "no keybindings.txt found" message was
  invisible — the app just appeared broken. It now shows a `QMessageBox` listing the concrete
  cause(s): when **no WM is detected** it prints the live `XDG_CURRENT_DESKTOP`/`XDG_SESSION_TYPE`,
  the full list of known compositors it probed, and a hint to add the new env to `WM_MAP`; when a
  WM **is** detected but has no data it names the environment and the exact paths it checked. This
  is aimed squarely at the Wayland TWMs still to be wired — launching the app on a not-yet-supported
  compositor now tells you exactly what's missing.

#### Technical Details
- `main.py` — `resolve_file()` now returns `(path, reasons)`; `reasons` is a list of human-readable
  failure lines built per case (bad `--file`, undetected WM, detected-but-no-file). New
  `show_launch_error(reasons)` pops a `QtWidgets.QMessageBox` (lazy-imported so the success path
  stays on `QGuiApplication`), falling back to `stderr` on a headless box. Verified: enumerated
  reasons for all three cases; `--dev` success path still renders; ruff clean.

#### Files Modified
- `usr/share/kiro-keybindings/main.py`

## 2026.06.29

### What Changed
- **Hyprland is now detected.** Pressing the keybindings launcher under Hyprland reported "no
  keybindings.txt found for this environment" because the WM auto-detection table had no Hyprland
  entry — so it fell through to None even though `~/.config/hypr/keybindings.txt` ships with
  kiro-hyprland. Added the mapping; the cheatsheet now opens on Hyprland boxes.

### Technical Details
- `main.py` `WM_MAP` — added `"Hyprland": "hypr"`. The compositor's process name is `Hyprland`
  (capital H), matched by the existing `pgrep -x` pass; config dir is `hypr`. `XDG_CURRENT_DESKTOP`
  is empty under Hyprland, so the env fallback can't help — process detection is the load-bearing
  path. Verified live on the Hyprland box: `detect_wm()` returns `hypr` and resolves the real file.

### Files Modified
- `usr/share/kiro-keybindings/main.py`

## 2026.06.15

### What Changed
- **Localized the desktop entry.** Added a translated `Comment` and a new `GenericName`
  ("Keyboard Shortcut Reference") in 14 languages (de, fr, nl, es, it, pt_BR, pt, ru, pl, uk,
  zh_CN, ja, tr, cs). Brand `Name` and technical `Keywords` stay English.

### Technical Details
- `usr/share/applications/kiro-keybindings.desktop` — `GenericName=` + `GenericName[xx]=` block
  after `Name=`; `Comment[xx]=` block after `Comment=`. `desktop-file-validate` clean.

### Files Modified
- `usr/share/applications/kiro-keybindings.desktop`

## 2026.06.05

### What Changed
- **Search now matches category names too.** Previously the live filter only searched each binding's
  key combo and description, so typing a section name (e.g. `workspaces`) returned nothing. Now a
  filter that matches a section's name shows that whole section; otherwise it falls back to the
  per-binding combo/description match as before. Case-insensitive substring, so `work` or `multimon`
  also hit their categories.

### Technical Details
- `main.py` — in `Backend.sections`, short-circuit on `self._filter in section["name"].lower()` to
  emit the full section before falling through to the per-binding row filter.

### Files Modified
- `usr/share/kiro-keybindings/main.py`

## 2026.06.02

### What Changed
- **XFCE support in the app's auto-detection.** The cheatsheet now recognizes an XFCE session and
  opens `~/.config/xfce4/keybindings.txt` — the file (and the Ctrl+Super+S launch binding) were
  already shipped in `kiro-xfce`, but the app couldn't find them because its WM table was TWM-only.
  XFCE is a shipped Kiro default, so it now gets the same one-keystroke cheatsheet as the 7 TWMs.
- **`--dev` flag + bundled sample.** `kiro-keybindings --dev` loads a bundled
  `sample.keybindings.txt` (forced, overriding detection — below `--file`), so the app launches on
  *any* box with no generated file and no matching WM. Useful for development, theme work, `--shot`
  gallery renders, and testing on environments the app doesn't yet detect (e.g. a Wayland session).
  The window chip reads `sample (dev)`.
- **Plasma (KDE) support scaffolding — verified on a real Plasma Wayland VM.** App detects
  `kwin_wayland`/`kwin_x11` → `plasma` and runs natively on Wayland (confirmed visually). Ships a
  generic `kiro-keybindings.desktop` so it appears in TWM/XFCE application menus (hidden on Plasma via
  `NotShowIn=KDE` until a `plasma.keybindings.txt` ships — otherwise it's a dead launcher there).
  Resilient data-file lookup: per-user
  `~/.config/<wm>/keybindings.txt` first, else a bundled
  `/usr/share/kiro-keybindings/<wm>.keybindings.txt` (read-only, package-owned — can't drift, no skell).
  **No auto global keybinding is shipped for Plasma** — see the research note below; deferred to a
  future kiro-plasma spin.
- **Light themes + dark/light toggle.** Added seven light themes (Kiro Light, Arc-Light, Nord Light,
  Dracula Light, Gruvbox Light, Catppuccin Latte, Solarized Light) to match the seven dark ones — so
  the swatch row is the same width in both modes and the toggle stays aligned. A monochrome ☾/☀ toggle
  in the header flips the swatch row between the dark and light lists; the choice persists *per mode*
  (`themeDark`/`themeLight`). Motivation: on a light desktop (e.g. default Plasma) the dark cheatsheet
  clashed — now it can match. Modelled on alacritty-tweak-tool's light/dark split.
- **Window decorations per environment.** Frameless on TWMs (correct — they manage their own
  decorations), but a normal **decorated, titled window on Plasma** ("Kiro Keybindings" title + real
  min/max/close + border). A frameless panel on a full desktop read as broken, and KWin was
  half-decorating it inconsistently; requesting proper decorations fixes it. Verified on the VM.

### Technical Details
- `main.py` — added `"xfwm4": "xfce4"` and `"kwin_wayland"/"kwin_x11": "plasma"` to `WM_MAP`.
  `detect_wm()` matches the running process via `pgrep -x`. Parser/QML unchanged (the
  `keybindings.txt` format is identical across environments).
- `main.py` — `--dev` resolves to the bundled sample *before* `detect_wm()` (so it works even when a
  real WM is detected); `resolve_file()` gained a `dev` param + a `/usr/share` bundled fallback after
  the per-user path; the not-found message now hints at `--dev`.
- Plasma launch shortcut research (verified on the VM, kept for the future spin): KDE needs the
  triple format `_launch=KEY,KEY,Name` in `kglobalshortcutsrc` (single-value registers the action but
  binds no key); the key must avoid Plasma defaults (Super+Ctrl+S is taken by "Toggle stylus mode" —
  Super+K is free); on Wayland `kwin` *is* the shortcut daemon, reads the file at session start, and
  **strips `[services]` entries it doesn't know on logout**. Consequence: an additive per-user
  file-injection (e.g. `kwriteconfig6` at login) gets stripped — only `/etc/skel`-before-first-login
  or the kglobalaccel D-Bus API persist. Since Plasma is a not-yet-shipped spin and neither path is
  low-maintenance, the auto-keybinding is **deferred**; the app stays menu-launchable on Plasma.
- Themes: `Cheatsheet.qml` gained the seven light theme dicts, split `themeList` into `darkThemes`/
  `lightThemes` with `activeThemeList` keyed off `appSettings.mode`, and added the ☾/☀ toggle; the
  selected-swatch ring now uses the theme title color (a white ring was invisible on light). Fixed a
  latent bug in `KeyCap.qml`: plain non-modifier keycaps were hardcoded to `#E2E8F0` (a dark-theme
  grey) instead of the theme's `key` palette color — invisible on light backgrounds; now theme-driven.
- Decorations: `main.py` exposes `appDecorated = detect_wm() == "plasma"`; `Cheatsheet.qml` selects
  `Qt.Window` when set, else `Qt.FramelessWindowHint | Qt.Dialog`, and now sets the window `title`.
  The `.desktop` gained `NotShowIn=KDE`.

### Files Modified
- `usr/share/kiro-keybindings/main.py`
- `usr/share/kiro-keybindings/Cheatsheet.qml` (light themes + dark/light toggle)
- `usr/share/kiro-keybindings/KeyCap.qml` (theme-driven plain keycap color)
- `usr/share/kiro-keybindings/sample.keybindings.txt` (new — bundled demo, ships with the package)
- `usr/share/applications/kiro-keybindings.desktop` (new — menu entry + launch-shortcut target)

## 2026.06.01

### What Changed
- Initial version of the **Kiro Keybindings** cheatsheet: a slick PySide6/QML app that
  auto-detects the running tiling window manager, locates that environment's
  `~/.config/<wm>/keybindings.txt`, and renders it as a searchable, color-coded 3-column cheatsheet.
- Goal: turn Kiro's many desktops into a selling point — *"learn any Kiro desktop in one keystroke."*
- **7 live-switchable themes** (Kiro default, Arc-Dark, Nord, Dracula, Gruvbox, Catppuccin, Neon)
  via header swatches; the choice persists across launches (`QSettings`).
- **Mono typographic keycaps** (no button chips) with `rule` category headers.
- The window fills opaque, **edge-to-edge** (no transparent margin) — fixes a transparent border that
  showed under both picom and fastcompmgr (and would affect every WM).
- v1 wired into **ohmychadwm** (Super+K + Learn/Trigger/System menu entries now open this app;
  the old `show-keybindings.sh` is kept in place as a fallback).

### Technical Details
- `main.py` — WM auto-detection (`pgrep -x`, env fallback), arg parsing, `Backend` QObject
  exposing filtered sections to QML; `--theme/--header/--keys` flags; offscreen `--shot PATH`
  renders a theme to PNG (used to build comparison galleries).
- `parser.py` — parses the shared `keybindings.txt` format (section dividers `── N. Name ──`,
  `combo  description` lines) into sections with per-token modifier classification.
- QML UI — `Cheatsheet.qml` holds the 7-theme dict, `QtCore.Settings` persistence, and the swatch
  switcher; `BindingRow.qml`/`KeyCap.qml` render typographic keys (theme colors/font passed down).
- Uses only Qt6 modules already shipped on the ISO; net-new dep is `pyside6` (pulls `shiboken6`).

### Packaging / placement
- Source repo lives in `~/KIRO/kiro-keybindings` (Kiro side of the kirodubes/erikdubois org split);
  intended GitHub home `github.com/kirodubes/kiro-keybindings`.
- Package build dir `KIRO-PKG-BUILD/kiro-keybindings/` (PKGBUILD + build.sh) builds into
  **nemesis_repo** — the user repo enabled on installed systems — so the app ships *and* updates.

### Files Modified
- `usr/bin/kiro-keybindings`, `usr/share/kiro-keybindings/{main.py,parser.py,Cheatsheet.qml,BindingRow.qml,KeyCap.qml}`, `usr/share/kiro-keybindings/assets/logo.png`, `LICENSE`
- `KIRO-PKG-BUILD/kiro-keybindings/{PKGBUILD,build.sh,readme.install}`
- ohmychadwm: `sxhkd/sxhkdrc`, `menu/ohmychadwm-menu.sh`
