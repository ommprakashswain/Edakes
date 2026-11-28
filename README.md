# Edakes Desktop App

Edakes turns an Android phone into a full Android desktop workspace on Windows 11 — wired over USB or wirelessly over the phone's own hotspot — with nothing installed on the phone.

## Key Properties
- **Offline & direct:** Communicates strictly between your PC and phone over USB or the phone's hotspot. No router, no account, no cloud relay, no telemetry, and no update checker.
- **Native desktop continuation:** Apps already open on your phone move onto the Windows desktop window on launch and return to your phone when closed.
- **Transparent open-source engine:** Built on `scrcpy` v5.0.1 by Genymobile (Apache 2.0) with two small public patches to `scrcpy-server`. Unofficial; not affiliated with Google or Genymobile.
- **Tested hardware:** Tested on Windows 11, Android 17, Redmi Note 7 Pro. Other phones and older Android/Windows versions are untested.

## Architecture
- **Frontend (`src/`):** React + TypeScript + Vite + Tailwind CSS v4 with bundled `@fontsource/figtree` and `lucide-react` icons. In browser previews without Tauri (`window.__TAURI_INTERNALS__` absent), a local mock bridge plus a dev-only scenario switcher (`import.meta.env.DEV`) simulate all states.
- **Backend (`src-tauri/`):** Thin, strictly typed Tauri v2 Rust wrapper. Validates serials, IPv4 addresses, and display parameters, spawns `adb.exe` / `scrcpy.exe` with `CREATE_NO_WINDOW` and argument arrays (never shell strings), streams FPS telemetry, manages the system tray (`TrayIconBuilder`), and keeps rotating logs (`5 x 1 MB` in `%LOCALAPPDATA%\Edakes\logs`).
- **Command-line scripts (`src-tauri/scripts/`):** Bundles the unmodified `1-Wireless-Setup-Once.bat`, `2-Start-Wired.bat`, `3-Start-Wireless.bat`, and `README.txt` for users who prefer batch scripts or portable extraction.

## Privacy, Security & WebView2 Note
- Strict local-only Content Security Policy (`default-src 'self'; connect-src ipc: http://ipc.localhost`).
- Edakes itself makes **zero** network requests and links no HTTP client or updater crate.
- **System WebView2 note:** Edakes uses Microsoft Edge WebView2 (provided by Windows) for rendering the UI. Microsoft's Windows WebView2 Runtime manages its own OS-level updates independently of Edakes.

## Building in GitHub Actions
1. Confirm `ENGINE_URL` and `ENGINE_SHA256` in `.github/workflows/build-edakes.yml` match your public scrcpy-based engine zip release.
2. Push to the private repository.
3. Open **GitHub → Actions → Build Edakes (Windows installer) → Run workflow**.
4. Download `Edakes-Setup-<version>.exe` and `Edakes-Portable-<version>-win-x64.zip` from workflow **Artifacts** or the draft **GitHub Release**.

## Local Development (AI Studio / Browser Preview)
```bash
npm install
npm run dev
```

## Local Windows Desktop Build
Requires Windows 11, Rust (`stable-x86_64-pc-windows-msvc`), and the bundled engine binaries placed under `src-tauri/engine/`.
```bash
npm run icons
npx tauri build
```
