<div align="center">
  <img src="images/icon.png" alt="Power Setting Manager Logo" width="96" height="96" />
  <h1>Power Setting Manager</h1>
  <p>Windows 11 Fluent desktop utility for managing power idle timeouts, presets, backups, and automated power-saving rules.</p>
  <p><strong>Private Development Repository</strong> — Source code, installer configuration, and release tooling.</p>
</div>

---

## Overview

**Power Setting Manager** is a Windows 10/11 desktop application built on Electron that replaces legacy batch scripts with a modern Fluent user interface for configuring `powercfg` settings. It manages Plugged In (AC) and On Battery (DC) timeouts, custom presets, Never Mode with autonomous restart recovery, hardware lid and button actions, and Windows Task Scheduler automation. Check `package.json` (`"version"`) for the current application version.

---

## Tech Stack

- **Electron** — Cross-process desktop runtime (`main.js`, `preload.js`, Chromium renderer with `contextIsolation` and `sandbox` enabled).
- **Node.js** — Main-process execution engine, atomic JSON persistence, and build helper scripts.
- **HTML / CSS / JavaScript** — Vanilla renderer interface styled with Windows 11 Fluent design tokens in `renderer/`.
- **Vite** — Browser-preview development server (`npm run dev`).
- **electron-builder & NSIS** — Windows installer packaging (`build/installer.nsh`, per-user NSIS setup with custom directory validation).
- **Windows System Binaries** — Direct `execFile` integration with `powercfg.exe`, `schtasks.exe`, `powershell.exe`, `icacls.exe`, `net.exe`, and `control.exe`.

---

## Project Structure

```text
├── README.md                              # Private developer documentation (this file)
├── RELEASE.ps1                            # Automates image staging, checksums, release notes, and GitHub Release
├── release/
│   └── RELEASE_NOTES.template.md          # GitHub Release notes template (also used by electron-builder as output)
├── images/
│   └── icon.png                           # Real application icon (copied from public/icon.png)
├── public-repo-files/
│   ├── README.md                          # User-facing public README uploaded to the public repository
│   └── images/
│       └── icon.png                       # Public copy of the icon used by public-repo-files/README.md
├── assets/
│   └── BackupPowerPlan.pow                # Bundled power plan template for import and recovery
├── build/
│   ├── icon.ico                           # Multi-resolution Windows app and installer icon
│   └── installer.nsh                      # Custom NSIS per-user smart install folder and uninstaller rules
├── lib/
│   ├── bgAgent.js                         # Persistent background automation orchestrator
│   ├── planSwitchTask.js                  # AC/DC automatic power plan switcher task generator
│   ├── powerSaverTask.js                  # Smart AC and Battery % power-saving task generator
│   ├── powercfg.js                        # Low-level powercfg.exe query and configuration engine
│   ├── restoreTask.js                     # Autonomous Never Mode restart restore task generator
│   ├── securityHardening.js               # NTFS/Task Scheduler ACL hardening via icacls.exe
│   ├── storage.js                         # Atomic JSON persistence for presets, backups, and settings
│   └── taskWatchdog.js                    # Scheduled task and default-plan self-repair watchdog
├── public/
│   ├── favicon.ico                        # Web preview favicon
│   └── icon.png                           # Source 256x256 application icon
├── renderer/
│   ├── app.js                             # Fluent UI state controller, views, modals, and shortcuts
│   ├── icon.png                           # Renderer titlebar and About modal icon
│   ├── index.html                         # Application shell HTML
│   └── styles.css                         # Fluent Light/Dark theme and layout styles
├── scripts/
│   ├── check-icon.js                      # Verifies or rebuilds multi-size build/icon.ico from icon.png
│   ├── ensure-wincodesign.js              # Prepares winCodeSign cache cleanly on Windows
│   └── sign-windows.js                    # Authenticode hook for PFX, Azure Trusted Signing, or SignPath CI
├── index.html                             # Root entry point used by browser preview
├── main.js                                # Electron main process, single-instance lock, IPC API
├── package.json                           # App metadata, scripts, and electron-builder configuration
└── preload.js                             # Strict ContextBridge preload API
```

---

## Requirements

- **Windows 10 or Windows 11 (64-bit)** for live `powercfg.exe` / `schtasks.exe` testing and Windows NSIS installer builds.
- **Node.js and npm** to install dependencies and run `electron` (`^33.2.1`), `electron-builder` (`^25.1.8`), and `vite` (`^8.3.0`).
- **PowerShell and GitHub CLI (`gh`)** to execute `RELEASE.ps1`.

---

## Setup & Development

Install dependencies:

```bash
npm install
```

Run the Electron desktop application locally:

```bash
npm start
```

Run the Vite browser preview (uses renderer mock mode when `window.api` is absent):

```bash
npm run dev
```

Verify JavaScript syntax across main, preload, library, renderer, and build scripts:

```bash
npm run check
npm run lint
```

---

## Build

Run pre-build checks (syntax validation, icon check, `winCodeSign` cache preparation) and build the Windows NSIS installer into `release/`:

```bash
npm run dist
```

The generated installer filename matches `"${productName} Setup ${version}.${ext}"` inside `release/` (see `"version"` in `package.json`).

**If the build fails:** Copy the full console error output. NSIS failures in `build/installer.nsh` are normally resolved by including required headers (`LogicLib.nsh`, `nsDialogs.nsh`), wrapping installer-only and uninstaller-only blocks in `!ifndef BUILD_UNINSTALLER` / `!ifdef BUILD_UNINSTALLER`, placing custom functions inside `customPageAfterChangeDir` so `MUI2.nsh` and `multiUser.nsh` constants are defined first, avoiding custom `File` commands, and never patching `node_modules`.

---

## Code Signing

Windows Authenticode signing is handled by `scripts/sign-windows.js` using SHA-256 (`/fd SHA256`) and RFC 3161 timestamping (`/tr` + `/td SHA256`) during `electron-builder` packaging. Configure credentials strictly through environment variables (never commit certificates, passwords, or tokens):

- **PFX Certificate:** `CSC_LINK` + `CSC_KEY_PASSWORD` (or `WINDOWS_CERT_PFX` + `WINDOWS_CERT_PASSWORD`), optional `TIMESTAMP_SERVER`.
- **Microsoft Azure Trusted Signing:** `AZURE_SIGNING_ENDPOINT`, `AZURE_SIGNING_ACCOUNT`, `AZURE_SIGNING_PROFILE`, and authentication variables (`AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`), plus optional `AZURE_SIGNING_DLIB_PATH` and `AZURE_SIGNING_METADATA_PATH`.
- **SignPath CI:** Set `SIGNPATH_EXTERNAL_SIGN=true` when signing is executed externally in the CI workflow.

When none of these environment variables are set, `npm run dist` succeeds, skips signing, and prints a warning noting that the produced installer is unsigned.

---

## Releasing a New Version

> **Release Folder Safety:** `directories.output` is set to `release/`, which also stores `release/RELEASE_NOTES.template.md`. `.gitignore` keeps `release/RELEASE_NOTES.template.md` tracked while ignoring `.exe`, `.blockmap`, `.yml`, `win-unpacked/`, and rendered `release/RELEASE_NOTES.md`. Never delete the entire `release/` folder when cleaning stale temporary files (`win-unpacked`, `*.nsis.7z`, `__uninstaller*.exe`).

1. Update the software version manually in `package.json` (`"version"`) and in the Settings/About version labels inside `renderer/app.js` before running any documentation or release steps. Automated scripts never edit the version number.
2. Regenerate `README.md`, `public-repo-files/README.md`, and `release/RELEASE_NOTES.template.md` so documentation and changelog notes match the release, and make sure every real image is copied into both `images/` and `public-repo-files/images/`.
3. Rebuild `public-repo-files/` (`README.md` + `images/`) without running a build (useful whenever images or the public README change):
   ```powershell
   .\RELEASE.ps1 -PrepareOnly
   ```
4. Build the Windows installer:
   ```bash
   npm run dist
   ```
5. Preview the release output and staging directory with a dry run:
   ```powershell
   .\RELEASE.ps1 -DryRun
   ```
6. Publish the release to the public GitHub repository (requires `gh auth login` or `GH_TOKEN`, and optional `PUBLIC_REPO` environment variable):
   ```powershell
   .\RELEASE.ps1
   ```
7. Upload the staged `public-repo-files/` directory (`README.md` and `images/`) to the public repository root.

---

## Public Repository

The public GitHub repository holds only the public `README.md`, the `images/` folder, and the released Windows `.exe` installer inside GitHub Releases at [https://github.com/DinethPansiluW/Power-Setting-Manager/releases/latest](https://github.com/DinethPansiluW/Power-Setting-Manager/releases/latest). Source code, build scripts, and signing configurations remain strictly in this private repository.

---

## Developer

Created by **Dineth Pansilu Wickramasinghe** (`@DinethPansiluW`)

- **GitHub:** [github.com/DinethPansiluW](https://github.com/DinethPansiluW)
- **LinkedIn:** [linkedin.com/in/dinethpansiluw](https://www.linkedin.com/in/dinethpansiluw)
- **Telegram:** [t.me/DinethPansiluW](https://t.me/DinethPansiluW)
- **Instagram:** [instagram.com/DinethPansiluW](https://instagram.com/DinethPansiluW)
- **Facebook:** [facebook.com/DinethPansiluW](https://facebook.com/DinethPansiluW)
- **WhatsApp:** [wa.me/DinethPansiluW](https://wa.me/DinethPansiluW)
