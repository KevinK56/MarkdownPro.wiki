# Troubleshooting & FAQ

This page covers common questions, configuration locations, file association tips, and diagnostic logs for **Markdown Pro**.

---

## 1. Frequently Asked Questions (FAQ)

### Q: Does Markdown Pro send any of my Markdown files or Mermaid diagrams over the internet?
**No.** All Markdown compilation (`Marked.js v15.0.12`) and Mermaid diagram rendering (`Mermaid.js v11.4.0`) execute **100% locally** inside an offline WebView2 virtual host (`https://appassets.local/`). The only network request Markdown Pro ever makes is a `GET` request to `https://api.github.com/repos/KevinK56/MarkdownPro/releases/latest` to check if a newer version of the app is available (which can be disabled under **Preferences → Check for Updates on Startup**).

### Q: Why does Markdown Pro start in Editor-Only mode instead of Split Preview?
By design, Markdown Pro opens in **Editor** mode on startup for instant, distraction-free writing and fast window initialization. Click **Split Preview** or **Full Preview** on the top-right toolbar at any time to view the live rendered output.

### Q: When I double-click a `.md` file in Windows Explorer, does it open a new window or a new tab?
It opens a **new tab inside your already-running Markdown Pro window** and brings that window to the foreground. Markdown Pro uses a local Mutex and Named Pipe (`MarkdownPro_SingleInstance_Pipe_v1`) to forward file activations to the active instance.

### Q: How do I make Markdown Pro my default app for `.md` files?
1. In Markdown Pro, click **Preferences → Set as Default App for `.md` Files...**.
2. Markdown Pro registers the `MarkdownPro.Document` ProgId under `HKEY_CURRENT_USER` and opens the Windows **Default Apps** settings page.
3. Search for `.md` in Windows Default Apps and select **Markdown Pro**.

---

## 2. Where Are Settings & Logs Stored?

Markdown Pro stores all user preferences and diagnostic logs in your local user profile folder:

```text
%LOCALAPPDATA%\MarkdownPro\
├── session.json    # Saved open tabs, last opened folder, sidebar state, theme & update preferences
└── crash.log       # Diagnostic exception log (only created if an unhandled exception occurs)
```

- **Installed Application Folder**:
  ```text
  %LOCALAPPDATA%\Programs\Markdown Pro\
  ```
- **Temporary Update Downloads**:
  ```text
  %TEMP%\MarkdownPro_Updates\
  ```

---

## 3. Resetting Your Workspace Session

If you ever want to reset Markdown Pro back to its factory-default starter state (clearing remembered tabs, folder path, and license/default-app prompts):
1. Close **Markdown Pro**.
2. Delete `%LOCALAPPDATA%\MarkdownPro\session.json` (press `Win + R`, type `%LOCALAPPDATA%\MarkdownPro`, and press `Enter`).
3. Launch **Markdown Pro** again.

---

## 4. Troubleshooting Mermaid Diagrams

### Diagram Shows `Mermaid Syntax Error: ...`
- Markdown Pro isolates syntax errors per diagram so the rest of your document continues rendering normally.
- Common causes:
  - Unquoted parentheses or brackets inside a node label—wrap complex label text in double quotes:
    ```markdown
    ```mermaid
    flowchart LR
        A["Node Label (with parentheses)"] --> B["Second Node [v1.0]"]
    ```
    ```
  - Missing arrow head (`-->` vs `->` in `graph` / `flowchart` diagrams).
- Check **Tools → Mermaid v11.4.0 Guide** inside the app for copyable syntax examples.

---

## 5. Reporting Issues

If you encounter a bug or have a feature request:
1. Check if `%LOCALAPPDATA%\MarkdownPro\crash.log` exists and copy any relevant stack trace entries.
2. Open an issue on GitHub: [**https://github.com/KevinK56/MarkdownPro/issues**](https://github.com/KevinK56/MarkdownPro/issues).

