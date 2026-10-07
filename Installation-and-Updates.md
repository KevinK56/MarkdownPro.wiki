# Installation & Updates

Markdown Pro is distributed in two formats on the [**GitHub Releases**](https://github.com/KevinK56/MarkdownPro/releases/latest) page:
1. **Windows Setup Installer (`MarkdownPro-Setup-vYYYY.MM.DD.X.exe`)** — *Recommended*
2. **Portable ZIP Archive (`MarkdownPro-Portable-vYYYY.MM.DD.X-win-x64.zip`)**

Both packages are **self-contained** (`win-x64`) and include the .NET 8 and Windows App SDK (WinUI 3) runtime components, so no separate runtime installation is required.

---

## 1. Installing via the Setup Wizard (Recommended)

1. Download the latest `MarkdownPro-Setup-v*.exe` from [**GitHub Releases**](https://github.com/KevinK56/MarkdownPro/releases/latest).
2. Run the installer executable.
3. **License & Terms of Use**: Review the GNU General Public License v3.0 (GPL-3.0) & Terms of Use and select **I accept the agreement** to continue.
4. **Additional Tasks**:
   - **Create a desktop shortcut**: Places a *Markdown Pro* shortcut on your Desktop.
   - **Associate `.md`, `.markdown`, `.mdown`, and `.mkd` files**: Registers Markdown Pro in Windows Explorer so you can double-click or right-click → *Open with → Markdown Pro*.
5. Click **Install**.

### Single-Instance In-Place Upgrades
- Markdown Pro installs per-user into `%LOCALAPPDATA%\Programs\Markdown Pro`.
- Whenever you run a newer installer—or trigger an in-app update—the setup wizard automatically:
  1. Closes any running `MarkdownPro.exe` process.
  2. Cleans up any older installation entries or stale runtime files.
  3. Upgrades your installation in-place while preserving your session settings and open documents.

---

## 2. Portable ZIP Installation

If you prefer not to run an installer:
1. Download `MarkdownPro-Portable-v*-win-x64.zip` from [**GitHub Releases**](https://github.com/KevinK56/MarkdownPro/releases/latest).
2. Extract the entire ZIP archive to a folder of your choice (e.g., `C:\Tools\MarkdownPro\`).
3. Launch `MarkdownPro.exe`.

> **Important**: Keep all extracted files (`.dll`, `.pri`, `.xbf`, and the `Assets\Web` folder) together in the same directory as `MarkdownPro.exe`.

---

## 3. First-Run License Acceptance & Default App Prompt

On your first launch of Markdown Pro:
1. **License & Terms of Use**: If not yet accepted in your user profile, a dialog displays the GNU GPL v3.0 License and Offline Privacy Notice. Click **I Accept** to save your acceptance in `%LOCALAPPDATA%\MarkdownPro\session.json`.
2. **Default `.md` Handler Prompt**: Markdown Pro checks if it is registered as your default handler for `.md` files. You can choose:
   - **Set as Default**: Registers the `.md`, `.markdown`, `.mdown`, and `.mkd` file associations under `HKEY_CURRENT_USER` and opens Windows *Default Apps* settings.
   - **Later**: Asks again next launch.
   - **Don't Ask Again**: Suppresses the startup prompt permanently (you can still trigger it manually anytime via **Preferences → Set as Default App for .md Files...**).

---

## 4. Automatic GitHub Update Service

Markdown Pro includes a built-in `UpdateService` that queries the official GitHub Releases API (`https://api.github.com/repos/KevinK56/MarkdownPro/releases/latest`).

```mermaid
sequenceDiagram
    participant App as Markdown Pro
    participant GH as GitHub Releases API
    participant Temp as %TEMP%\MarkdownPro_Updates
    participant Setup as Inno Setup Installer

    App->>GH: GET /repos/KevinK56/MarkdownPro/releases/latest
    GH-->>App: Latest Tag (vYYYY.MM.DD.X) & Asset URLs
    alt Newer Version Available
        App->>App: Show Top Update Banner with Size & Version
        App->>Temp: Download MarkdownPro-Setup-v*.exe (with Progress Bar)
        App->>Setup: Launch /VERYSILENT /CLOSEAPPLICATIONS /RESTARTAPPLICATIONS
        App->>App: Save Session & Exit
        Setup->>App: Upgrade Files In-Place & Relaunch Markdown Pro
    end
```

### Managing Updates
- **Automatic Startup Check**: Controlled via **Preferences → Check for Updates on Startup** (enabled by default). Runs silently 2.5 seconds after startup so it never slows down window launch.
- **Manual Check**: Click **Preferences → Check for Updates...** at any time.
- **One-Click Download & Install**: When a newer version is available, an attention banner appears at the top of the workspace with:
  - **Download & Install**: Downloads the new installer with a live progress bar, saves your session, runs the silent upgrade, and restarts Markdown Pro.
  - **Release Notes**: Opens the GitHub Release changelog in your browser.
  - **Dismiss**: Hides the banner for the current session.

