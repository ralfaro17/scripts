<p align="center">
  <a href="README.md"><img src=".github/lg-button-en.svg" alt="Read in English" height="40"></a>
  <a href="README.es.md"><img src=".github/lg-button-es.svg" alt="Leer en español" height="40"></a>
</p>

# scripts

Personal scripts, configs, and portable utilities for Windows and Linux environments.

> **Note on bundled binaries:** A few prebuilt tools and boot artifacts (GLIM GRUB2 modules + signed UEFI shims and NirCmd) are intentionally checked into this repo so a machine or recovery USB can be rebuilt quickly with a single `git clone`—no compiling or hunting down files when you need them most.

## What's Inside

| Folder | Description |
| --- | --- |
| [`AutoHotKey/`](AutoHotKey/) | AutoHotkey v2 scripts for an artificial numpad (with Alt/Unicode OSD), mouse/scroll bindings, media/brightness shortcuts (uses NirCmd), and reversed scrolling. See [`AutoHotKey/README.md`](AutoHotKey/README.md). |
| [`Batch/`](Batch/) | Quick Windows helper wrappers for activating Python `venv`s and running `python manage.py`. |
| [`boot-utils/`](boot-utils/) | Boot and recovery utilities—currently a ready-to-copy [GLIM](https://github.com/thias/glim) multiboot USB setup under [`boot-utils/glim/`](boot-utils/glim/) with Debian- and Fedora-based signed EFI shims. See [`boot-utils/README.md`](boot-utils/README.md) for setup notes and tweaks from upstream. |
| [`espanso/`](espanso/) | [Espanso](https://espanso.org/) text-expander config, custom matches (`base.yml`, `utils.yml`), and installed packages. See [`espanso/README.md`](espanso/README.md). |
| [`keyboard/`](keyboard/) | Custom keyboard layouts and configs for [Kanata](https://github.com/jtroo/kanata), [OverKeys](https://github.com/conventoangelo/OverKeys), and [QMK](https://qmk.fm/), with SVG layer diagrams. See [`keyboard/README.md`](keyboard/README.md). |
| [`nircmd/`](nircmd/) | Portable [NirCmd](https://www.nirsoft.net/utils/nircmd.html) executables and help file used by AutoHotkey shortcuts (e.g., brightness control). |

## Layout Conventions

- Standalone single-tool configs/utilities live at the top level (e.g., `espanso/`, `nircmd/`).
- Broad categories group related tools as flat subfolders (e.g., `keyboard/kanata/`, `keyboard/qmk/`, `boot-utils/glim/`).
