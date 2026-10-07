# User Guide & Workspace

Markdown Pro provides a clean, distraction-free Windows 11 authoring environment with a native top menu bar, a quick view-mode switcher, a collapsible Explorer Sidebar, a multi-tab dark code editor, and a real-time WebView2 preview pane.

---

## 1. Workspace Layout

```mermaid
flowchart TB
    subgraph TopBar["Top Header Bar"]
        MenuBar["Left: Native MenuBar (File | Tools | Preferences)"]
        ViewBtns["Right: View Mode Switcher (Editor | Split Preview | Full Preview)"]
    end

    subgraph MainWorkspace["Main Workspace Grid"]
        Sidebar["Left Column: Explorer Sidebar\n- Open Documents List\n- Open Folder Tree"]
        CenterPane["Center Column: Authoring Workspace\n- Multi-Tab Dark Editor (#1e1e1e)\n- Bulk Import (.md)\n- Help & Syntax\n- Mermaid v11.4.0 Guide"]
        RightPane["Right Column: Live Preview Card\n- Marked.js + Mermaid v11.4.0\n- Light / Dark Preview Theme"]
    end

    TopBar --> MainWorkspace
```

---

## 2. Top Menu Bar (`File | Tools | Preferences`)

All file operations, authoring tools, snippets, and settings are organized in standard Windows dropdown menus on the top-left:

### 📁 `File` Menu
- **New Document (`Ctrl+N`)**: Creates a new untitled Markdown tab (`Untitled-1.md`, `Untitled-2.md`, etc.).
- **Open File... (`Ctrl+O`)**: Opens one or more `.md`, `.markdown`, `.mdown`, `.mkd`, or `.txt` files into tabs.
- **Open Folder... (`Ctrl+Shift+O`)**: Opens a directory in the left **Explorer Sidebar** so you can browse and edit Markdown files across subfolders.
- **Save (`Ctrl+S`)**: Saves the active document in-place (or prompts *Save As* if untitled).
- **Save As... (`Ctrl+Shift+S`)**: Saves the active document to a new file path.
- **Export**:
  - **Markdown (`.md`)...**: Exports raw Markdown text (`markdownpro-doc-{timestamp}.md`).
  - **HTML Document (`.html`)...**: Exports a standalone, GitHub-styled HTML document with embedded SVG diagrams.
  - **Export PDF (`.pdf`)...**: Compiles all Markdown and Mermaid diagrams, waits `300ms`, and exports a print-formatted PDF using `CoreWebView2.PrintToPdfAsync`.
  - **Copy Rendered HTML**: Copies the compiled `innerHTML` directly to your Windows clipboard.
- **Print... (`Ctrl+P`)**: Opens the native print preview dialog (`CoreWebView2PrintDialogKind.Browser`).

### 🛠️ `Tools` Menu
- **Markdown Editor**: Switches the main authoring pane to the Multi-Tab Dark Code Editor.
- **Bulk Update (`.md`)...**: Switches to the Bulk Import tool to combine up to 20 `.md` files.
- **Help & Markdown Syntax**: Opens the interactive Markdown cheat sheet and PDF page-break snippet copy tool.
- **Mermaid v11.4.0 Guide**: Opens the interactive Mermaid node shape, CSS styling, and template reference.
- **Insert Snippet**:
  - **Bold (`Ctrl+B`)**: Wraps the current editor selection in `**...**`.
  - **Italic (`Ctrl+I`)**: Wraps the current editor selection in `*...*`.
  - **Markdown Table**: Inserts a GFM table template at the cursor.
  - **Mermaid Diagram**: Inserts a fenced ```` ```mermaid ```` block at the cursor.
  - **PDF Page Break Divider**: Inserts `<div style="page-break-after: always;"></div>` at the cursor.
- **Clear Editor Workspace...**: Prompts for confirmation (`"Clear workspace?"`) and empties the active editor buffer.

### ⚙️ `Preferences` Menu
- **Show Explorer Sidebar**: Toggles the left **Open Documents / Open Folder** sidebar on or off.
- **Preview Theme**:
  - **Light Preview** *(Default)*: GitHub Light styling (`#ffffff` card background, dark text).
  - **Dark Preview**: GitHub Dark styling (`#0d1117` card background, `#c9d1d9` text).
- **Set as Default App for `.md` Files...**: Registers file associations and opens Windows *Default Apps* settings.
- **Check for Updates on Startup**: Toggles automatic GitHub release checks on launch.
- **Check for Updates...**: Manually checks GitHub Releases for a newer version.
- **License & Terms of Use...**: Displays the GNU General Public License v3.0 (GPL-3.0) and Privacy Notice.
- **About Markdown Pro**: Displays current version info and repository links.

---

## 3. View Mode Switcher (`Editor | Split Preview | Full Preview`)

On the top-right of the toolbar, three quick-toggle buttons control the workspace layout:

1. **Editor** *(Startup Default)*: Dedicates 100% of the workspace width to the authoring pane for focused writing.
2. **Split Preview**: Displays the Editor and the Live Preview side-by-side in equal `50% / 50%` columns.
3. **Full Preview**: Collapses the top menu bar, sidebar, and editor so the **Live Preview** fills 100% of the window (`max-width: 1100px` centered document container). Click the collapse button in the top-right of the preview card to return to your previous view.

---

## 4. Explorer Sidebar (Open Documents & Open Folder)

The left sidebar is divided into two sections:

### Open Documents
- Lists all currently open tabs with a dirty indicator (`*`) when a file has unsaved edits.
- Click any item to switch to that tab, or click its `✕` button to close it (with a **Save / Don't Save / Cancel** prompt if modified).

### Open Folder
- Displays all subfolders and Markdown files (`.md`, `.markdown`, `.mdown`, `.mkd`, `.txt`) inside the selected root directory.
- Includes a `.. (Parent Folder)` node to navigate up within your opened workspace folder.
- Header quick actions:
  - **`+` (New `.md` File in Open Folder)**: Prompts for a filename, creates the `.md` file on disk in the current folder, refreshes the tree, and opens it in a new tab.
  - **`↻` (Refresh Folder Tree)**: Re-scans the current directory.
  - **`📁` (Choose Folder...)**: Opens the folder picker (`Ctrl+Shift+O`).

---

## 5. Multi-Tab Dark Editor & Status Bar

- **Tab Bar**: Supports opening multiple files simultaneously, drag-and-drop tab reordering, `+` new tab creation, and `✕` tab closing.
- **Synchronized Line Numbers Gutter**: Automatically tracks line count and vertical scroll offset alongside the dark `#1e1e1e` code editor.
- **Status Bar (`#007acc`)**: Displays:
  - Left: Full file path (or `Starter Workspace` / `Unsaved Document`).
  - Right: Live cursor position (`Ln X, Col Y`), word and character counts (`Words: X | Chars: Y`), and encoding (`UTF-8`).

