# Lyra Extensions Registry

This repository hosts the official extension registry for [Lyra IDE](https://github.com/anirbanbhat/lyra-ide).

Lyra fetches `registry.json` from this repo to populate the Extensions marketplace.

## How to Register Your Extension

1. **Fork** this repository
2. **Add** your extension entry to `registry.json`
3. **Submit** a pull request

### Registry Entry Format

Each entry in the `extensions` array must have:

```json
{
  "name": "your-extension-id",
  "displayName": "Your Extension Name",
  "version": "1.0.0",
  "description": "A brief description of what your extension does",
  "author": "Your Name",
  "type": "plugin",
  "url": "",
  "repository": "https://github.com/your-username/your-extension.git"
}
```

| Field         | Required | Description                                                    |
|---------------|----------|----------------------------------------------------------------|
| `name`        | Yes      | Unique identifier (lowercase, hyphens). Must match `package.json` `name`. |
| `displayName` | Yes      | Human-readable name shown in the marketplace.                  |
| `version`     | Yes      | Semver version string.                                         |
| `description` | Yes      | Short description (one sentence).                              |
| `author`      | Yes      | Author name or organization.                                   |
| `type`        | Yes      | One of: `theme`, `language-pack`, `plugin`.                    |
| `url`         | Yes      | Homepage or documentation URL (can be empty string).           |
| `repository`  | No       | Git clone URL. If provided, Lyra clones the repo on install.   |

### Extension Types

- **`theme`** — Color themes for the editor
- **`language-pack`** — Language support (syntax highlighting, etc.)
- **`plugin`** — General-purpose extensions (preview panels, tools, etc.)

## Requirements for Your Extension Repo

Your extension repository must contain a `package.json` with `"lyra-extension": true`:

```json
{
  "name": "your-extension-id",
  "displayName": "Your Extension Name",
  "version": "1.0.0",
  "description": "What your extension does",
  "author": "Your Name",
  "type": "plugin",
  "lyra-extension": true,
  "main": "index.js"
}
```

Include a `README.md` — it will be displayed when users click on your extension in the marketplace.

## Currently Registered Extensions

| Extension | Description | Author |
|-----------|-------------|--------|
| [lyra-markdown-preview](https://github.com/anirbanbhat/lyra-markdown-preview) | Live Markdown preview with Mermaid diagram support and PDF export | Lyra |
| [lyra-vim-keys](https://github.com/anirbanbhat/lyra-vim-keys) | Vim-style keyboard shortcuts for the editor | Lyra Community |
