<p align="center">
  <a href="README.md"><img src="../.github/lg-button-en.svg" alt="Read in English" height="40"></a>
  <a href="README.es.md"><img src="../.github/lg-button-es.svg" alt="Leer en español" height="40"></a>
</p>

# Espanso Configuration

Personal [Espanso](https://espanso.org/) text-expander config, custom matches, and installed packages.

## What's Inside

```text
espanso/
├── config/
│   └── default.yml       # Global config (search bar shortcut: CTRL+ALT+SPACE)
└── match/
    ├── base.yml          # Starter/example matches (:espanso, :date, :shell)
    ├── utils.yml         # Custom code color hex codes (##...) and HTML snippets (::...)
    └── packages/         # 19 installed Espanso Hub packages (see below)
```

### Custom Config & Matches
- **[`config/default.yml`](config/default.yml)** — sets `search_shortcut: CTRL+ALT+SPACE` (other options left at defaults).
- **[`match/base.yml`](match/base.yml)** — default template matches (`:espanso`, `:date`, `:shell`).
- **[`match/utils.yml`](match/utils.yml)** — personal snippets:
  - **Code color hex codes** (VS Code Dark+ palette): `##cppdt`, `##cpptdt`, `##cppkw`, `##cppstr`, `##comment`, `##codetxt`, `##codenum`, `##codefunc`, `##codevar`
  - **HTML snippets** (cursor placed with `$|$`): `::table`, `::span`, `::bold`, `::italic`, `::underline`, `::strong`, `::mark`, `::em`, `::del`, `::ins`, `::sub`, `::sup`

### Installed Packages (`match/packages/`)

| Package | Version | Description |
| --- | --- | --- |
| `alt-codes` | 0.1.0 | Alt Codes |
| `calc` | 1.0.0 | Calc |
| `clipboard-lower-upper-win` | 0.1.0 | Clipboard Lower Upper (Windows) |
| `docker-compose` | 0.1.0 | docker-compose |
| `espanso-dice` | 0.1.0 | Espanso Dice |
| `espanso-fractions` | 0.1.0 | Unicode Fractions |
| `get-ip` | 0.1.0 | Get IP |
| `git` | 0.2.0 | Git |
| `greek-letters-improved` | 0.2.0 | Greek Letters based on LaTeX |
| `html-colors` | 0.1.0 | HTML Colors |
| `html-utils-package` | 2.0.1 | HTML utilities package |
| `lorem` | 0.1.0 | Lorem Ipsum |
| `markdown-shortcuts` | 0.2.0 | Markdown shortcuts |
| `math` | 0.1.0 | Math |
| `math-symbols` | 0.2.0 | Math symbols based on LaTeX |
| `python-utils` | 0.1.0 | Python Utilities |
| `sql` | 0.1.0 | SQL Package |
| `supersubscript` | 0.1.0 | Superscripts and subscripts |
| `tailwindcss-colors` | 0.1.1 | Tailwind CSS Colors |

## Setup

1. **Install [Espanso](https://espanso.org/install/)** and start it once so it creates its config folder.

2. **Find that folder** with `espanso path` (look for the `Config` line). The defaults are:

   | OS | Config folder |
   | --- | --- |
   | Windows | `%APPDATA%\espanso\` |
   | Linux | `~/.config/espanso/` |
   | macOS | `~/Library/Application Support/espanso/` |

3. **Back up anything you want to keep.** Copying overwrites files with the same name, including the `default.yml` and `base.yml` that Espanso creates.

4. **Copy `config/` and `match/` into it**, from the root of this repo.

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

   The result should look like this (don't copy the outer `espanso/` folder itself, or you'll end up with `espanso/espanso/`):

   ```text
   <config folder>/
   ├── config/default.yml
   └── match/
       ├── base.yml
       ├── utils.yml
       └── packages/
   ```

5. **Restart Espanso** with `espanso restart`.

To use only some of the files, copy just those into the same locations. For example, `match/utils.yml` works on its own. You can also skip `match/packages/` and install packages individually with `espanso install <package>`.

## How to Use

- **Type a trigger** in any app and Espanso replaces it. For example, `:date` becomes today's date, `##cppkw` becomes `#c586c0`, and `::bold` becomes `<b></b>` with the cursor between the tags.
- **Search all snippets** with `Ctrl + Alt + Space` when you don't remember a trigger.
- **Add your own** under `matches:` in `match/utils.yml`, or in a new `.yml` file inside `match/`:

  ```yaml
  matches:
    - trigger: ":hello"
      replace: "Hello, world!"
  ```

- **See a package's triggers** in its own README, under `match/packages/<package>/`.

Espanso reloads by itself when a file in its config folder changes. Edits made in this repo have no effect until you copy them over again (and edits made in the config folder need copying back here).
