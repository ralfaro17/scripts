# Keyboard Configs

Custom layered keyboard layouts (**QWERTY** and **Gallium** with shared hold layers) implemented in both [Kanata](https://github.com/jtroo/kanata) (software remapper) and [QMK](https://qmk.fm/) (firmware), plus matching [OverKeys](https://github.com/conventoangelo/OverKeys) on-screen overlay configs.

## What's Inside

```text
keyboard/
├── kanata/
│   ├── common.kbd                                          # Shared layers, aliases, and OverKeys signals
│   ├── kanata_65.kbd                                       # 65% board entry point (Esc -> `)
│   ├── kanata_75.kbd                                       # 75% board entry point (Esc -> Esc)
│   ├── kanata_65_old.kbd                                   # Legacy monolithic 65% config (reference)
│   ├── kanata_75_old.kbd                                   # Legacy monolithic 75% config (reference)
│   └── kanata_windows_gui_winIOv2_x64.exe - Shortcut - Copy.lnk
├── overkeys/
│   ├── overkeys_config.json                                # OverKeys config for Kanata (TCP + F13–F23)
│   └── shared_preferences.json                             # Exported OverKeys UI/app preferences
└── qmk/
    ├── config.h                                            # Tap-hold & mousekey timings matching Kanata
    ├── layered.h                                           # Shared main-block layer definitions
    ├── layered.c                                           # Numpad lock & Windows-only OverKeys signals
    ├── rules.mk                                            # QMK feature flags (MOUSEKEY, EXTRAKEY, OS_DETECTION)
    ├── qmk.json                                            # QMK userspace manifest
    ├── keymap.c                                            # 65_ansi community layout wrapper
    ├── mnt_user-data_outputs_qmk_userspace_layouts_75_ansi_layered_keymap.c  # 75_ansi wrapper
    └── overkeys_config_qmk.json                            # OverKeys config for QMK (F13–F22 signals)
```

> **Note:** The Kanata executable is no longer bundled in this repo. The Windows shortcut in `kanata/` points to an external Kanata v1.10.1 install — install Kanata separately and adjust the target path if needed.

## Layers & Triggers

Both Kanata and QMK share the same layer design (200 ms tap-hold for layer triggers; function row, arrows, and nav cluster pass through untouched):

| Layer | Trigger (hold) | Highlights |
| --- | --- | --- |
| `qwerty` | Default base layer | Standard QWERTY; tap/hold keys below. Switch back via `2` or `8` on `navigation`/`mouse` (`2` on `numpad`). |
| `gallium` | Switch via `3` or `9` on `navigation`/`mouse` (`3` on `numpad`) | Gallium (row-staggered angle mod). Triggers stay on the same physical keys (`S`/`H` instead of `F`/`J`). |
| `navigation` | `F` (QWERTY) / `S` (Gallium) | `H/J/K/L` arrows, `Y/U/I/O` `Home`/`PgDn`/`PgUp`/`End`, `;` `Tab`, `N/M/,/.` `Esc`/`Bspc`/`Enter`/`Del`, left-hand home-row mods (`A/S/D` = `Ctrl/Shift/Alt`). |
| `mouse` | `J` (QWERTY) / `H` (Gallium) | `S/D/F` left/mid/right click, `Q/A` back/forward, `W/E/R/T` scroll (tap: 1 notch, hold 300 ms: continuous every 50 ms), `Z/X/C/V` cursor move (10 px / 20 ms, no acceleration), `K/L/;` `RAlt/RShift/RCtrl`, `'` `Esc`. |
| `symbols` | `Space` | `F1–F12` on number row, programming symbols across alphas, `'` `Esc`. |
| `numpad` | `Caps Lock` | Right-hand numpad (`U/I/O` `7–9`, `J/K/L` `4–6`, `N/M/,/.` `0–3`), `H` `NumLock`, `8/9/0` `/*-`, `P/;` `+`, `/` and `RCtrl` `Enter`, `7` numpad lock toggle, `A/S/D` `Ctrl/Shift/Alt`. |
| `fn` *(QMK only)* | Board's `Fn` key | `F1–F12`, `Del`, `Ins`, `PrtSc`, `ScrLk`, media keys (`B`–`/`), and `Fn + \` = `QK_BOOT` (bootloader). |

On all hold layers, top-left (`esc`/`grv`) sends `Esc` (and `Caps` sends `Esc` on `navigation`, `mouse`, and `symbols`, staying transparent on `numpad` so holding/releasing it still works while locked). In Kanata, `\` on hold layers triggers live reload (`lrld`).

## Kanata Setup

Start Kanata with the board file for your layout (don't load `common.kbd` directly) and enable the TCP server if using OverKeys:

```powershell
# Load one board or both (matches the included Windows shortcut)
kanata_windows_gui_winIOv2_x64.exe -p 127.0.0.1:4039 -c kanata_65.kbd -c kanata_75.kbd
```

- **65% vs 75%:** `kanata_65.kbd` remaps the top-left key (`esc`) to `` ` `` on the base layers while keeping `Esc` on hold layers. `kanata_75.kbd` leaves `esc` as `Esc` because the number row has a dedicated grave key.
- **Windows AltGr:** Both board files set `windows-altgr add-lctl-release` and `process-unmapped-keys no` on purpose — enabling `process-unmapped-keys` breaks AltGr on Windows.
- **Linux / macOS:** To add a board-specific `linux-dev` option, put it in the board file's `defcfg`. OverKeys F13–F23 signal keys are automatically dropped on non-Windows platforms via `(platform ...)` so xkb doesn't trigger `XF86*` bindings (e.g., KDE System Settings).

## OverKeys Setup

There are two separate OverKeys configs depending on whether you're running Kanata or QMK:

| Backend | Config file | How layers sync | Extra signal keys (Windows only) |
| --- | --- | --- | --- |
| **Kanata** | `overkeys/overkeys_config.json` | Kanata TCP server (`127.0.0.1:4039`) | `F13` nav triggers, `F14` numpad lock toggle, `F15–F19` mouse buttons, `F20–F23` cursor movement |
| **QMK** | `qmk/overkeys_config_qmk.json` | Direct key triggers (`held` / `toggle`) | `F13` nav, `F14` mouse, `F15` symbols, `F16` numpad, `F17` gallium toggle, `F18–F22` mouse buttons (L/M/R/Back/Fwd) |

- Because QMK can't open a TCP server, it sends `F13–F22` directly — and only when `detected_host_os() == OS_WINDOWS`.
- `overkeys/shared_preferences.json` stores exported OverKeys appearance and behavior settings (font, opacity, auto-hide, colors, hotkeys, and `kanataEnabled`).

## QMK Userspace Setup

The files in `qmk/` map to a standard [QMK External Userspace](https://docs.qmk.fm/newbs_external_userspace) layout:

```text
<qmk_userspace>/
├── qmk.json                                                # <- qmk/qmk.json
├── users/layered/
│   ├── config.h                                            # <- qmk/config.h
│   ├── layered.c                                           # <- qmk/layered.c
│   ├── layered.h                                           # <- qmk/layered.h
│   └── rules.mk                                            # <- qmk/rules.mk
└── layouts/
    ├── 65_ansi/layered/keymap.c                            # <- qmk/keymap.c
    └── 75_ansi/layered/keymap.c                            # <- qmk/mnt_user-data_outputs_qmk_userspace_layouts_75_ansi_layered_keymap.c
```

- `qmk/rules.mk` enables `MOUSEKEY_ENABLE`, `EXTRAKEY_ENABLE`, and `OS_DETECTION_ENABLE`.
- Add your target keyboard(s) to `build_targets` in `qmk.json` (e.g., `[["<keyboard>", "layered"]]`), then run `qmk userspace-compile`.
- **Numpad lock note:** Unlike Kanata's virtual key, QMK layers are a plain bitmask, so `NP_LOCK` in `layered.c` forces the `_NUMPAD` bit back on inside `layer_state_set_user()` while locked so it doesn't fight with holding/releasing `Caps Lock`.
- **Base layout sync:** QMK always boots in `_QWERTY` (default layer changes aren't persisted with `DF()`), matching OverKeys' `defaultUserLayout` so the `F17` Gallium toggle stays in sync.
