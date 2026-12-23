<div align="center">
  <img src="./docs/logo.png" alt="Omnis logo" width="112" />
  <h1>Omnis</h1>
  <p><em>An AI-native desktop office suite for Documents, Presentations, Omnis Arithmos Spreadsheets, and PDFs.</em></p>

  <p>
    <img alt="Electron 39" src="https://img.shields.io/badge/Electron-39-47848F?style=flat-square&amp;logo=electron&amp;logoColor=white" />
    <img alt="React 19" src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&amp;logo=react&amp;logoColor=0B1220" />
    <img alt="TypeScript 5.9" src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" />
    <img alt="Linux and Windows" src="https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-4B5563?style=flat-square" />
    <a href="https://github.com/Maliseni1/omnis-releases/releases"><img alt="Total downloads" src="https://img.shields.io/github/downloads/Maliseni1/omnis-releases/total?style=flat-square" /></a>
    <img alt="Proprietary license" src="https://img.shields.io/badge/License-Proprietary-6B7280?style=flat-square" />
  </p>

  <p>
    <a href="#features">Features</a> ·
    <a href="#privacy--security-architecture">Privacy &amp; Security</a> ·
    <a href="#download--install">Download &amp; Install</a> ·
    <a href="#user-guide">User Guide</a> ·
    <a href="#shortcuts">Shortcuts</a>
  </p>
</div>

---

Omnis is a cross-platform Electron desktop workspace for opening, editing, and exporting everyday office files. It pairs a tabbed canvas with format-specific ribbons, a local/cloud AI assistant, and offline dictation. No sign-in is required, and files stay on your device unless you choose a cloud provider.

## Features

### Four unified workspaces

| Workspace | Formats | Highlights |
| :--- | :--- | :--- |
| **Omnis Docs** | `.docx` · `.rtf` · `.txt` · `.md` | Rich-text editing with Insert, Design, Layout, References, Review (track changes), Draw (ink), and View ribbons: named styles, themes, tables, citations and table of contents, margin comments, page borders, Immersive Reader, and Document Info. |
| **Omnis Slides** | `.pptx` | 16:9 and 4:3 stages, magnetic snap guides, 8-handle bounding boxes, shapes, tables, charts, transitions and animations, layouts and themes, Slide Master, slide sorter with sections, and a slideshow with presenter view, laser pointer, and ink. |
| **Omnis Arithmos** | `.xlsx` · `.xls` · `.csv` | About 135 formula functions with cross-sheet references and defined names that update automatically on insert, delete, and sheet rename; PivotTables, sparklines, slicers, 13 chart types, Get & Transform data, Goal Seek and forecasting, spelling and accessibility checks, page layout views, split panes, and macros. |
| **PDF Studio** | `.pdf` | Lazy page rendering, an auto-hiding reading bar with page jumps, zoom presets, outline navigation, search, rotation, print, and clean PDF export. |

- **Ribbons that follow the file.** Document, presentation, spreadsheet, PDF, text, and Markdown workspaces each expose only the tools that make sense.
- **Per-tab workspace state.** Undo/redo history, cursor, zoom, scroll position, and the last ribbon tab travel with each tab.
- **Fast file flow.** Drag and drop, native dialogs, recent files, sortable tabs, duplicate/close-other actions, and 15-second session recovery for dirty tabs.
- **One export surface.** PDF, DOCX, PPTX, XLSX, CSV, Markdown, and TXT exports, plus merging open text documents into a single file.

### Omnis AI and the Multi-Key Vault

| Capability | Details |
| :--- | :--- |
| **Live AI edits** | Watch Omnis rewrite documents top-to-bottom, reveal slides in sequence, and fill spreadsheet rows cell-by-cell. Press `Esc` to cancel an in-flight animation. |
| **Cross-format conversion** | Turn an open document into a slide deck (`.pptx`) or an Arithmos sheet (`.xlsx`), or generate a new document, deck, or sheet from a prompt. |
| **Multi-Key Vault** | Store multiple keys per provider with labels, priorities, and active/standby/cooldown/invalid states. Keys are encrypted with Electron `safeStorage`; the renderer only sees masked previews. |
| **Automatic failover** | Rotate through saved keys across **Google Gemini**, **Anthropic Claude**, **OpenRouter**, **OpenAI**, and **OpenCode Zen**; switch to **Offline AI** through an Ollama-compatible local endpoint for private inference. Invalid keys are marked, and rate-limited keys cool down for 15 minutes. |
| **Large-file safeguards** | Context is capped at 25k characters in Local mode and 80k in Cloud mode. For larger files, choose the current page/slide/range, the first section, or the full file. |

Keys are managed in **Settings → Intelligence**. The main process persists them in `userData/ai-config.json` using `safeStorage`, with a `0600` file fallback when a Linux keyring is unavailable; raw keys are never written to renderer `localStorage`.

### Speech-to-text dictation

- **Offline Whisper** runs in the Electron main process through `@xenova/transformers`. Model weights download on first use and are cached under `userData/models/` for later offline dictation.
- **Cloud dictation** supports OpenAI Whisper, OpenRouter, and Gemini.
- Dictate directly into documents, plain text, Markdown, and the Omnis AI prompt. Text lands at the active caret, and spoken punctuation commands become punctuation and line breaks.
- A floating Dictation Pill shows the waveform, elapsed timer, pause/resume, and stop controls, with clear permission, device, and transcription errors.

### Studio templates and customization

- **Template Gallery** with live previews across Documents, Presentations, Omnis Arithmos, Business, Academic, and Personal.
- **AI custom templates** generate editable native documents, decks, and sheets from a prompt, with a local fallback when the provider is unavailable.
- **Eight non-neon studio themes:** `Omnis Midnight`, `Obsidian`, `Nordic Slate`, `Graphite`, `Deep Pine`, `Warm Umber`, `Daylight Studio`, and `Warm Parchment`.
- **Unified canvas-only zoom:** `Ctrl/Cmd + =`, `Ctrl/Cmd + -`, and `Ctrl/Cmd + 0` scale only the document page, slide stage, grid, or text canvas from 50% to 200%; `Ctrl/Cmd + wheel` does the same.
- **Your Display Name:** set it in **Settings → Workspace** to sign new comments and fill the Document Info author; comments are signed “You” while it is blank.
- **Personal defaults:** document font, size, line spacing, page size/margins, spreadsheet gridlines and recalculation, slide aspect ratio and theme, launch behavior, default view/zoom, snapshot interval, and unsaved-close confirmation.
- **Help & Support:** the `?` sidebar button and **File → Help & Support** open Quick Start and Keyboard Shortcuts tabs, plus a Feedback & Bug Report composer with email, public support board, and copy-report actions backed by app/OS/theme/AI-mode diagnostics.
- **Privacy-first telemetry:** optional anonymous usage events through the official `@aptabase/electron` SDK (`app_started` plus allowlisted `workspace_opened`, `template_used`, and `ai_action_run` milestones), enabled by default and fully toggleable in **Settings → Workspace**. Configure or override the SDK app key with `APTABASE_APP_KEY` (or `OMNIS_APTABASE_APP_KEY`); the Omnis Aptabase project key is built in. Custom REST endpoints still work with `OMNIS_ANALYTICS_URL`. No file names, paths, contents, prompts, keys, or personal data are included.

### Gallery

Screenshots live in [`docs/screenshots/`](docs/screenshots/). Drop in the four captures below; the table is the placeholder until the final images land.

| Workspace | Drop-in file | Suggested alt text |
| :--- | :--- | :--- |
| Omnis Docs | `docs/screenshots/omnis-docs.png` | Omnis Docs editing a DOCX with the ribbon, page canvas, and document outline visible |
| Omnis Slides | `docs/screenshots/omnis-slides.png` | Omnis Slides showing a 16:9 deck with snap guides and a selected object's eight resize handles |
| Omnis Arithmos | `docs/screenshots/omnis-arithmos.png` | Omnis Arithmos showing live formulas, conditional formatting, and an interactive chart |
| Omnis AI | `docs/screenshots/omnis-ai.png` | Omnis AI editing a document with the Multi-Key Vault and failover status visible |

See [`docs/screenshots/README.md`](docs/screenshots/README.md) for capture guidance and a ready-to-use image grid.

## Privacy & Security Architecture

Omnis is built local-first: it works without an account, and nothing leaves your computer unless you turn on a feature that needs the internet.

### Your files stay on your device

- Files open from and save to the folders you choose. There is no Omnis cloud, sync service, or sign-in.
- Saves are atomic: Omnis writes a complete copy first and then swaps it in, so a crash or power cut mid-save can't leave a half-written file.
- Unsaved-work recovery snapshots are kept locally on your computer.
- File content goes to an AI provider only when you run an AI action in **Cloud** mode, and only to the provider you picked. Large files are trimmed to a capped excerpt first. In **Offline** mode, AI runs through a local Ollama server on your own machine.

### API keys are encrypted by your operating system

- Keys in the Multi-Key AI Vault are encrypted with Electron `safeStorage`. That uses your operating system's keychain: Windows DPAPI on Windows, and the Secret Service keyring (such as GNOME Keyring or KWallet) on Linux.
- Keys are stored and used only by Omnis's background process. The editing window only ever sees masked previews such as `sk-…1234`.
- If your Linux desktop has no keyring available, keys are kept in a private settings file that only your user account can read. They aren't encrypted in that case, so installing a keyring is recommended.

### Dictation can run fully offline

- **Offline** dictation transcribes your voice with a Whisper speech model on your own computer. The model downloads once on first use and is then cached locally, so later dictation works with no internet connection and your audio never leaves your machine.
- **Cloud** dictation is optional. It sends the recorded audio to the transcription provider you chose (OpenAI, OpenRouter, or Gemini).

### Anonymous usage statistics (optional)

- Omnis sends a few anonymous usage events through [Aptabase](https://aptabase.com), a privacy-focused analytics service. The events record when the app starts (with app version, OS, and processor type), which kind of workspace was opened, that a template was used, and whether an AI action ran in Cloud or Offline mode.
- The events never include file names, paths, contents, AI prompts, API keys, or personal information.
- Statistics are on by default. Turn them off anytime under **Settings → Workspace → Privacy & Diagnostics**.

### Hardened by design

- The editing window runs in Chromium's sandbox with a strict Content-Security-Policy and no direct access to your system.
- It can talk to the rest of the app only through a short, fixed list of allowed actions. The background process approves every file it reads or writes.
- Documents and imported web content are cleaned before display, so embedded scripts can't run.
- Network use is limited to features you use: cloud AI or dictation, **Data → From Web** imports, update checks against this repository's releases, and the optional statistics.

### Built with

| Layer | Technology |
| :--- | :--- |
| Desktop shell | Electron 39 |
| UI | React 19 + TypeScript 5.9 |
| Styling | Tailwind CSS 4 + OverlayScrollbars |
| Documents | Mammoth, html-to-docx, PptxGenJS, SheetJS, pdf-lib, pdf.js |
| AI and dictation | `@xenova/transformers`, ONNX Runtime, Whisper |
| Packaging & updates | electron-builder 24 (Linux AppImage/`.deb`, Windows NSIS) + electron-updater |

## Download & Install

### One-command install

**Linux** (any distribution, x86_64):

```bash
curl -fsSL https://chizalabs.com/install.sh | sh
```

This installs the latest AppImage to `~/.local/bin/omnis`, adds Omnis to your app menu as the handler for `.docx`, `.pptx`, `.xlsx`, `.csv` and `.pdf` files, and puts `~/.local/bin` on your `PATH`. It needs no `sudo`. Run it again to update, or add `-s -- --uninstall` after `sh` to remove Omnis.

**Windows** (PowerShell):

```powershell
irm https://chizalabs.com/install.ps1 | iex
```

This downloads the latest installer, checks its checksum and starts it.

### Arch Linux & Omarchy

```bash
curl -fsSL https://chizalabs.com/arch.sh | sh
```

This adds the `[chizalabs]` pacman repository to `/etc/pacman.conf` (only if it isn't there yet, with a backup) and installs `omnis-bin`. From then on, `sudo pacman -Syu` keeps Omnis updated with the rest of your system.

**To set up the repository by hand**, add this to the end of `/etc/pacman.conf`:

```ini
[chizalabs]
SigLevel = Optional TrustAll
Server = https://github.com/Maliseni1/arch-repo/releases/download/$arch
```

Then install:

```bash
sudo pacman -Sy omnis-bin
```

**Or build the package yourself** from the PKGBUILD in this repository:

```bash
git clone https://github.com/Maliseni1/omnis-releases.git
cd omnis-releases/aur
makepkg -si
```

Arch packages install Omnis to `/opt/omnis` and don't need FUSE. They're updated through pacman, not by the in-app updater.

### Manual download

**[Download the latest Omnis release →](https://github.com/Maliseni1/omnis-releases/releases/latest)**

Pick the file for your system from the **Assets** list on the release page:

| System | File | Best for |
| :--- | :--- | :--- |
| Linux (any distribution) | `Omnis-<version>.AppImage` | A portable app with no installation |
| Debian / Ubuntu | `omnis-desktop_<version>_amd64.deb` | A system install with an app-menu entry |
| Windows 10 / 11 | `Omnis-Setup-<version>.exe` | The standard Windows installer |

All downloads are for 64-bit (x64) computers.

#### Linux: AppImage

```bash
chmod +x Omnis-*.AppImage
./Omnis-*.AppImage
```

If the AppImage won't start, your system may need FUSE 2: install `libfuse2` on Debian/Ubuntu, or `fuse2` on Arch.

#### Linux: Debian / Ubuntu

```bash
sudo apt install ./omnis-desktop_*_amd64.deb
```

Then open **Omnis** from your app menu, or run `omnis` in a terminal.

#### Windows

1. Download `Omnis-Setup-<version>.exe` and double-click it.
2. Follow the installer. You can choose the install folder, and it adds Desktop and Start Menu shortcuts.
3. The installer isn't code-signed yet, so Windows SmartScreen may warn you. Click **More info → Run anyway**.

### After installing

- Omnis opens `.docx`, `.pptx`, `.xlsx`, `.csv`, and `.pdf` files: double-click one to open it in a new tab.
- **Updates are automatic** (except for Arch packages, which pacman updates). Omnis checks for new versions in the background and offers **Restart & Update Now** when one is ready. You can also check from **Settings → Workspace → Updates & Version**.
- No account is needed. Your files stay on your device unless you choose a cloud AI provider.

## User Guide

Detailed documentation:

| Guide | What it covers |
| :--- | :--- |
| [Documentation index](docs/README.md) | Entry point for all Omnis docs |
| [User Guide](docs/USER_GUIDE.md) | Templates, AI setup, dictation, spreadsheets, export, and customization |
| [Architecture](docs/ARCHITECTURE.md) | Process model, IPC bridge, Multi-Key Vault, Support modal, optional telemetry, state isolation, and zoom pipeline |
| [Keyboard Shortcuts](docs/KEYBOARD_SHORTCUTS.md) | Working shortcuts by workspace |
| [Changelog](CHANGELOG.md) | Release highlights for 1.0.0 |
| [Screenshot guide](docs/screenshots/README.md) | Capture slots, filenames, and alt text |

### Supported formats

| Format | Open | Edit | Export |
| :--- | :---: | :--- | :--- |
| PDF | Yes | View | PDF |
| DOCX / Word | Yes | Yes | PDF, DOCX, MD, TXT |
| PPTX / PowerPoint | Yes | Yes | PDF, PPTX |
| XLSX / XLS / CSV | Yes | Yes | XLSX, CSV, PDF |
| Markdown (`.md`) | Yes | Yes | PDF, DOCX, MD, TXT |
| TXT | Yes | Yes | PDF, DOCX, MD, TXT |
| HTML | Yes | Yes | PDF, DOCX, MD, TXT |
| Images (PNG, JPG, WebP, SVG) | Yes | View | — |

RTF and ODT files open through the document workspace.

### AI and dictation setup

- Open **Settings → Intelligence** to choose Local or Cloud mode and manage the Multi-Key Vault.
- Cloud keys can also be supplied through `OMNIS_AI_API_KEY` or `OMNIS_GEMINI_API_KEY`; local Ollama can be pointed at `OMNIS_LOCAL_AI_URL` and `OMNIS_LOCAL_AI_MODEL`.
- Cloud provider defaults: Gemini `gemini-2.5-flash`, Claude `claude-sonnet-4-5`, OpenRouter `openrouter/free`, OpenAI `gpt-4o-mini`, and OpenCode Zen `deepseek-v4.1-flash-free`.
- The local Ollama default is `http://localhost:11434` with `qwen2.5:3b`.
- See the desktop guide for the full environment variable and dictation reference.

## Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl/Cmd + N` | New document |
| `Ctrl/Cmd + O` | Open a file |
| `Ctrl/Cmd + S` | Save the active file |
| `Ctrl/Cmd + P` | Print |
| `Ctrl/Cmd + W` | Close the active tab |
| `Ctrl/Cmd + Tab` / `Ctrl/Cmd + Shift + Tab` | Next / previous tab |
| `Ctrl/Cmd + Z` / `Ctrl/Cmd + Y` | Undo / redo |
| `Ctrl/Cmd + F` | Find in the active workspace |
| `Ctrl/Cmd + H` | Replace |
| `Ctrl/Cmd + A` | Select all in rich-text editors |
| `Ctrl/Cmd + K` | Insert a hyperlink |
| `Ctrl/Cmd + Enter` | Insert a manual page break |
| `Ctrl/Cmd + =` / `Ctrl/Cmd + -` / `Ctrl/Cmd + 0` | Zoom in / out / reset the active canvas |
| `Ctrl/Cmd + wheel` | Zoom the active canvas |
| `F5` | Start the slide show |
| `Esc` | Exit the slide show or cancel an AI edit animation |
| `Arrows`, `Space`, `Page Up/Down` | Navigate slides in presentation mode |

## Feedback & Support

- **In the app:** open **Help & Support** (the `?` button in the sidebar) and use **Feedback & Bug Report** to email the team or copy a report with system details.
- **On GitHub:** [open an issue](https://github.com/Maliseni1/omnis-releases/issues) to report a bug or suggest a feature.
- **Release history:** see the [Changelog](CHANGELOG.md) and the [Releases page](https://github.com/Maliseni1/omnis-releases/releases).

## License

Omnis is proprietary software maintained by **Chiza Labs**. No open-source license is granted.

<div align="center">
  <sub>Built with Electron, React, and TypeScript by Chiza Labs.</sub>
</div>
