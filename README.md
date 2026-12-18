# VS Code Markdown Light Preview Styling

**Language:** [Turkish / Türkçe](BeniOku.md)

## Purpose

This repository provides a light Markdown stylesheet for the Visual Studio Code Markdown preview. It is intended for an environment in which Visual Studio Code itself uses a dark theme, while Markdown documents are still expected to retain a conventional, readable light appearance.

With this styling applied, the Markdown preview uses a white background for the document area and all of the empty surrounding margins. This prevents the black or dark-colored preview edges that can appear when the editor theme and the Markdown preview styling do not align.

## Problem Addressed

Visual Studio Code may use a dark theme for the editor interface while still rendering Markdown as a separately styled preview. Applying an existing Markdown style can format the document content correctly but leave areas around the content under the influence of the editor or preview theme. As a result, blank regions along the left, right, top, or bottom of the preview may remain dark.

This stylesheet resolves that presentation issue by explicitly setting the base HTML and Markdown body backgrounds to white. It also applies light-theme colors for text, links, borders, tables, code blocks, alerts, task lists, and other standard Markdown elements.

## Expected Result

The preview should have the following visual characteristics:

- A light, white document and surrounding preview background.
- Dark, readable text in the Markdown content.
- Consistent light styling for headings, lists, tables, blockquotes, code blocks, and task lists.
- No dark margins around a Markdown document.
- A stable appearance when Visual Studio Code is using a dark editor theme.

The stylesheet is therefore appropriate for users who prefer a dark editor workspace but prefer to read Markdown in a standard light document format.

## Files

### `github-markdown-light.css`

The readable, source stylesheet. This file contains the complete CSS rules and should be edited when changing or extending the styling.

### `github-markdown-light.min.css`

The minified distribution stylesheet. This is the compact form of `github-markdown-light.css` and is intended for use where a smaller CSS payload is preferable.

The source file and the minified file should remain equivalent in behavior. The minified file is automatically generated and should not be edited directly.

## Styled Element Examples

The following examples demonstrate the visual treatment of the Markdown elements supported by this stylesheet.

### Headings

# Heading One
## Heading Two
### Heading Three

### Paragraph and Emphasis

This paragraph demonstrates regular body text, **strong emphasis**, *italic emphasis*, and an [inline link](https://code.visualstudio.com).

### Ordered and Unordered Lists

- Modern, readable list spacing
- Clear visual separation
- Consistent nested-list behavior

1. Create or open a Markdown document.
2. Open the VS Code Markdown preview.
3. Apply the stylesheet through `markdown.styles`.

### Task List

- [x] Use a light Markdown background
- [x] Use a readable text color
- [ ] Add a custom stylesheet extension

### Blockquote

> A calm, restrained blockquote with sufficient contrast and clear visual hierarchy.

### Code

Inline code can be written as `markdown.styles`, while longer examples use a fenced block:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

### Table

| Element | Appearance | Purpose |
|---|---|---|
| Headings | Navy text | Establish hierarchy |
| Links | Modern blue | Identify interactive text |
| Code | Soft neutral surface | Distinguish technical content |
| Tables | Alternating rows | Improve horizontal scanning |

### Markdown Alert

> [!NOTE]
> This stylesheet is designed to keep the complete Markdown preview surface light when VS Code uses a dark editor theme.

### Horizontal Rule

---

## VS Code Usage

Visual Studio Code can load custom Markdown preview styles through the `markdown.styles` setting. For example, place the desired stylesheet reference in the workspace `.vscode/settings.json` file:

```json
{
  "markdown.styles": [
    "./github-markdown-light.css"
  ]
}
```

The path is resolved relative to the workspace. Alternatively, the minified stylesheet may be selected:

```json
{
  "markdown.styles": [
    "./github-markdown-light.min.css"
  ]
}
```

After updating the setting, open the Markdown preview again or use the VS Code command **Markdown: Preview**/**Markdown: Open Preview**.

### Install for All VS Code Workspaces

To apply this styling to every Markdown preview in VS Code:

1. Press `Cmd + Shift + P` on macOS (or `Ctrl + Shift + P` on Windows and Linux).
2. Enter **Preferences: Open User Settings (JSON)** and press Enter.
3. Add or update the `markdown.styles` array in `settings.json`.
4. Save the file and reopen or refresh the Markdown preview.

For the CDN-hosted minified stylesheet, add:

```json
"markdown.styles": [
  "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
]
```

For a complete `settings.json` example:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

If `markdown.styles` already contains other stylesheet entries, append the CDN URL to the existing array instead of removing those entries:

```json
{
  "markdown.styles": [
    "./existing-markdown-style.css",
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

### User Settings via jsDelivr CDN

The minified stylesheet can also be loaded from the jsDelivr CDN, allowing VS Code to use the stylesheet without storing a local copy. Open the VS Code Command Palette, select **Preferences: Open User Settings (JSON)**, and add the CDN URL to `markdown.styles`:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css"
  ]
}
```

#### CDN caching and updates

The `@main` URL points to a mutable branch. jsDelivr and the VS Code preview may continue displaying a cached stylesheet for a period after a commit. For predictable behavior, prefer a commit-pinned URL:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@<commit-hash>/github-markdown-light.min.css"
  ]
}
```

Replace `<commit-hash>` with the full hash of the commit that contains the desired stylesheet. Because a commit hash is immutable, it cannot silently change later. For a branch URL, jsDelivr can be asked to refresh a specific file through the purge endpoint:

```text
https://purge.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css
```

If `markdown.styles` already exists in the User Settings file, preserve the existing array entries and append the CDN URL instead of replacing them:

```json
{
  "markdown.styles": [
    "https://cdn.jsdelivr.net/gh/erhanfirat/ayesoft-vscode-md-styling@main/github-markdown-light.min.css",
    "./existing-markdown-style.css"
  ]
}
```

This configuration is stored in the VS Code User Settings and applies to Markdown previews across all workspaces. Reload or reopen the Markdown preview after saving the settings. The `@main` reference loads the stylesheet from the repository's `main` branch.

## Development

The project uses pnpm and the CSSO minifier.

### Install dependencies

```sh
pnpm install
```

### Generate the minified stylesheet

```sh
pnpm run minify
```

This command reads `github-markdown-light.css` and writes the generated output to `github-markdown-light.min.css`.

### Automatic minification before commits

A Git pre-commit hook is stored in `.githooks/pre-commit`. It performs the following actions before a commit is created:

1. Runs `pnpm run minify`.
2. Adds `github-markdown-light.min.css` to the commit.

The hook is enabled through Git's local `core.hooksPath` configuration:

```sh
git config core.hooksPath .githooks
```

The `prepare` pnpm script also configures this setting after dependency installation.
