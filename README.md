<div align="center">

# PlainMind

**100% Offline · Native Markdown · Free HD & Vector Export, No Watermark**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?logo=windows)](https://github.com)
[![Offline](https://img.shields.io/badge/Privacy-100%25%20Offline-16a34a)](#)
[![License](https://img.shields.io/badge/License-Proprietary%20%7C%20All%20Rights%20Reserved-dc2626)](./LICENSE)

*A lightweight, local-first Markdown mind mapping desktop app & CLI (~10 MB) with true vector PDF, HD PNG, SVG export, and XMind / FreeMind / OPML interoperability.*

[Features](#features) · [Formats](#supported-formats) · [CLI & Live Reload](#cli--live-reload) · [Keyboard Shortcuts](#keyboard-shortcuts) · [Privacy Policy](./PRIVACY.md) · [License](#license--author)

> **Note:** This repository serves as the official product homepage and documentation for PlainMind. PlainMind is **not open source**; source code is proprietary.

</div>

---

## Features

- **100% Offline & Local-First** — Zero cloud uploads, zero accounts, zero telemetry. Your notes never leave your machine.
- **Native `.md` Bidirectional Sync** — Edit Markdown on the left or manipulate the mind map on the right; headings, lists, `<br>` line breaks, notes/code blocks, and YAML frontmatter stay in sync without losing data.
- **3 Layouts & 6 Themes** — Mind Map (`mindmap`), Logic Right (`right`), and Org Chart (`org`), paired with Classic, Fresh, Ocean, Sunset, Monochrome, and Dark themes.
- **Free HD & Vector Export, No Watermark** — Export crisp `SVG`, 2x high-DPI `PNG`, and **true vector `PDF`** (automatically subsets system fonts so CJK text stays sharp and selectable).
- **10 Languages** — English, 简体中文, 繁體中文, 日本語, 한국어, Español, Français, Deutsch, Português, Русский.

## Supported Formats

| Format | Read | Write | Notes |
| --- | :---: | :---: | --- |
| **Markdown (`.md`)** | ✅ | ✅ | Native format; preserves frontmatter, notes, and node types |
| **XMind (`.xmind`)** | ✅ | ✅ | Writes `content.json` + `content.xml` (compatible with XMind 8 & 2024+) |
| **FreeMind (`.mm`)** | ✅ | ✅ | Compatible with FreeMind / Freeplane and `.mm` exports from Mubu / MindMaster |
| **OPML (`.opml`)** | ✅ | ✅ | Standard OPML 2.0 outline format |
| **SVG / PNG / PDF** | — | ✅ | Vector SVG, high-DPI PNG (`resvg`), and vector PDF (`svg2pdf`) |

## CLI & Live Reload

PlainMind ships with a standalone `plainmind-cli.exe` for automation and AI-assisted workflows:

```powershell
# Launch GUI with live file-watching reload (auto-refreshes when modified externally)
plainmind.exe mindmap.md

# Convert between .md, .xmind, .mm, and .opml
plainmind-cli.exe convert input.xmind -o output.md

# Headless export to SVG, PNG, or vector PDF
plainmind.exe export mindmap.md -o out.pdf --layout mindmap --theme ocean

# Start built-in MCP (Model Context Protocol) stdio server
plainmind.exe mcp
```

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Tab` | Add child node |
| `Enter` | Add sibling node |
| `F2` / Double-click | Edit node text |
| `Space` | Collapse / expand branch |
| `Del` / `Backspace` | Delete selected node |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+S` / `Ctrl+O` | Save / Open |
| `Ctrl+Wheel` / Drag | Zoom / Pan canvas |
| `F1` | Open Help |

## License & Author

**Proprietary — All Rights Reserved.** See [LICENSE](./LICENSE).

- **Not open source**
- **No commercial use** without prior written authorization
- **No free redistribution, mirroring, or repackaging** of binaries or installers
- **Privacy Policy:** [PRIVACY.md](./PRIVACY.md) (100% offline, zero data collection)

**Author & Custom Requests**

- Website: <https://jinzema.github.io/PlainMind/>
- GitHub: <https://github.com/jinzema/PlainMind>
- LinkedIn: <https://www.linkedin.com/in/majinze>
