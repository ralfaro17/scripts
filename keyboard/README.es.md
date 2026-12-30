<p align="center">
  <a href="README.md"><img src="../.github/lg-button-en.svg" alt="Read in English" height="40"></a>
  <a href="README.es.md"><img src="../.github/lg-button-es.svg" alt="Leer en español" height="40"></a>
</p>

# Configuraciones de teclado

Distribuciones de teclado personalizadas por capas (**QWERTY** y **Gallium**, con capas compartidas que se activan al mantener una tecla), implementadas tanto en [Kanata](https://github.com/jtroo/kanata) (remapeo por software) como en [QMK](https://qmk.fm/) (firmware), junto con las configuraciones correspondientes de [OverKeys](https://github.com/conventoangelo/OverKeys) para mostrar el teclado en pantalla.

## Contenido

```text
keyboard/
├── images/                                                 # Diagramas SVG generados con keymap-drawer + leyenda
│   ├── legend.svg
│   ├── qwerty.svg
│   ├── gallium.svg
│   ├── navigation.svg
│   ├── mouse.svg
│   ├── symbols.svg
│   ├── numpad.svg
│   └── fn.svg
├── keymap-drawer/                                          # Configuración, distribución y fuente YAML de keymap-drawer
│   ├── config.yaml
│   ├── info.json
│   └── keymap.yaml
├── kanata/
│   ├── common.kbd                                          # Capas compartidas, alias y señales de OverKeys
│   ├── kanata_65.kbd                                       # Archivo principal para teclados 65% (Esc -> `)
│   ├── kanata_75.kbd                                       # Archivo principal para teclados 75% (Esc -> Esc)
│   ├── kanata_65_old.kbd                                   # Configuración 65% monolítica antigua (referencia)
│   ├── kanata_75_old.kbd                                   # Configuración 75% monolítica antigua (referencia)
│   └── kanata_windows_gui_winIOv2_x64.exe - Shortcut - Copy.lnk
├── overkeys/
│   ├── overkeys_config.json                                # Configuración de OverKeys para Kanata (TCP + F13–F23)
│   └── shared_preferences.json                             # Preferencias exportadas de la interfaz y la app OverKeys
└── qmk/
    ├── config.h                                            # Tiempos de tap-hold y mousekeys equivalentes a los de Kanata
    ├── layered.h                                           # Definiciones compartidas de las capas del bloque principal
    ├── layered.c                                           # Bloqueo del numpad y señales de OverKeys solo para Windows
    ├── rules.mk                                            # Opciones de QMK (MOUSEKEY, EXTRAKEY, OS_DETECTION)
    ├── qmk.json                                            # Manifiesto del userspace de QMK
    ├── keymap.c                                            # Adaptador para el community layout 65_ansi
    ├── mnt_user-data_outputs_qmk_userspace_layouts_75_ansi_layered_keymap.c  # Adaptador para 75_ansi
    └── overkeys_config_qmk.json                            # Configuración de OverKeys para QMK (señales F13–F22)
```

> **Nota:** El ejecutable de Kanata ya no se incluye en este repositorio. El acceso directo de Windows en `kanata/` apunta a una instalación externa de Kanata v1.10.1; instala Kanata por separado y ajusta la ruta de destino si hace falta.

## Capas y activadores

Kanata y QMK comparten el mismo diseño de capas (tap-hold de 200 ms para los activadores de capa; la fila de funciones, las flechas y el bloque de navegación no se modifican):

| Capa | Activador (mantener) | Aspectos destacados |
| --- | --- | --- |
| `qwerty` | Capa base predeterminada | QWERTY estándar; las teclas tap/hold se indican abajo. Vuelve a ella con `2` u `8` en `navigation`/`mouse` (`2` en `numpad`). |
| `gallium` | Se activa con `3` o `9` en `navigation`/`mouse` (`3` en `numpad`) | Gallium (versión row-staggered con angle mod). Los activadores siguen en las mismas teclas físicas (`S`/`H` en lugar de `F`/`J`). |
| `navigation` | `F` (QWERTY) / `S` (Gallium) | Flechas en `H/J/K/L`, `Y/U/I/O` `Home`/`PgDn`/`PgUp`/`End`, `;` `Tab`, `N/M/,/.` `Esc`/`Bspc`/`Enter`/`Del`, modificadores en la fila central de la mano izquierda (`A/S/D` = `Ctrl/Shift/Alt`). |
| `mouse` | `J` (QWERTY) / `H` (Gallium) | `S/D/F` clic izquierdo/central/derecho, `Q/A` atrás/adelante, `W/E/R/T` desplazamiento (pulsar: 1 paso; mantener 300 ms: continuo cada 50 ms), `Z/X/C/V` mover el cursor (10 px / 20 ms, sin aceleración), `K/L/;` `RAlt/RShift/RCtrl`, `'` `Esc`. |
| `symbols` | `Space` | `F1–F12` en la fila numérica, símbolos de programación en las letras, `'` `Esc`. |
| `numpad` | `Caps Lock` | Teclado numérico en la mano derecha (`U/I/O` `7–9`, `J/K/L` `4–6`, `N/M/,/.` `0–3`), `H` `NumLock`, `8/9/0` `/*-`, `P/;` `+`, `/` y `RCtrl` `Enter`, `7` alterna el bloqueo del numpad, `A/S/D` `Ctrl/Shift/Alt`. |
| `fn` *(solo QMK)* | Tecla `Fn` del teclado | `F1–F12`, `Del`, `Ins`, `PrtSc`, `ScrLk`, teclas multimedia (`B`–`/`) y `Fn + \` = `QK_BOOT` (bootloader). |

En todas las capas que se activan al mantener una tecla, la tecla superior izquierda (`esc`/`grv`) envía `Esc` (y `Caps` envía `Esc` en `navigation`, `mouse` y `symbols`, pero es transparente en `numpad` para que mantenerla y soltarla siga funcionando con el bloqueo activado). En Kanata, `\` en esas capas recarga la configuración en vivo (`lrld`).

## Diagramas de las capas

Los siguientes diagramas muestran el bloque principal ANSI que comparten los teclados 65% y 75%, generados con [keymap-drawer](https://github.com/caksoylar/keymap-drawer) (se adaptan automáticamente al modo claro/oscuro en GitHub). Los textos de los diagramas están en inglés.

![Leyenda de colores](images/legend.svg)

Para volver a generar los diagramas después de editar [`keymap-drawer/keymap.yaml`](keymap-drawer/keymap.yaml) *(nota: `images/legend.svg` es independiente)*:

```powershell
# pip install keymap-drawer
$cfg  = "keyboard/keymap-drawer/config.yaml"
$info = "keyboard/keymap-drawer/info.json"
$yaml = "keyboard/keymap-drawer/keymap.yaml"
foreach ($layer in "QWERTY","Gallium","Navigation","Mouse","Symbols","Numpad","Fn") {
  keymap -c $cfg draw -j $info -s $layer -o "keyboard/images/$($layer.ToLower()).svg" $yaml
}
```

### Capas base

![Capa base QWERTY](images/qwerty.svg)
![Capa base Gallium](images/gallium.svg)

### Capas al mantener una tecla

![Capa de navegación](images/navigation.svg)
![Capa de ratón](images/mouse.svg)
![Capa de símbolos](images/symbols.svg)
![Capa de teclado numérico](images/numpad.svg)

<details>
<summary><b>Capa Fn (solo QMK)</b></summary>

![Capa Fn (solo QMK)](images/fn.svg)

</details>

## Configuración de Kanata

Inicia Kanata con el archivo correspondiente a tu teclado (no cargues `common.kbd` directamente) y activa el servidor TCP si usas OverKeys:

```powershell
# Carga un teclado o ambos (igual que el acceso directo de Windows incluido)
kanata_windows_gui_winIOv2_x64.exe -p 127.0.0.1:4039 -c kanata_65.kbd -c kanata_75.kbd
```

- **65% frente a 75%:** `kanata_65.kbd` remapea la tecla superior izquierda (`esc`) a `` ` `` en las capas base y mantiene `Esc` en las capas que se activan al mantener una tecla. `kanata_75.kbd` deja `esc` como `Esc` porque la fila numérica ya tiene una tecla dedicada para el acento grave.
- **AltGr en Windows:** Ambos archivos definen `windows-altgr add-lctl-release` y `process-unmapped-keys no` a propósito: activar `process-unmapped-keys` rompe AltGr en Windows.
- **Linux / macOS:** Para añadir una opción `linux-dev` específica de un teclado, ponla en el `defcfg` del archivo de ese teclado. Las teclas de señal F13–F23 de OverKeys se omiten automáticamente fuera de Windows mediante `(platform ...)` para que xkb no active atajos `XF86*` (por ejemplo, Preferencias del sistema de KDE).

## Configuración de OverKeys

Hay dos configuraciones de OverKeys distintas, según uses Kanata o QMK:

| Backend | Archivo de configuración | Cómo se sincronizan las capas | Teclas de señal adicionales (solo Windows) |
| --- | --- | --- | --- |
| **Kanata** | `overkeys/overkeys_config.json` | Servidor TCP de Kanata (`127.0.0.1:4039`) | `F13` activadores de navegación, `F14` alternar bloqueo del numpad, `F15–F19` botones del ratón, `F20–F23` movimiento del cursor |
| **QMK** | `qmk/overkeys_config_qmk.json` | Activadores de tecla directos (`held` / `toggle`) | `F13` navegación, `F14` ratón, `F15` símbolos, `F16` numpad, `F17` alternar Gallium, `F18–F22` botones del ratón (izq./central/der./atrás/adelante) |

- Como QMK no puede abrir un servidor TCP, envía `F13–F22` directamente, y solo cuando `detected_host_os() == OS_WINDOWS`.
- `overkeys/shared_preferences.json` guarda los ajustes exportados de apariencia y comportamiento de OverKeys (fuente, opacidad, ocultación automática, colores, atajos y `kanataEnabled`).

## Configuración del userspace de QMK

Los archivos de `qmk/` corresponden a la estructura estándar de un [userspace externo de QMK](https://docs.qmk.fm/newbs_external_userspace):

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

- `qmk/rules.mk` activa `MOUSEKEY_ENABLE`, `EXTRAKEY_ENABLE` y `OS_DETECTION_ENABLE`.
- Añade tus teclados a `build_targets` en `qmk.json` (por ejemplo, `[["<keyboard>", "layered"]]`) y ejecuta `qmk userspace-compile`.
- **Nota sobre el bloqueo del numpad:** A diferencia de la tecla virtual de Kanata, las capas de QMK son una simple máscara de bits, así que `NP_LOCK` en `layered.c` vuelve a forzar el bit `_NUMPAD` dentro de `layer_state_set_user()` mientras el bloqueo está activado, para que no entre en conflicto al mantener o soltar `Caps Lock`.
- **Sincronización de la distribución base:** QMK siempre arranca en `_QWERTY` (los cambios de capa predeterminada con `DF()` no se conservan), igual que `defaultUserLayout` en OverKeys, de modo que la señal `F17` que alterna Gallium se mantiene sincronizada.
