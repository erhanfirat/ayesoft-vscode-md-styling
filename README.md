# VS Code Markdown Preview Styling

**Language:** [Turkish / Türkçe](BeniOku.md)

**Live preview:** [https://erhanfirat.github.io/ayesoft-vscode-md-styling/preview.html](https://erhanfirat.github.io/ayesoft-vscode-md-styling/preview.html)

## Table of Contents

- [Purpose](#purpose)
- [Themes](#themes)
- [Expected Result](#expected-result)
- [Files](#files)
- [VS Code Usage](#vs-code-usage)
  - [Install for All VS Code Workspaces](#install-for-all-vs-code-workspaces)
  - [Load from the jsDelivr CDN](#load-from-the-jsdelivr-cdn)
- [Development](#development)
- [Live Preview](https://erhanfirat.github.io/ayesoft-vscode-md-styling/preview.html)

## Purpose

This repository provides a set of stylesheets for the Visual Studio Code Markdown preview. Its objective is to present Markdown documents in a form that is easy to read, modern in appearance, and refined in detail, so that documentation, notes, and technical writing can be read comfortably for extended periods.

The styling is guided by the following principles:

- **Readability:** a comfortable line length and line height, a clear heading hierarchy, and color contrast that meets accessibility guidelines for body text and code.
- **Modern presentation:** balanced whitespace, rounded corners, subtle borders and shadows, and consistent treatment of tables, code blocks, blockquotes, and alerts.
- **Consistency:** every theme shares one structure; only the color palette differs, so a document looks the same in every theme apart from its colors.
- **Independence from the editor theme:** the preview keeps its own appearance regardless of whether Visual Studio Code uses a light or a dark color theme.

> **Problem addressed:** Visual Studio Code renders the Markdown preview with colors derived from the editor theme. With a dark editor theme, an existing Markdown style may format the content correctly while the surrounding margins stay dark and syntax-highlighted code blocks receive pale colors intended for a dark background. These stylesheets define the page background, the text colors, and the code highlighting colors explicitly, so the preview remains consistent and legible under any editor theme.

## Themes

The same styling is available in three color palettes. Use one theme at a time.

| Theme | File | Description |
| --- | --- | --- |
| Light | `github-markdown-light.css` | Dark text on a white page; a conventional, high-contrast document appearance. |
| Soft | `github-markdown-soft.css` | Dark gray text on a warm off-white page, with softened tones for borders, code, and highlights. Designed to reduce glare and eye strain during long reading sessions while remaining legible. |
| Dark | `github-markdown-dark.css` | Light text on a deep slate page, with a matching syntax highlighting palette. |

Each theme also has a minified version with the `.min.css` extension.

## Expected Result

The preview should have the following visual characteristics:

- The theme's page color fills the document and all surrounding preview margins, with no dark or mismatched edges.
- Text remains readable, with consistent styling for headings, lists, tables, blockquotes, code blocks, alerts, and task lists.
- Tables and code blocks have rounded corners and subtle borders.
- Syntax-highlighted code blocks use the theme's own colors rather than colors taken from the editor theme.
- The appearance stays stable when the Visual Studio Code editor theme changes.

## Files

| Path | Description |
| --- | --- |
| `src/base.css` | Shared structure, layout, and typography for every theme. Colors are referenced only through `--md-*` CSS variables. |
| `src/themes/*.css` | One file per theme (`light`, `soft`, `dark`), each defining the values of the `--md-*` color variables. |
| `github-markdown-<theme>.css` | Generated, readable stylesheet for a theme: the theme's variables followed by the shared rules. |
| `github-markdown-<theme>.min.css` | Generated, minified version of the corresponding stylesheet, intended for distribution. |
| `scripts/build.mjs` | Script that generates the theme stylesheets from the `src` directory. |
| `preview.html` | Local preview page with a theme switcher. |

Changes should be made in the `src` directory. The `github-markdown-*.css` files in the repository root are generated and should not be edited directly.

## VS Code Usage

Visual Studio Code loads custom Markdown preview styles through the `markdown.styles` setting. For a single workspace, add the desired theme to the workspace `.vscode/settings.json` file:

```json
{
  "markdown.styles": [
    "./github-markdown-light.css"
  ]
}
```

The path is resolved relative to the workspace. Replace `light` with `soft` or `dark` to select another theme, or use the corresponding `.min.css` file.

After updating the setting, reopen the Markdown preview or run the **Markdown: Open Preview** command.

### Install for All VS Code Workspaces

To apply the styling to every Markdown preview in VS Code:

1. Press `Cmd + Shift + P` on macOS (or `Ctrl + Shift + P` on Windows and Linux).
2. Enter **Preferences: Open User Settings (JSON)** and press Enter.
3. Add or update the `markdown.styles` array in `settings.json`, using the CDN address described below.
4. Save the file and reopen or refresh the Markdown preview.

If `markdown.styles` already contains other stylesheet entries, append the new address to the existing array instead of removing those entries:

```json
{
  "markdown.styles": [
    "./existing-markdown-style.css",
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

### Load from the jsDelivr CDN

The minified stylesheets can be loaded from the jsDelivr CDN, so VS Code can use them without a local copy. Add the address of the desired theme to `markdown.styles`:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

| Theme | CDN address |
| --- | --- |
| Light | `https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css` |
| Soft | `https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-soft.min.css` |
| Dark | `https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-dark.min.css` |

When added to the User Settings, this configuration applies to Markdown previews in all workspaces. The `@main` reference loads the stylesheet from the repository's `main` branch.

#### CDN caching and updates

The `@main` address points to a mutable branch, so jsDelivr and the VS Code preview may continue to serve a cached stylesheet for some time after a commit. For predictable behavior, prefer an address pinned to a commit:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@<commit-hash>/github-markdown-light.min.css"
  ]
}
```

Replace `<commit-hash>` with the full hash of the commit that contains the desired stylesheet. Because a commit hash is immutable, the address always refers to the same version.

When a branch address is used, jsDelivr can be asked to refresh a specific file through its purge endpoint:

```text
https://purge.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css
```

## Development

The project uses pnpm and the CSSO minifier.

### Install dependencies

```sh
pnpm install
```

### Generate the stylesheets

```sh
pnpm run build
```

This command generates `github-markdown-<theme>.css` for each file in `src/themes` by combining the theme's variables with `src/base.css`, and then writes the minified `github-markdown-<theme>.min.css` files. To regenerate only the minified files, run `pnpm run minify`.

### Add or change a theme

To adjust a palette, edit the variable values in `src/themes/<theme>.css`. To add a theme, copy an existing theme file under a new name, change its values, and add the new name to the theme list in the `minify` script in `package.json` and to the file list in `.githooks/pre-commit`.

### Preview changes locally

Open [preview.html](preview.html) in a browser to inspect headings, paragraphs, lists, tables, code blocks, alerts, blockquotes, task lists, and other elements without committing or changing VS Code settings. The theme switcher in the upper-right corner switches between the light, soft, and dark themes. The page loads the generated stylesheets, so run `pnpm run build` and refresh the browser after editing the files in `src`.

For a local HTTP server:

```sh
python3 -m http.server 4173
```

Then open `http://localhost:4173/preview.html`.

### Automatic build before commits

A Git pre-commit hook is stored in `.githooks/pre-commit`. It performs the following actions before a commit is created:

1. Runs `pnpm run build`, which regenerates every theme stylesheet and its minified version.
2. Adds the generated `github-markdown-*.css` and `github-markdown-*.min.css` files to the commit.

The hook is enabled through Git's local `core.hooksPath` configuration:

```sh
git config core.hooksPath .githooks
```

The `prepare` pnpm script also configures this setting after dependency installation.
