# Welcome to the Markdown Pro Wiki

**Markdown Pro** is a native **WinUI 3** dual-pane Markdown and **Mermaid.js v11.4.0** authoring environment, document explorer, bulk file merger, and print-ready PDF exporter built for Windows 10 and Windows 11.

All Markdown compilation (`Marked.js v15.0.12`) and diagram rendering (`Mermaid.js v11.4.0`) run **100% locally and offline** on your machine—ensuring complete privacy and zero external network dependencies for your documents.

---

## 🧭 Quick Navigation

| Guide | Description |
| :--- | :--- |
| [**Installation & Updates**](Installation-and-Updates) | How to install via the Windows Setup Wizard or Portable ZIP, accept terms, associate `.md` files, and use automatic GitHub updates. |
| [**User Guide & Workspace**](User-Guide-and-Workspace) | Complete walkthrough of the native `File \| Tools \| Preferences` menu bar, multi-tab dark editor, explorer sidebar, and view modes (`Editor`, `Split Preview`, `Full Preview`). |
| [**Markdown & Mermaid Authoring**](Markdown-and-Mermaid-Authoring) | GitHub Flavored Markdown (GFM) syntax reference, Mermaid v11.4.0 node shapes, custom CSS styling, diagram templates, and isolated diagram error handling. |
| [**Bulk Import & PDF Export**](Bulk-Import-and-PDF-Export) | Combining up to 20 `.md` files in custom order with automatic page breaks, exporting to `.md`, `.html`, and `.pdf`, and using print page-break dividers. |
| [**Keyboard Shortcuts**](Keyboard-Shortcuts) | Quick reference for all keyboard accelerators (`Ctrl+N`, `Ctrl+O`, `Ctrl+Shift+O`, `Ctrl+S`, `Ctrl+Shift+S`, `Ctrl+P`, `Ctrl+B`, `Ctrl+I`). |
| [**Architecture & Building from Source**](Architecture-and-Building-from-Source) | Technical architecture (Hybrid WinUI 3 + WebView2 `appassets.local`), solution structure, local build scripts (`build-installer.bat`, `build-portable.bat`), and CI/CD pipeline. |
| [**Troubleshooting & FAQ**](Troubleshooting-and-FAQ) | Solutions for common questions, default file associations, session state, and diagnostic crash logs (`%LOCALAPPDATA%\MarkdownPro\`). |

---

## ✨ Highlights at a Glance

```mermaid
flowchart LR
    A["Multi-Tab Dark Editor\n(WinUI 3 + Line Numbers)"] --> B["Local Marked.js v15.0.12\n(GFM HTML Parser)"]
    C["Bulk .md Merger\n(Up to 20 Files)"] --> A
    B --> D["Local Mermaid v11.4.0\n(Offline SVG Engine)"]
    D --> E["Live WebView2 Preview\n(Light / Dark Themes)"]
    E --> F["Export Pipeline\n(.md / .html / Print PDF)"]
```

- **100% Offline & Private**: Bundled client assets served via virtual host mapping (`https://appassets.local/`) with zero CDN calls.
- **Single-Instance Tab Forwarding**: Opening any `.md`, `.markdown`, `.mdown`, `.mkd`, or `.txt` file from Windows Explorer automatically opens a new tab inside your already-running Markdown Pro window.
- **Persistent Workspace Session**: Remembers your open tabs, active document, open folder tree, sidebar visibility, and preview theme between launches.
- **Built-in GitHub Auto-Updater**: Checks [GitHub Releases](https://github.com/KevinK56/MarkdownPro/releases) for newer versions and upgrades your installation in-place with one click.

