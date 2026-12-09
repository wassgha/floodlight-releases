# floodlight.
[![Join the Discord](https://img.shields.io/badge/Discord-Join%20the%20server-5865F2?logo=discord&logoColor=white)](https://discord.gg/qJAhYFydat)
[![Follow @wassgha on X](https://img.shields.io/badge/Follow%20@wassgha-000000?logo=x&logoColor=white)](https://x.com/wassgha)

<p align="center">
  <a href="https://floodlight.pro/"><img width="80" height="80" alt="Floodlight logo" style="border-radius: 8px;" src="assets/logo.png" /></a><br/>
  Search through folders visually. Fully offline, on your device.<br/><br/>
  <b>✨ Try it in the browser <a href="https://app.floodlight.pro/">app.floodlight.pro</a></b> or download the <a href="#download">Desktop App</a>
</p>

<p align="center">
<a href="https://floodlight.pro/"><img width="600" height="400" alt="demo" style="border-radius: 8px;" src="assets/demo.gif" /></a>
</p>


**Local-first file search and organization.** Search using visual context, not just filenames. Desktop (macOS, Windows, Linux) plus web.

Floodlight is a **system-wide visual search engine**. It takes the same keyboard-first appoach as Spotlight, just smarter. Floodlight searches through meaning instead of metadata.

## Download

See [floodlight.pro](https://floodlight.pro) or the [Releases](https://github.com/wassgha/floodlight-releases/releases) page.

Desktop builds auto-update from GitHub Releases.

- 🔒 **Private by design** — no auth, no uploads; indexing and search stay on-device
- 🔎 **Floating search** — `⌘⇧Space` / `Ctrl+Shift+Space` by default; configurable in Settings → Keyboard
- 📁 **File browser** — locations, recents, list/grid, open and reveal in the OS
- 🧠 **Visual index** — EmbeddingGemma 2 on-device for photos, PDFs, documents, audio, and video
- 🖥️ **Desktop + web** — Electron shell with a Next.js renderer; same UI in the browser
- ⌨️ **CLI + MCP** — `floodlight search`, `drive`, `index`, and a stdio MCP server share the desktop index

Prefer the browser? Open the [web app](https://floodlight.pro). Pick a folder, browse, and search.

## Stack

| Piece | Tech |
| --- | --- |
| App | [Next.js](https://nextjs.org) + React + TypeScript + Tailwind |
| Desktop | [Electron](https://www.electronjs.org/) + [electron-builder](https://www.electron.build/) (auto-update from GitHub Releases) |
| Search | Hybrid rank (pgvector cosine + keywords) with EmbeddingGemma 2 ONNX |
| Index | PGlite + pgvector + ltree, on-device |
| State | zustand |

## How it works

1. **Browse** — the desktop app lists folders on disk. The web app uses the browser’s folder picker.
2. **Search** — type a query. Floodlight ranks photos, pages, audio windows, and video clips by meaning, with name matching while the model downloads.
3. **Open** — results open in the OS, including “open at time” for audio and video. The overlay hides; the file manager can reveal the folder.

Nothing about your files is uploaded. Crash reports and anonymous usage stats are opt-out in Settings.

## Browser support

A Chromium-based browser is recommended for the web app (folder access via the File System Access API). The desktop app bundles Chromium via Electron. Web video indexing works for
files the browser can play, with indexing and frame extraction staying on-device.
Pick the folder again after a reload to give the browser access to the files.

## Telemetry

By default, Floodlight reports anonymous usage stats and crash reports so we can
tell how many people actually use it and what's breaking. You can turn both off in
**Settings → Privacy → Help improve the app**. Crash reports go to Sentry and carry
a stack trace, the app version, and the platform — never file paths or contents.

## License

Copyright (c) 2026 Wassim Gharbi and Floodlight contributors.

Licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE).
You may use, modify, and share Floodlight for noncommercial purposes only, and
you must retain the required copyright notice. Commercial use (including
reselling or redistributing the software for a fee) is not permitted under
this license. Contact the author for commercial licensing.

---

[![License: PolyForm Noncommercial](https://img.shields.io/badge/license-PolyForm%20Noncommercial-111?style=flat-square)](LICENSE)
[![Platforms](https://img.shields.io/badge/platforms-Web%20·%20macOS%20·%20Windows%20·%20Linux-111?style=flat-square)](#download)
[![Electron](https://img.shields.io/badge/Electron-42-111?style=flat-square&logo=electron&logoColor=9FEAF9)](https://www.electronjs.org/)

Built by [@wassgha](https://x.com/wassgha) — follow along on X for updates, or
come say hi in the [Discord](https://discord.com/invite/qJAhYFydat).
