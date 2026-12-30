<p align="center">
  <a href="README.md"><img src="../.github/lg-button-en.svg" alt="Read in English" height="40"></a>
  <a href="README.es.md"><img src="../.github/lg-button-es.svg" alt="Leer en español" height="40"></a>
</p>

# Scripts de AutoHotkey

Scripts de [AutoHotkey v2](https://www.autohotkey.com/) para un teclado numérico artificial (con OSD para códigos Alt/Unicode), mejoras de ratón y desplazamiento, atajos multimedia y de brillo, y desplazamiento natural (invertido).

## Scripts

| Archivo | Función | Notas |
| --- | --- | --- |
| [`artificial_numpad.ahk`](artificial_numpad.ahk) | Convierte `7/8/9`, `U/I/O`, `J/K/L`, `M` en un teclado numérico mientras **NumLock** está activado, con un OSD que muestra en vivo el código Alt/Unicode introducido. | Alterna NumLock con `Shift + CapsLock`. |
| [`keyboard_and_mouse_utils.ahk`](keyboard_and_mouse_utils.ahk) | Script combinado con todo el contenido de `mouse_utils.ahk` + `normal_keyboard_shortcuts.ahk`. | Ejecuta este **en lugar de** los dos scripts individuales por separado. |
| [`mouse_utils.ahk`](mouse_utils.ahk) | Solo los atajos de ratón y desplazamiento (sin los atajos multimedia, de brillo ni `Ctrl + Numpad`). | Subconjunto de `keyboard_and_mouse_utils.ahk`. |
| [`normal_keyboard_shortcuts.ahk`](normal_keyboard_shortcuts.ahk) | Solo los atajos `Ctrl + Numpad` y `Win + F6–F8 / F11–F12`. | Le falta el encabezado `#Requires AutoHotkey v2.0`; añádelo si lo ejecutas directamente. |
| [`portable_keyboard.ahk`](portable_keyboard.ahk) | Invierte el desplazamiento vertical y horizontal de la rueda del ratón (desplazamiento natural). | Ejecútalo por separado si lo necesitas. |

## Atajos de teclado

### `artificial_numpad.ahk`
- `Shift + CapsLock` — alterna `NumLock`
- **Con `NumLock` ACTIVADO:**
  - `7 / 8 / 9` → `Numpad 7 / 8 / 9`
  - `U / I / O` → `Numpad 4 / 5 / 6`
  - `J / K / L` → `Numpad 1 / 2 / 3`
  - `M` → `Numpad 0`
  - `Alt + <tecla de dígito>` — acumula un código Alt (`≤ 255`) o un punto de código Unicode (`> 255`); al soltar `Alt` se escribe el carácter (`Alt + Backspace` borra el último dígito)
- `Ctrl + Alt + O` — cambia el OSD entre una barra negra centrada en la parte superior y un tooltip
- `Ctrl + Alt + D` — activa/desactiva el OSD

### `mouse_utils.ahk` (también en `keyboard_and_mouse_utils.ahk`)
- `XButton1 + WheelUp / WheelDown` — desplazamiento horizontal (`WheelLeft` / `WheelRight`)
- `XButton2 + WheelUp / WheelDown` — desplazamiento rápido (`5` pasos)
- `Alt + WheelUp / WheelDown` — desplazamiento rápido (`5` pasos)
- `Alt + Shift + WheelUp / WheelDown` — cambia de pestaña (`Ctrl + PgUp` / `Ctrl + PgDn`)
- **Rueda en los 35 px superiores de la pantalla** (excepto los 300 px del extremo derecho) — cambia de pestaña (`Ctrl + PgUp` / `Ctrl + PgDn`)
- **Con `ScrollLock` ACTIVADO:** `XButton1` / `XButton2` envían `Ctrl + PgUp` / `Ctrl + PgDn`

### `normal_keyboard_shortcuts.ahk` (también en `keyboard_and_mouse_utils.ahk`)
- `Ctrl + Numpad 1–9` — envía `Shift + 1–9` (`! @ # $ % ^ & * (`)
- `Win + F6 / F7 / F8` — silenciar / bajar volumen / subir volumen
- `Win + F11 / F12` — brillo −10 % / +10 % (ejecuta `nircmd.exe changebrightness`)

## Instalación

1. Instala [AutoHotkey v2](https://www.autohotkey.com/).
2. Actualiza la ruta de `nircmd.exe` en `keyboard_and_mouse_utils.ahk` (y en `normal_keyboard_shortcuts.ahk` si lo usas); actualmente está fijada en `C:\Users\Abel\Documents\Apps\nircmd\nircmd.exe`. Apúntala a tu copia (o a [`../nircmd/nircmd.exe`](../nircmd/nircmd.exe)).
3. Haz doble clic en los archivos `.ahk` que quieras ejecutar, o coloca accesos directos a ellos en `shell:startup` (`Win + R` → `shell:startup`) para que se inicien al iniciar sesión.
