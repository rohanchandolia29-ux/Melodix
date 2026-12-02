# Velvet The Lightning app

**developed by Rohan**

Velvet The Lightning app is a Windows 10 & Windows 11 music companion combining real-time music detection, word-by-word 3D lyrics, a floating Dynamic Island, immersive fullscreen experiences, desktop music widgets, continuous 4-edge Beat Glow lighting, audio-reactive live wallpapers, and a local typing cadence keycap.

## Architecture Overview

- **Frontend (`src/`)**: React 19 + TypeScript + Tailwind CSS v4 + Zustand + Three.js + Web Audio API.
- **Desktop Shell (`desktop/`)**: Electron with `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, strict CSP headers, and a minimal `contextBridge` preload API.
- **Windows Native Integration (`native/windows/`)**: .NET 8 WinRT helper (`VelvetNativeHelper.csproj`) for Global System Media Transport Controls (SMTC) sessions and playback commands.

## Browser Preview vs. Windows Native Capabilities

| Capability | Browser Preview (`npm run dev`) | Windows Desktop Build |
| :--- | :--- | :--- |
| Demonstration Mode & Local Audio Files (`MP3/WAV/FLAC`) | Supported (Web Audio `AnalyserNode`) | Supported |
| 5 Animated Lyrics Styles + `.LRC` / `.ELRC` Import | Supported | Supported |
| 3 Desktop Styles (Vinyl Studio, Record Sleeve, Ambient Album) | Supported | Supported |
| Fullscreen Mode (7 Layouts + 7 Clock Styles + 3-Stage Ambient Display) | Supported (Wake Lock API) | Supported (`powerSaveBlocker`) |
| Continuous 4-Edge Beat Glow & 12 Live Wallpapers | Supported | Supported |
| Dynamic Island + Listening Timer + Open-Meteo Weather | Supported | Supported |
| Global Spotify / Apple Music SMTC Session Capture | Not available in browser sandbox | Supported via `VelvetNativeHelper` |
| WASAPI Loopback, Per-App Audio Mixer, DDC Brightness, Bluetooth Battery | Clearly marked unavailable | Supported via Windows native APIs |

## Local Development & Verification

```bash
npm install
npm run check
npm test
npm run build
```

## Windows Desktop Build (Local Windows Machine)

1. Publish the native Windows SMTC helper:
   ```powershell
   dotnet publish native/windows/VelvetNativeHelper.csproj -c Release -r win-x64 --self-contained true
   ```
2. Install Electron & `electron-builder` as devDependencies on your Windows workstation and build the installer:
   ```bash
   npm run desktop:build
   ```
3. Note: Installer outputs (`NSIS` and `Portable EXE`) generated without a code-signing certificate are **unsigned** builds.
