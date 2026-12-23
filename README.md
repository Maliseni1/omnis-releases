<div align="center">
  <img src="./docs/logo.png" alt="Omnis logo" width="112" />
  <h1>Omnis</h1>
  <p><em>An AI-native desktop office suite for Documents, Presentations, Omnis Arithmos Spreadsheets, and PDFs.</em></p>

  <p>
    <img alt="Electron 39" src="https://img.shields.io/badge/Electron-39-47848F?style=flat-square&amp;logo=electron&amp;logoColor=white" />
    <img alt="React 19" src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&amp;logo=react&amp;logoColor=0B1220" />
    <img alt="TypeScript 5.9" src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" />
    <img alt="Linux and Windows" src="https://img.shields.io/badge/Platform-Linux%20%7C%20Windows-4B5563?style=flat-square" />
    <img alt="Proprietary license" src="https://img.shields.io/badge/License-Proprietary-6B7280?style=flat-square" />
  </p>

  <p>
    <a href="#features">Features</a> ·
    <a href="#architecture">Architecture</a> ·
    <a href="#getting-started">Getting Started</a> ·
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

## Architecture

Omnis is a pnpm + Turborepo monorepo. The desktop application lives in `apps/desktop/`; shared workspace packages live under `packages/`. There is no root-level `electron/` or `src/` directory.

```text
omnis/
├── apps/
│   └── desktop/
│       ├── electron/              # Main process, preload bridge, AI, dictation, PDF export
│       ├── src/                   # React renderer: App, viewers, ribbons, hooks, utils
│       ├── public/                # Logo and static assets
│       ├── build/                 # App icons used by electron-builder
│       ├── dist/                  # Generated renderer build
│       ├── dist-electron/         # Generated main/preload build
│       ├── package.json           # Desktop scripts and dependencies
│       ├── README.md              # Desktop guide
│       └── BUILD_INSTRUCTIONS.md  # Release packaging and troubleshooting
├── packages/
│   ├── core/                      # Shared core package
│   ├── ui/                        # Shared React UI package
│   ├── eslint-config/             # Shared ESLint configuration
│   └── typescript-config/         # Shared TypeScript configuration
├── docs/
│   ├── README.md                  # Documentation index
│   ├── ARCHITECTURE.md            # Process model, IPC, AI vault, state, zoom
│   ├── USER_GUIDE.md              # Task-oriented guide
│   ├── KEYBOARD_SHORTCUTS.md      # Shortcut reference by workspace
│   └── screenshots/               # Drop-in product screenshots
├── CHANGELOG.md                   # Release highlights
├── CONTRIBUTING.md                # Setup, conventions, PR guidelines
├── .github/workflows/             # CI and tagged Linux releases
├── package.json                   # Workspace scripts
├── pnpm-workspace.yaml
└── turbo.json
```

| Layer | Technology |
| :--- | :--- |
| Desktop shell | Electron 39 |
| UI | React 19 + TypeScript 5.9 |
| Build | Vite 7 + Turborepo 2.6 |
| Styling | Tailwind CSS 4 + OverlayScrollbars |
| Documents | Mammoth, html-to-docx, PptxGenJS, SheetJS, pdf-lib, pdf.js |
| AI and dictation | `@xenova/transformers`, ONNX Runtime, Whisper |
| Packaging & updates | electron-builder 24 (Linux AppImage/`.deb`, Windows NSIS) + electron-updater |
| Workspace | pnpm 9 |

- `electron/main.ts` owns window lifecycle, file dialogs and I/O, export, and AI/transcription IPC; `electron/updaterService.ts` owns electron-updater background/manual update checks.
- `electron/preload.ts` exposes narrow `window.ipcRenderer`, `window.omnisAi`, `window.omnisApp`, and `window.omnisTelemetry` bridges with `contextIsolation` enabled and `nodeIntegration` disabled.
- `src/App.tsx` orchestrates tabs, ribbons, workspace state, AI calls, dictation insertion, save, and export flows.
- Viewers in `src/components/` render documents, presentations, spreadsheets, text, Markdown, and PDFs; `src/utils/` holds parsers, AI helpers, zoom, defaults, and session recovery.

## Getting Started

### Prerequisites

- Node.js 20.19+ or 22.12+ (Vite 7 requirement; CI uses Node 20)
- pnpm 9 (`packageManager` is `pnpm@9.0.0`)
- Linux build dependencies if you plan to create AppImage or `.deb` packages

Install pnpm if needed:

```bash
npm install --global pnpm@9.0.0
```

### Install

```bash
git clone https://github.com/maliseni1/omnis.git
cd omnis
pnpm install
```

> [!IMPORTANT]
> Omnis is a pnpm workspace. `npm install` at the repository root does not install the `apps/*` or `packages/*` workspaces. Use the pnpm commands below; the installer scripts (`dist:linux` and `dist:win`) live in `apps/desktop/package.json` and are run with `pnpm --filter omnis-desktop`.

### Run in development

```bash
pnpm --filter omnis-desktop dev
```

Vite serves the renderer at `http://localhost:5173/` by default, and Electron loads it automatically. `pnpm dev` from the root runs the same task through Turborepo.

### Build and verify

```bash
pnpm --filter omnis-desktop lint
pnpm --filter omnis-desktop test
pnpm --filter omnis-desktop build
```

Workspace-wide checks are also available:

```bash
pnpm lint
pnpm check-types
pnpm build
```

### Package installers

```bash
pnpm --filter omnis-desktop dist:linux
pnpm --filter omnis-desktop dist:win
```

`pnpm --filter omnis-desktop dist` remains an alias for the Linux build. Artifacts are written to `apps/desktop/release/`:

- `Omnis-<version>.AppImage` — portable Linux executable
- `omnis-desktop_<version>_amd64.deb` — Debian/Ubuntu package
- `Omnis Setup <version>.exe` — Windows NSIS installer (assisted, install directory selectable)
- `linux-unpacked/` and `win-unpacked/` — unpacked application directories

Packaged builds register `.docx`, `.pptx`, `.xlsx`, `.csv`, and `.pdf` file associations so double-clicking a document launches Omnis and opens it in a new tab. Release metadata targets the public releases repository `https://github.com/Maliseni1/omnis-releases` (`publish` in `apps/desktop/package.json`), not the private source repository; support links also point there, with `OMNIS_SUPPORT_URL` available as an environment override for the public support board URL. `electron-updater` is configured for the same GitHub Releases feed, checks for updates in the background 5 seconds after startup in packaged builds, auto-downloads them, and exposes manual **Check for Updates** / **Restart & Install** controls in Settings → Workspace and Help & Support. Unpackaged dev runs report `Development mode — updates disabled` instead of checking.

<details>
<summary>Linux packaging dependencies</summary>

```bash
sudo apt-get install -y libgtk-3-0 libnotify4 libnss3 libxss1 libxtst6 libatspi2.0-0 libuuid1 libappindicator3-1 libsecret-1-0
```

</details>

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

## Contributing

1. Branch from `main`: `git switch -c feature/my-change`.
2. Keep changes focused and run the desktop checks.
3. Open a pull request with testing notes and screenshots when the UI changes.

See CONTRIBUTING.md for setup, conventions, and the full pre-PR checklist.

CI runs lint and build on pushes to `main`, `feature/**`, and pull requests. Tagged releases (`v*`) build and publish Linux packages.

## License

Omnis is proprietary software maintained by **Chiza Labs**. No open-source license is granted.

<div align="center">
  <sub>Built with Electron, React, and TypeScript by Chiza Labs.</sub>
</div>
