<p align="center">
  <a href="README.md"><img src="../.github/lg-button-en.svg" alt="Read in English" height="40"></a>
  <a href="README.es.md"><img src="../.github/lg-button-es.svg" alt="Leer en español" height="40"></a>
</p>

# AutoHotkey Scripts

[AutoHotkey v2](https://www.autohotkey.com/) scripts for an artificial numpad (with Alt/Unicode code OSD), mouse/scroll enhancements, media & brightness shortcuts, and natural (reversed) scrolling.

## Scripts

| File | Purpose | Notes |
| --- | --- | --- |
| [`artificial_numpad.ahk`](artificial_numpad.ahk) | Turns `7/8/9`, `U/I/O`, `J/K/L`, `M` into a numpad while **NumLock** is on, with live Alt/Unicode code entry OSD. | Toggle NumLock with `Shift + CapsLock`. |
| [`keyboard_and_mouse_utils.ahk`](keyboard_and_mouse_utils.ahk) | Combined script containing everything from `mouse_utils.ahk` + `normal_keyboard_shortcuts.ahk`. | Run this **instead of** running both individual scripts separately. |
| [`mouse_utils.ahk`](mouse_utils.ahk) | Standalone mouse & scroll bindings only (no media/brightness or Ctrl+Numpad bindings). | Subset of `keyboard_and_mouse_utils.ahk`. |
| [`normal_keyboard_shortcuts.ahk`](normal_keyboard_shortcuts.ahk) | Standalone `Ctrl + Numpad` and `Win + F6–F8 / F11–F12` bindings. | Missing `#Requires AutoHotkey v2.0` header — add it if launching directly. |
| [`portable_keyboard.ahk`](portable_keyboard.ahk) | Reverses vertical and horizontal mouse-wheel scrolling (natural scrolling). | Run separately if needed. |

## Key Bindings

### `artificial_numpad.ahk`
- `Shift + CapsLock` — toggle `NumLock`
- **When `NumLock` is ON:**
  - `7 / 8 / 9` → `Numpad 7 / 8 / 9`
  - `U / I / O` → `Numpad 4 / 5 / 6`
  - `J / K / L` → `Numpad 1 / 2 / 3`
  - `M` → `Numpad 0`
  - `Alt + <digit key>` — queue an Alt code (`≤ 255`) or Unicode code point (`> 255`); releasing `Alt` outputs the character (`Alt + Backspace` deletes the last digit)
- `Ctrl + Alt + O` — switch OSD between top-center black GUI bar and tooltip
- `Ctrl + Alt + D` — enable/disable the OSD

### `mouse_utils.ahk` (also in `keyboard_and_mouse_utils.ahk`)
- `XButton1 + WheelUp / WheelDown` — horizontal scroll (`WheelLeft` / `WheelRight`)
- `XButton2 + WheelUp / WheelDown` — fast scroll (`5` notches)
- `Alt + WheelUp / WheelDown` — fast scroll (`5` notches)
- `Alt + Shift + WheelUp / WheelDown` — switch tabs (`Ctrl + PgUp` / `Ctrl + PgDn`)
- **Wheel in top 35 px of screen** (excluding rightmost 300 px) — switch tabs (`Ctrl + PgUp` / `Ctrl + PgDn`)
- **When `ScrollLock` is ON:** `XButton1` / `XButton2` send `Ctrl + PgUp` / `Ctrl + PgDn`

### `normal_keyboard_shortcuts.ahk` (also in `keyboard_and_mouse_utils.ahk`)
- `Ctrl + Numpad 1–9` — send `Shift + 1–9` (`! @ # $ % ^ & * (`)
- `Win + F6 / F7 / F8` — Mute / Volume Down / Volume Up
- `Win + F11 / F12` — Brightness −10% / +10% (calls `nircmd.exe changebrightness`)

## Setup

1. Install [AutoHotkey v2](https://www.autohotkey.com/).
2. Update the `nircmd.exe` path in `keyboard_and_mouse_utils.ahk` (and `normal_keyboard_shortcuts.ahk` if you use it) — currently hardcoded to `C:\Users\Abel\Documents\Apps\nircmd\nircmd.exe`. Point it to your copy (or [`../nircmd/nircmd.exe`](../nircmd/nircmd.exe)).
3. Double-click the `.ahk` files you want to run, or place shortcuts to them in `shell:startup` (`Win + R` → `shell:startup`) to launch at login.
