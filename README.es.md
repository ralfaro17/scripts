<p align="center">
  <a href="README.md"><img src=".github/lg-button-en.svg" alt="Read in English" height="40"></a>
  <a href="README.es.md"><img src=".github/lg-button-es.svg" alt="Leer en español" height="40"></a>
</p>

# scripts

Scripts personales, configuraciones y utilidades portables para entornos Windows y Linux.

> **Nota sobre los binarios incluidos:** Algunas herramientas precompiladas y archivos de arranque (módulos GRUB2 de GLIM + shims UEFI firmados y NirCmd) se incluyen a propósito en este repositorio para poder reconstruir rápidamente un equipo o un USB de recuperación con un solo `git clone`, sin compilar ni buscar archivos cuando más se necesitan.

## Contenido

| Carpeta | Descripción |
| --- | --- |
| [`AutoHotKey/`](AutoHotKey/) | Scripts de AutoHotkey v2 para un teclado numérico artificial (con OSD para códigos Alt/Unicode), atajos de ratón y desplazamiento, atajos multimedia y de brillo (usa NirCmd) y desplazamiento invertido. Consulta [`AutoHotKey/README.es.md`](AutoHotKey/README.es.md). |
| [`Batch/`](Batch/) | Pequeños scripts auxiliares para Windows que activan entornos `venv` de Python y ejecutan `python manage.py`. |
| [`boot-utils/`](boot-utils/) | Utilidades de arranque y recuperación; por ahora, una configuración de USB multiarranque [GLIM](https://github.com/thias/glim) lista para copiar en [`boot-utils/glim/`](boot-utils/glim/), con shims EFI firmados basados en Debian y Fedora. Consulta [`boot-utils/README.es.md`](boot-utils/README.es.md) para ver las notas de instalación y los cambios respecto al proyecto original. |
| [`espanso/`](espanso/) | Configuración del expansor de texto [Espanso](https://espanso.org/), atajos de texto personalizados (`base.yml`, `utils.yml`) y paquetes instalados. Consulta [`espanso/README.es.md`](espanso/README.es.md). |
| [`keyboard/`](keyboard/) | Distribuciones y configuraciones de teclado personalizadas para [Kanata](https://github.com/jtroo/kanata), [OverKeys](https://github.com/conventoangelo/OverKeys) y [QMK](https://qmk.fm/), con diagramas SVG de las capas. Consulta [`keyboard/README.es.md`](keyboard/README.es.md). |
| [`nircmd/`](nircmd/) | Ejecutables portables de [NirCmd](https://www.nirsoft.net/utils/nircmd.html) y su archivo de ayuda, usados por los atajos de AutoHotkey (por ejemplo, para controlar el brillo). |

## Convenciones de organización

- Las configuraciones y utilidades de una sola herramienta están en el nivel superior (por ejemplo, `espanso/`, `nircmd/`).
- Las categorías amplias agrupan herramientas relacionadas en subcarpetas de un solo nivel (por ejemplo, `keyboard/kanata/`, `keyboard/qmk/`, `boot-utils/glim/`).
