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

Copy or symlink `config/` and `match/` into your Espanso config directory (find the exact path with `espanso path`):

- **Windows:** `%APPDATA%\espanso\`
- **Linux:** `~/.config/espanso/`
- **macOS:** `~/Library/Application Support/espanso/`

*(Alternatively, instead of copying the vendored `match/packages/` folder, you can install individual packages with `espanso install <package>`.)*

Reload after changes with `espanso restart` (or let auto-reload pick them up).
