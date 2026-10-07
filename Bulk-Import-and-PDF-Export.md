# Bulk Import & PDF Export

Markdown Pro includes a dedicated **Bulk Import (`.md`)** engine and a print-optimized **PDF / HTML Export** pipeline designed for assembling multi-file technical documentation, books, and specifications.

---

## 1. Bulk Import (`Tools → Bulk Update (.md)...`)

The Bulk Import tool lets you merge up to **20 Markdown (`.md`) files** into a single document with automatic PDF page-break dividers between each file.

```mermaid
flowchart LR
    Select["1. Choose up to 20 .md Files"] --> Queue["2. Reorder (↑ / ↓) or Remove (✕)"]
    Queue --> Extract["3. Click 'Extract & Append Files'"]
    Extract --> Merge["4. Inserts Page-Break Dividers +\nFile Boundary Comments"]
    Merge --> Editor["5. Switches to Editor &\nRenders Live Preview"]
```

### How to Use Bulk Import
1. Open **Tools → Bulk Update (`.md`)...** from the top menu bar.
2. Click **Choose Markdown Files (`.md`)...** and select one or more `.md` files (up to **20 files** total across multiple selections).
3. Use the queue controls on each row to:
   - **Move Up (`↑`)**: Move the file earlier in the merge order.
   - **Move Down (`↓`)**: Move the file later in the merge order.
   - **Remove (`✕`)**: Remove a single file from the queue, or click **Clear All** in the card header.
4. Click **Extract & Append Files**.

### Smart Replace vs. Append Behavior
- **Smart Replace**: If the active editor tab is empty *or* still contains the default `"# Welcome to Markdown Pro"` starter template, the combined content **replaces** the starter text cleanly.
- **Smart Append**: If the active editor tab already contains your own work, Markdown Pro **appends** the merged files to the end of your document, separated by `<div style="page-break-after: always;"></div>`.
- **File Boundary Markers**: Each merged file is preceded by an HTML comment (`<!-- BEGIN FILE: filename.md -->`) so you can easily locate file boundaries in the editor without affecting the rendered output.

---

## 2. Manual PDF Page Breaks

To force a new page at any point in your exported PDF or printed document, insert the following HTML snippet on its own line:

```html
<div style="page-break-after: always;"></div>
```

You can insert this in three ways:
1. **Menu Bar**: Click **Tools → Insert Snippet → PDF Page Break Divider**.
2. **Help & Syntax Tab**: Open **Tools → Help & Markdown Syntax** and click the `<div style="page-break-after: always;"></div>` box to copy it to your clipboard.
3. **Bulk Import**: Automatically inserted between every file when merging via **Bulk Update**.

---

## 3. Exporting Your Document (`File → Export`)

| Export Option | Output Format | Description |
| :--- | :--- | :--- |
| **Markdown (`.md`)...** | `.md` (UTF-8) | Saves the raw Markdown source from the active editor tab. |
| **HTML Document (`.html`)...** | `.html` (UTF-8) | Exports a complete standalone HTML5 document with GitHub typography, tables, and inline Mermaid `<svg>` diagrams. |
| **Export PDF (`.pdf`)...** | `.pdf` | Re-runs the full Markdown + Mermaid render pipeline, waits `300ms` for SVG layout completion, and generates a vector PDF via `CoreWebView2.PrintToPdfAsync`. |
| **Copy Rendered HTML** | Clipboard | Copies the compiled `output.innerHTML` string directly to the system clipboard for pasting into CMS/web editors. |
| **Print... (`Ctrl+P`)** | System Print UI | Opens the browser print preview dialog with `@media print` rules applied. |

### Print & PDF Optimization Rules (`@media print`)
When generating a PDF or printing:
- The preview background automatically normalizes to crisp white (`#ffffff`) with dark ink (`#000000`), even if you were authoring in **Dark Preview** mode.
- `<pre>`, `<blockquote>`, `<table>`, and `.mermaid` diagram containers use `page-break-inside: avoid` so diagrams and code blocks are not sliced in half across page boundaries.

