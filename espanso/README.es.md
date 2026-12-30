<p align="center">
  <a href="README.md"><img src="../.github/lg-button-en.svg" alt="Read in English" height="40"></a>
  <a href="README.es.md"><img src="../.github/lg-button-es.svg" alt="Leer en español" height="40"></a>
</p>

# Configuración de Espanso

Configuración personal del expansor de texto [Espanso](https://espanso.org/), con atajos de texto personalizados y paquetes instalados.

## Contenido

```text
espanso/
├── config/
│   └── default.yml       # Configuración global (atajo de la barra de búsqueda: CTRL+ALT+SPACE)
└── match/
    ├── base.yml          # Atajos de texto de ejemplo (:espanso, :date, :shell)
    ├── utils.yml         # Códigos hexadecimales de colores para código (##...) y fragmentos HTML (::...)
    └── packages/         # 19 paquetes instalados de Espanso Hub (ver más abajo)
```

### Configuración y atajos de texto personalizados
- **[`config/default.yml`](config/default.yml)** — define `search_shortcut: CTRL+ALT+SPACE` (las demás opciones conservan sus valores predeterminados).
- **[`match/base.yml`](match/base.yml)** — atajos de texto de la plantilla predeterminada (`:espanso`, `:date`, `:shell`).
- **[`match/utils.yml`](match/utils.yml)** — fragmentos personales:
  - **Códigos hexadecimales de colores para código** (paleta Dark+ de VS Code): `##cppdt`, `##cpptdt`, `##cppkw`, `##cppstr`, `##comment`, `##codetxt`, `##codenum`, `##codefunc`, `##codevar`
  - **Fragmentos HTML** (`$|$` indica la posición del cursor): `::table`, `::span`, `::bold`, `::italic`, `::underline`, `::strong`, `::mark`, `::em`, `::del`, `::ins`, `::sub`, `::sup`

### Paquetes instalados (`match/packages/`)

| Paquete | Versión | Descripción |
| --- | --- | --- |
| `alt-codes` | 0.1.0 | Códigos Alt |
| `calc` | 1.0.0 | Calculadora |
| `clipboard-lower-upper-win` | 0.1.0 | Portapapeles en minúsculas/mayúsculas (Windows) |
| `docker-compose` | 0.1.0 | docker-compose |
| `espanso-dice` | 0.1.0 | Dados para Espanso |
| `espanso-fractions` | 0.1.0 | Fracciones Unicode |
| `get-ip` | 0.1.0 | Obtener la IP |
| `git` | 0.2.0 | Git |
| `greek-letters-improved` | 0.2.0 | Letras griegas basadas en LaTeX |
| `html-colors` | 0.1.0 | Colores HTML |
| `html-utils-package` | 2.0.1 | Paquete de utilidades HTML |
| `lorem` | 0.1.0 | Lorem Ipsum |
| `markdown-shortcuts` | 0.2.0 | Atajos de Markdown |
| `math` | 0.1.0 | Matemáticas |
| `math-symbols` | 0.2.0 | Símbolos matemáticos basados en LaTeX |
| `python-utils` | 0.1.0 | Utilidades de Python |
| `sql` | 0.1.0 | Paquete de SQL |
| `supersubscript` | 0.1.0 | Superíndices y subíndices |
| `tailwindcss-colors` | 0.1.1 | Colores de Tailwind CSS |

## Instalación

1. **Instala [Espanso](https://espanso.org/install/)** e inícialo una vez para que cree su carpeta de configuración.

2. **Localiza esa carpeta** con `espanso path` (busca la línea `Config`). Las rutas predeterminadas son:

   | SO | Carpeta de configuración |
   | --- | --- |
   | Windows | `%APPDATA%\espanso\` |
   | Linux | `~/.config/espanso/` |
   | macOS | `~/Library/Application Support/espanso/` |

3. **Haz una copia de seguridad de lo que quieras conservar.** Al copiar se sobrescriben los archivos con el mismo nombre, incluidos los `default.yml` y `base.yml` que crea Espanso.

4. **Copia `config/` y `match/` en ella**, desde la raíz de este repositorio.

   Windows (PowerShell):

   ```powershell
   Copy-Item -Recurse -Force espanso\config, espanso\match "$env:APPDATA\espanso\"
   ```

   Linux:

   ```bash
   cp -r espanso/config espanso/match ~/.config/espanso/
   ```

   macOS:

   ```bash
   cp -r espanso/config espanso/match ~/Library/Application\ Support/espanso/
   ```

   El resultado debería quedar así (no copies la carpeta externa `espanso/`, o acabarás con `espanso/espanso/`):

   ```text
   <carpeta de configuración>/
   ├── config/default.yml
   └── match/
       ├── base.yml
       ├── utils.yml
       └── packages/
   ```

5. **Reinicia Espanso** con `espanso restart`.

Para usar solo algunos de los archivos, copia únicamente esos en las mismas ubicaciones. Por ejemplo, `match/utils.yml` funciona por sí solo. También puedes omitir `match/packages/` e instalar los paquetes uno a uno con `espanso install <paquete>`.

## Cómo usarlo

- **Escribe un activador** en cualquier aplicación y Espanso lo sustituye. Por ejemplo, `:date` se convierte en la fecha de hoy, `##cppkw` en `#c586c0` y `::bold` en `<b></b>` con el cursor entre las etiquetas.
- **Busca entre todos los fragmentos** con `Ctrl + Alt + Space` cuando no recuerdes un activador.
- **Añade los tuyos** debajo de `matches:` en `match/utils.yml`, o en un nuevo archivo `.yml` dentro de `match/`:

  ```yaml
  matches:
    - trigger: ":hola"
      replace: "¡Hola, mundo!"
  ```

- **Consulta los activadores de un paquete** en su propio README, en `match/packages/<paquete>/`.

Espanso se recarga solo cuando cambia un archivo de su carpeta de configuración. Los cambios hechos en este repositorio no tienen efecto hasta que vuelvas a copiarlos (y los hechos en la carpeta de configuración hay que copiarlos de vuelta aquí).
