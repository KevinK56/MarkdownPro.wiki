# Architecture & Building from Source

Markdown Pro is engineered as a **Hybrid Native WinUI 3 + Local Offline WebView2** desktop application targeting `.NET 8.0` (`net8.0-windows10.0.19041.0`).

---

## 1. Architectural Overview

```mermaid
flowchart TB
    subgraph WinUI3Process["MarkdownPro.exe (Native WinUI 3 Process)"]
        IPC["Single-Instance IPC\n(Mutex + NamedPipeServerStream)"]
        Menu["Native MenuBar & View Switcher\n(MainWindow.xaml)"]
        Sidebar["Explorer Sidebar & Multi-Tab Editor\n(MarkdownDocument / FolderNode / BulkFileItem)"]
        Session["Session & File Association Services\n(%LOCALAPPDATA%\\MarkdownPro\\session.json)"]
        Updater["GitHub UpdateService\n(api.github.com/repos/KevinK56/MarkdownPro)"]
    end

    subgraph WebView2Sandbox["WebView2 Local Sandbox (https://appassets.local/)"]
        PreviewHtml["Assets/Web/preview.html\n(GitHub Light/Dark + @media print CSS)"]
        Marked["Assets/Web/marked.min.js\n(Marked.js v15.0.12 GFM Parser)"]
        Mermaid["Assets/Web/mermaid.min.js\n(Mermaid.js v11.4.0 SVG Engine)"]
    end

    IPC --> Menu
    Sidebar -- "PostWebMessageAsJson (render / setTheme)" --> PreviewHtml
    PreviewHtml --> Marked
    Marked --> Mermaid
    Mermaid -- "WebMessageReceived (rendered timestamp & innerHTML)" --> Sidebar
```

### Key Architectural Decisions
1. **Why Hybrid WinUI 3 + WebView2?**
   - Native WinUI 3 (`TabView`, `MenuBar`, `ListView`, `FileOpenPicker`, `FileSavePicker`, `MicaBackdrop`) provides an authentic Windows 11 shell, instant startup in Editor-only mode, native file I/O, and multi-tab management.
   - **Mermaid.js v11.4.0** requires a full browser DOM and SVG layout engine (`getBBox()`, `<foreignObject>`, CSS computed styles) to calculate node and edge geometry, and PDF export relies on CSS `@media print` page-break rules (`CoreWebView2.PrintToPdfAsync`).
2. **100% Offline Virtual Host Mapping (`https://appassets.local/`)**:
   - `CoreWebView2.SetVirtualHostNameToFolderMapping("appassets.local", webAssetsFolder, CoreWebView2HostResourceAccessKind.Allow)` maps `Assets\Web\` directly into WebView2 without any external HTTP/CDN requests.
3. **Single-Instance Mutex + Named Pipe Forwarding**:
   - `App.xaml.cs` acquires `Local\MarkdownPro_SingleInstance_Mutex_v1` and listens on `NamedPipeServerStream("MarkdownPro_SingleInstance_Pipe_v1")`.
   - When a secondary process is launched by Windows Explorer (e.g., double-clicking a `.md` file), it forwards the file path over the Named Pipe to the primary process and exits immediately.

---

## 2. Repository & Solution Structure

```text
MarkdownPro/
├── .github/workflows/
│   └── build-and-release.yml       # Automated 4-job CalVer CI/CD release pipeline
├── Documents/
│   └── ImplementationPlan.md       # Technical specification & architecture plan
├── MarkdownPro/
│   ├── MarkdownPro/                # Primary WinUI 3 Application Project
│   │   ├── Assets/
│   │   │   ├── app.ico             # Multi-resolution application icon (16px–256px)
│   │   │   └── Web/                # 100% Offline rendering engine assets
│   │   │       ├── marked.min.js   # Marked.js v15.0.12
│   │   │       ├── mermaid.min.js  # Mermaid.js v11.4.0
│   │   │       └── preview.html    # Live preview host + GitHub/Print CSS
│   │   ├── Models/
│   │   │   ├── BulkFileItem.cs     # Queue model for Bulk Update (.md)
│   │   │   ├── FolderNode.cs       # Sidebar folder/file item model
│   │   │   └── MarkdownDocument.cs # Open tab document state & starter template
│   │   ├── Services/
│   │   │   ├── FileAssociationService.cs # HKCU .md ProgId & OpenWith registration
│   │   │   ├── SessionService.cs   # Trim-safe JSON session persistence
│   │   │   └── UpdateService.cs    # GitHub Releases checker & installer launcher
│   │   ├── App.xaml / App.xaml.cs  # Single-instance IPC + crash logger
│   │   ├── MainWindow.xaml         # Native WinUI 3 UI layout
│   │   ├── MainWindow.xaml.cs      # Editor, Sidebar, Bulk, Preview & Export logic
│   │   └── MarkdownPro.csproj      # .NET 8 WinUI 3 project file
│   └── MarkdownPro (Package)/      # MSIX Packaging Project
├── build-installer.bat             # Builds self-contained app + Inno Setup installer
├── build-portable.bat              # Builds self-contained app + Portable ZIP
├── generate-icon.ps1               # Generates Assets/app.ico
├── installer.iss                   # Inno Setup 6 script
├── LICENSE                         # GNU GPL v3.0 License & Terms of Use
├── nuget.config                    # NuGet package source configuration
└── MarkdownPro.slnx                # Visual Studio Solution
```

---

## 3. Building from Source

### Prerequisites
- **Windows 10** (build 19041+) or **Windows 11**
- **.NET 8.0 SDK**
- **Visual Studio 2022** (with *Windows application development* / WinUI 3 workload)
- [**Inno Setup 6**](https://jrsoftware.org/isdl.php) (`winget install JRSoftware.InnoSetup`) for compiling the `.exe` setup installer

### Option A: Build & Run in Visual Studio
1. Open `MarkdownPro.slnx` in Visual Studio 2022.
2. Select platform `x64` and configuration `Debug` or `Release`.
3. Press `F5` to build and run.

### Option B: Build Self-Contained Portable ZIP
Run from the repository root:
```bat
build-portable.bat
```
- Automatically computes the CalVer version (`YYYY.MM.DD.<CommitCount>`) or accepts an explicit version argument (`build-portable.bat 2026.10.08.1`).
- Builds the self-contained unpackaged WinUI 3 app (`WindowsPackageType=None`, `WindowsAppSDKSelfContained=true`), stages all `.dll`, `.pri`, `.xbf`, and `Assets\Web\*` files, and creates `publish\MarkdownPro-Portable-v{VERSION}-win-x64.zip`.

### Option C: Build Windows Setup Installer (`.exe`)
Run from the repository root:
```bat
build-installer.bat
```
- Builds the self-contained `win-x64` output, stages all WinUI 3 `.pri` and `.xbf` resources to `publish\win-x64\`, and compiles `installer.iss` via `ISCC.exe` into `installer_output\MarkdownPro-Setup-v{VERSION}.exe`.

---

## 4. Automated CI/CD Release Pipeline (`.github/workflows/build-and-release.yml`)

Every push to `master` / `main` (excluding documentation-only commits) or manual `workflow_dispatch` runs a 4-stage pipeline:
1. **Compute Release Version**: Generates `vYYYY.MM.DD.<CommitCount>` (or uses the custom version override).
2. **Build WinUI 3 App & Installer**: Generates `app.ico`, builds the self-contained `win-x64` WinUI 3 binary directory (including `.pri` and `.xbf` resources), packages the Portable `.zip`, and compiles `MarkdownPro-Setup-v*.exe` with Inno Setup 6.
3. **Publish GitHub Release**: Generates changelog notes from Git history and publishes both the Setup `.exe` and Portable `.zip` to GitHub Releases.
4. **Release Notification**: Optionally sends a release notification email if notification secrets are configured.

