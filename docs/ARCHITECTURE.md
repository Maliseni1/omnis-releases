# Omnis Architecture

Omnis Desktop is a single-window Electron application built with React 19, TypeScript, and Vite. The renderer owns the workspace UI, editors, and per-tab state; the Electron main process owns file I/O, native dialogs, exports, printing, AI provider calls, key encryption, and local speech-to-text.

This document describes the implementation as it exists in `apps/desktop/`.

## System overview

```mermaid
flowchart LR
  subgraph Renderer["Renderer process — React 19 + Vite"]
    Shell["Workspace shell<br/>title bar · ribbon · sidebar · start screen"]
    Viewers["Workspace viewers<br/>Document · Slides · Arithmos · PDF · Text/Markdown · Image"]
    TabState["Per-tab state<br/>zoom · scroll · cursor · undo/redo · dirty flag · recovery"]
    Bridge["Preload bridge<br/>window.ipcRenderer + window.omnisAi"]
    Shell --> Viewers --> TabState --> Bridge
  end

  subgraph Main["Electron main process — Node"]
    IPC["IPC handlers<br/>files · dialogs · export/print · updates"]
    AI["Omnis AI service<br/>routing · validation · failover"]
    Vault["Multi-Key Vault<br/>safeStorage → userData/ai-config.json"]
    Formats["Local parsers & exporters<br/>Mammoth · JSZip · pdf-lib · pptxgenjs · xlsx"]
    Dictation["Dictation pipeline<br/>local Whisper + cloud transcription"]
    Telemetry["Optional telemetry<br/>userData/telemetry.json · startup ping"]
    IPC --> AI
    AI <--> Vault
    IPC --> Formats
    IPC --> Dictation
    IPC --> Telemetry
  end

  Bridge <-->|"ipcRenderer.invoke / send / on"| IPC
  AI -->|"HTTPS"| Cloud["Cloud AI providers<br/>Gemini · Claude · OpenRouter · OpenAI · OpenCode Zen"]
  AI -->|"HTTP localhost:11434"| Ollama["Ollama-compatible local AI"]
  Dictation -->|"local @xenova/transformers"| Whisper["Cached Whisper model"]
  Dictation -->|"HTTPS"| CloudSpeech["Cloud transcription<br/>OpenAI · OpenRouter · Gemini"]
  Formats -->|"save dialogs and buffers"| Disk["Local filesystem"]
  IPC -->|"read / write"| Disk
  Telemetry -->|"only when enabled"| Analytics["Configured analytics endpoint<br/>custom REST or Aptabase"]
```

## Process boundaries and window setup

- **Renderer (`src/`)**: React UI and workspace viewers. It has no Node.js access (`nodeIntegration: false`) and runs with `contextIsolation: true`.
- **Preload (`electron/preload.ts`)**: exposes narrow `window.ipcRenderer`, `window.omnisAi`, `window.omnisApp`, and `window.omnisTelemetry` bridges through `contextBridge`.
- **Main (`electron/main.ts`)**: creates the `BrowserWindow`, registers IPC handlers, calls the AI service, reads and writes files, runs exports, and hosts local Whisper transcription.
- **AI service (`electron/aiService.ts`)**: provider resolution, key encryption, key validation, failover, chat/stream requests, local Ollama checks, model downloads, and cloud transcription.
- **Telemetry service (`electron/telemetryService.ts`)**: anonymous install ID and opt-out preference in `userData/telemetry.json`, plus the fire-and-forget `app_launched` startup ping when configured.
- **Format helpers (`electron/documentFormats.ts`, `electron/pdfExport.ts`)**: DOCX/PPTX/XLSX/CSV parsing and buffer generation, plus PDF generation/print helpers.

The window hides the native menu bar, blocks navigation to external URLs (opening `http:`, `https:`, and `mailto:` links in the system browser instead), and denies new-window requests for external URLs. It disables hardware acceleration and applies Linux GPU/sandbox command-line switches for stability. The preload currently runs with `sandbox: false` and the window uses `webSecurity: false` to support local resources; revisit these flags before exposing Omnis to untrusted content.

Chromium’s built-in page zoom is locked (`setVisualZoomLevelLimits(1, 1)`, `setZoomFactor(1)`, and a `zoom-changed` reset) so that zoom applies only to the active workspace canvas. See [Unified canvas zoom](#unified-canvas-zoom).

On launch, `electron/launchFiles.ts` extracts supported document paths from `process.argv`; the main process also listens for macOS `open-file` events and `second-instance` command lines (guarded by `app.requestSingleInstanceLock()`). Paths are queued until the renderer calls `omnisApp.notifyReadyForOpenFiles()`, then sent over the `app:open-file` main-to-renderer event and opened as new tabs through `App.tsx`’s `openFileFromPath`.

## Preload bridge and IPC surface

The preload script exposes **`window.ipcRenderer`**, **`window.omnisAi`**, **`window.omnisApp`**, and **`window.omnisTelemetry`**. It does not expose a `window.electronAPI` object. When adding integrations, use the bridge that actually exists in `electron/preload.ts`.

### `window.ipcRenderer`

| Method | Purpose |
| :--- | :--- |
| `invoke(channel, ...args)` | Async request/response for all main-process handlers |
| `send(channel, data)` | Fire-and-forget message to the main process |
| `on(channel, listener)` | Subscribe to main-process events |
| `off(channel, listener)` | Remove a subscription |

The renderer uses `window.ipcRenderer.invoke` for file operations, export, print, app lifecycle, AI calls, and transcription. A few handlers (`ai:generate`, `ai:models:list`, `ai:models:download`, `ai:settings:test`, `ai:transcribeCloud`) are only registered in the AI service and are reachable through this generic bridge.

### `window.omnisAi`

The narrow AI facade wraps the key-sensitive channels:

| Method | IPC channel | Notes |
| :--- | :--- | :--- |
| `getStatus(mode)` | `ai:getStatus` | Returns provider/model availability, never raw keys |
| `saveKey(payload)` | `ai:saveKey` | Validates and stores a key in the vault |
| `testKey(payload)` | `ai:testKey` | Tests a key and updates vault status |
| `chat(payload)` | `ai:chat` | Document-aware chat/edit request |
| `stream(payload)` | `ai:stream` | Streaming variant; chunks arrive on `ai:stream:chunk` |
| `clearKey(payload)` | `ai:clearKey` | Removes a stored key |
| `renameVaultKey`, `deleteVaultKey`, `setPrimaryVaultKey`, `moveVaultKey` | `ai:vault:rename/delete/setPrimary/move` | Vault metadata operations |
| `getSettings`, `updateSettings` | `ai:settings:get`, `ai:settings:save` | Sanitized AI settings |
| `ollamaStatus(payload)` | `ai:ollama:status` | Checks the local Ollama endpoint |
| `downloadModel(payload)` | `ai:ollama:pull` | Pulls the local model; progress arrives on `ai:ollama:pullProgress` |

Provider responses and vault payloads are sanitized before crossing the bridge: the renderer receives masked previews (for example `AIza••••••••9xQ`), labels, and status values only.

### `window.omnisApp` and `window.omnisTelemetry`

The support and privacy bridges keep diagnostics and telemetry state narrow:

| Method | IPC channel | Notes |
| :--- | :--- | :--- |
| `omnisApp.getDiagnostics()` | `app:getDiagnostics` | Returns only `omnisVersion`, `platform`, `arch`, and `electronVersion`; the renderer adds active theme and AI mode |
| `omnisApp.getSupportInfo()` | `app:getSupportInfo` | Returns `{ supportEmail, supportBoardUrl }`; URL resolves from `OMNIS_SUPPORT_URL` or `package.json` `bugs.url` |
| `omnisApp.openExternal(url)` | `app:openExternal` | Validates `http:`, `https:`, or `mailto:` before calling `shell.openExternal` |
| `omnisApp.onOpenFile(callback)` | `app:open-file` (event) | Subscribes to document paths passed by the OS, `second-instance`, or startup `argv` |
| `omnisApp.notifyReadyForOpenFiles()` | `app:rendererReadyForFiles` | Tells the main process to flush queued launch files after the renderer mounts |
| `omnisTelemetry.getState()` | `telemetry:getState` | Returns `{ enabled }` only; the install ID never crosses the bridge |
| `omnisTelemetry.setEnabled(enabled)` | `telemetry:setEnabled` | Persists the opt-out toggle in `userData/telemetry.json` |
| `omnisUpdater.getState()`, `check()`, `download()`, `install()` | `updater:getState`, `updater:check`, `updater:download`, `updater:install` | Returns update status and drives manual check/download/install (`quitAndInstall(false, true)`) |
| `omnisUpdater.onStatus/onUpdateAvailable/onDownloadProgress/onUpdateDownloaded/onError` | `updater:status`, `update-available`, `update-not-available`, `download-progress`, `update-downloaded`, `error` (events) | Subscribes the renderer to the update lifecycle |

### IPC channels by area

| Area | Channels |
| :--- | :--- |
| App lifecycle & system | `app:openExternal`, `app:getDiagnostics`, `app:getSupportInfo`, `app:checkUpdate`, `app:print`, `app:confirmClose`, `app:cancelClose`, `app:rendererReadyForFiles`, `shell:showItemInFolder` |
| Telemetry | `telemetry:getState`, `telemetry:setEnabled`, `telemetry:track` |
| Updates | `updater:getState`, `updater:check`, `updater:download`, `updater:install` |
| Dialogs | `dialog:openFile`, `dialog:saveFile`, `dialog:openDirectory` |
| Files | `file:readFile`, `file:saveFile`, `fs:listDirectory`, `fs:delete`, `fs:rename` |
| Export & print | `export:saveFile`, `export:printToPdf` |
| AI & vault | `ai:getStatus`, `ai:saveKey`, `ai:testKey`, `ai:clearKey`, `ai:chat`, `ai:stream`, `ai:generate`, `ai:settings:get/save/test`, `ai:vault:rename/delete/setPrimary/move`, `ai:ollama:status/pull`, `ai:models:list/download`, `ai:transcribeCloud` |
| Dictation | `ai:transcribeAudio` |
| Main → renderer events | `app:confirm-close`, `app:open-file`, `ai:stream:chunk`, `ai:ollama:pullProgress`, `main-process-message`, `updater:status`, `update-available`, `update-not-available`, `download-progress`, `update-downloaded`, `error` |

## Renderer workspaces

`App.tsx` orchestrates the shell and lazy-loads the active viewer. Each workspace declares its own ribbon tabs and default tab through `WORKSPACE_MODE_CONFIG` in `src/utils/workspaceState.ts`.

| Workspace | Files | Ribbon tabs | Default tab |
| :--- | :--- | :--- | :--- |
| Document | DOCX, HTML | File, Home, Insert, Draw, Design, Layout, References, Review, View, AI | Home |
| Presentation | PPTX | File, Home, Insert, Design, View, AI | Home |
| Spreadsheet (Omnis Arithmos) | XLSX, XLS, CSV | File, Home, Insert, Formulas, Data, Review, View, AI | Home |
| PDF | PDF | File, View, Annotate | View |
| Plain text | TXT and other text | File, Edit, View | Edit |
| Markdown | MD | File, Edit, View | Edit |

Omnis Arithmos keeps references consistent across structural edits. `insertRowInSheet` / `deleteRowInSheet` (and the column variants) in `spreadsheetLayout.ts` shift the edited sheet's cells, objects and formulas; `applyStructureChangeToWorkbook` then applies the same `StructureChange` to every other sheet's cross-sheet formulas and to the workbook's defined names, and `renameSheetInWorkbook` rewrites sheet-qualified references (`=Sheet1!A1`) and names when a sheet is renamed. Both build on the token-based helpers in `spreadsheetFormulaEngine.ts`, so string literals are never touched.

New comments and replies are signed with the user's display name (`src/utils/userName.ts`, `localStorage` key `omnis-user-name`, falling back to “You”), which also defaults the Document Info author and the exported author metadata.

Viewers are separated by format: `DocxViewer` for rich HTML documents, `PresentationViewer` for slide JSON, `SpreadsheetViewer` for workbook JSON, `PdfViewer` for PDFs, `TextViewer` for text, and an image viewer for PNG/JPEG/WebP/SVG. Only the active tab is mounted at full fidelity; lazy loading keeps the initial bundle smaller.

## Per-tab state, undo, and recovery

Each open tab owns a `TabWorkspaceState` (`src/utils/workspaceState.ts`):

- `zoomPercent`, `scrollTop`, `scrollLeft`
- `cursor` (spreadsheet cell reference or document caret position)
- `ribbonTab` (last-used ribbon tab, validated against the file’s workspace)
- `undoStack`, `redoStack`, `lastUndoPushAt`
- `updatedAt`

Undo/redo history is stored per tab as content snapshots, capped at `MAX_UNDO_STACK = 50`, with rapid edits coalesced within `UNDO_COALESCE_MS = 800` ms. The toolbar Undo/Redo buttons walk this per-tab history and fall back to native `execCommand` history when no snapshot applies.

A tab is dirty when `content !== lastSavedContent`. Workspace preferences (`src/utils/workspacePrefs.ts`, stored under `omnis-workspace-prefs`) control launch behavior, default view mode for `.docx`/`.pdf`, default zoom, snapshot enablement/interval, and close confirmation.

Recovery snapshots are captured only for dirty tabs on the configured interval (default 15 seconds) and stored in `localStorage` under `omnis-session-recovery`. On the next launch Omnis offers **Restore Session** or **Discard**. Closing a tab, the window, or quitting checks dirty tabs and runs the unsaved-changes guard before calling `app:confirmClose`.

## Omnis AI service

Omnis AI runs in the main process and supports two modes:

- **Cloud mode** — uses a cloud provider key from the Multi-Key Vault or environment fallback.
- **Local mode** — sends requests to an Ollama-compatible endpoint (default `http://localhost:11434`, model `qwen2.5:3b`).

### Cloud providers and defaults

| Provider | Default model | Key prefix hint |
| :--- | :--- | :--- |
| Google Gemini | `gemini-2.5-flash` | `AIza` |
| Anthropic Claude | `claude-sonnet-4-5` | `sk-ant-` |
| OpenRouter | `openrouter/free` | `sk-or-` |
| OpenAI | `gpt-4o-mini` | `sk-` |
| OpenCode Zen | `deepseek-v4.1-flash-free` | `oc_` |

OpenCode Zen is supported by the service, key detection, and vault; the Settings cloud tile grid currently presents Gemini, Claude, OpenRouter, and OpenAI. Provider keys can also be supplied through environment variables when no key is saved in Settings:

| Variable | Purpose |
| :--- | :--- |
| `OMNIS_AI_API_KEY`, `OMNIS_GEMINI_API_KEY` | Cloud key fallback |
| `OMNIS_AI_CLOUD_PROVIDER` | Force the cloud provider |
| `OMNIS_AI_CLOUD_MODEL`, `OMNIS_AI_CLOUD_URL` | Override cloud model or endpoint |
| `OMNIS_LOCAL_AI_URL`, `OMNIS_LOCAL_AI_MODEL` | Local Ollama endpoint/model |
| `OMNIS_LOCAL_WHISPER_MODEL` | Override the local dictation model |
| `OMNIS_AI_TRANSCRIBE_URL`, `OMNIS_AI_TRANSCRIBE_MODEL` | Override cloud transcription endpoint/model |

### Requests and edits

`ai:chat` and `ai:stream` receive the active file context (workspace kind, selected text, document HTML, slide model, sheet/cell/range data) and ask the provider for a single JSON response. The service parses and sanitizes the response into an action:

- **Document edits**: rewrite or replace content, insert HTML, or create a new file.
- **Slide edits**: replace/update/delete slides, set notes, change theme.
- **Spreadsheet edits**: set cells, insert tables, apply formulas, or create a new sheet.
- **Creation actions**: `create_document`, `create_presentation`, `create_spreadsheet` add a new tab and leave the source file untouched.

The renderer animates applied edits (document sweep, slide reveal, spreadsheet pulse), with per-tab snapshots backing undo. The AI service also supports plain chat responses that make no file change.

### Multi-Key Vault and failover

Keys are stored in `userData/ai-config.json`. The main process encrypts each secret with Electron `safeStorage.encryptString` and stores the ciphertext as base64 with `protection: 'safeStorage'`. If the OS keyring is unavailable, it falls back to `protection: 'plaintext'` so saved keys remain usable; the file is written with mode `0600`. Raw keys never enter renderer `localStorage`; the renderer persists only non-secret vault metadata (labels, provider, masked preview, status, cooldown time) under `omnis-ai-key-vault`.

Key prefixes are detected on paste to suggest the matching provider (`oc_` → OpenCode Zen, `sk-ant-` → Claude, `AIza` → Gemini, `sk-or-` → OpenRouter, `sk-` → OpenAI).

Each vault entry has one status:

```mermaid
stateDiagram-v2
    [*] --> Active: key saved or set primary
    Active --> Standby: another key becomes active
    Active --> Cooldown: 402 / 429 / quota or usage-limit message
    Active --> Invalid: 401 / 403
    Cooldown --> Standby: 15-minute cooldown expires
    Standby --> Active: promoted by failover or "Use key"
    Invalid --> [*]: deleted by user
```

Request failover works as follows:

1. The service builds the candidate order from usable vault entries, prioritizing the active key and then remaining standby keys.
2. It sends the request to the first candidate.
3. On an invalid-key response (`401`/`403`), the entry is marked `invalid` and skipped for future requests.
4. On a quota/rate-limit response (`402`/`429` or a quota/usage-limit message), the entry is marked `cooldown` for 15 minutes (`VAULT_COOLDOWN_MS`).
5. The service promotes the next usable key to `active` and retries, returning a `failoverNotice` and the new `activeKeyLabel` to the renderer.
6. If every key is invalid or cooling down, the request returns an error with `allKeysExhausted`. If local Ollama is ready, the service reports `offlineReady`/`offlineModel`; AI chat offers **Continue in Offline Mode**, and template generation can fall back to a locally built draft.

Statuses returned to the UI: `active` (Active), `standby` (Standby), `cooldown` (Usage Limit Reached · Cooling down), and `invalid` (Invalid Key).

### Local AI connection

In local mode the service checks the Ollama endpoint (`/api/tags` for model availability) and can pull the configured model via `/api/pull`. Progress is streamed to the renderer on `ai:ollama:pullProgress`, which drives the Offline AI setup progress UI. If the local model is unavailable, status is returned to Settings and the AI ribbon rather than throwing across IPC.

## Dictation pipeline

Dictation is implemented by `src/hooks/useDictation.ts` and the main-process transcription handlers.

1. **Capture**: the renderer requests microphone access with `getUserMedia` and records with `MediaRecorder` (preferring `audio/webm;codecs=opus`, then WebM/Ogg/MP4 fallbacks).
2. **Resample**: the recorded blob is decoded with Web Audio and resampled through an `OfflineAudioContext` to 16 kHz mono Float32 PCM so Whisper receives the expected format.
3. **Transcribe**: the renderer invokes `ai:transcribeAudio` with the recording and PCM payload.
   - **Local mode**: the main process runs `@xenova/transformers` with `Xenova/whisper-tiny.en` by default (override `OMNIS_LOCAL_WHISPER_MODEL`). Model weights are cached under `userData/models/` after first use.
   - **Cloud mode**: the main process resolves the active transcription provider (OpenAI, OpenRouter, or Gemini) from settings/vault/environment and uses its key with the same failover rules. OpenAI and OpenRouter use multipart `/audio/transcriptions`; OpenRouter has a multimodal chat fallback; Gemini uses `generateContent` with inline audio.
4. **Normalize**: `normalizeDictationText` converts spoken commands into punctuation and line breaks (for example “period”, “comma”, “question mark”, “new line”, “new paragraph”, “open parenthesis”, “close quote”). Heuristics avoid rewriting ordinary prose such as “the period of the pendulum”.
5. **Insert**: the active editor receives the text at the current selection/caret. Stale or cancelled results are ignored. The floating Dictation Pill shows level animation, timer, Pause/Resume, and Stop.

## Local parsers, exporters, and PDF printing

### Opening files

`file:readFile` maps extensions to workspace content:

| Extension | Handling |
| :--- | :--- |
| `png`, `jpg`, `jpeg`, `webp`, `svg` | Read as base64 data URL for the image viewer |
| `pdf` | Read as base64 data URL for `PdfViewer` (pdf.js) |
| `docx` | Converted to HTML with Mammoth; page margins and paragraph formatting are extracted from the OOXML package |
| `pptx` | Slides, elements, and theme extracted with JSZip into presentation JSON |
| `xlsx`, `xls`, `csv` | Parsed into the spreadsheet model (`spreadsheetLayout.ts`) |
| Other text files | Read as UTF-8 text |

### Exporting files

`export:saveFile` shows a native save dialog pre-filled with the document title and extension, builds the output buffer in the main process, and writes it to disk. Formats are kind-specific:

| Workspace | Formats |
| :--- | :--- |
| Documents | PDF, DOCX, Markdown (`.md`), Plain Text (`.txt`) |
| Presentations | PDF (one 16:9 slide per page), PPTX |
| Spreadsheets | XLSX, CSV (active sheet), PDF (portrait/landscape, optional gridlines) |

`export:printToPdf` toggles `body.omnis-print-export` to apply print-only styling, waits briefly for layout, and captures the window with `webContents.printToPDF()` (A4 by default, 0.4 in margins, no background printing). `app:print` opens the system print dialog. `file:saveFile` performs direct saves/round-trips for DOCX, PPTX, XLSX/CSV, PDF, Markdown, and text.

## Theming and surface isolation

Workspace chrome is themed through CSS custom properties in `src/styles/themes.css`, applied via `data-theme` on the document root. `src/utils/appearance.ts` defines the presets, storage keys (`omnis-theme`, `omnis-accent`, `omnis-density`), and persistence.

- **8 theme presets**: Omnis Midnight (default), Obsidian, Nordic Slate, Graphite, Deep Pine, Warm Umber, Daylight Studio, Warm Parchment.
- **6 accent options**: Default Theme Accent, Steel Blue, Slate Indigo, Muted Sage, Warm Amber, Neutral Silver. The accent overrides `--omnis-accent` and `--omnis-accent-soft` independently of the base theme.
- **3 density options**: Compact (`0.88`), Comfortable (`1`), Spacious (`1.12`), exposed as `--omnis-density-scale` and consumed by ribbon and sidebar elements (`[data-ribbon-panel]`, `[data-sidebar-button]`, `[data-sidebar-nav]`, `[data-sidebar-row]`).

Chrome tokens (`--omnis-bg-canvas`, `--omnis-bg-surface`, `--omnis-bg-elevated`, `--omnis-bg-hover`, `--omnis-border-subtle`, text/muted/accent tokens) style only the shell: title bar, ribbon, sidebars, modals, status bar, and backdrop.

Document paper, slides, and spreadsheet grids are intentionally isolated from theme tokens so dark mode cannot alter exported pages or produce unreadable text:

```css
.document-sheet,
.slide-canvas,
.arithmos-grid {
  background: #ffffff;
  color: #0f172a;
  color-scheme: light;
}
```

The explicit dark-page preview exception `.docx-dark-preview .document-sheet` overrides only that preview to `#1f2937` background with `#e5e7eb` text.

## Unified canvas zoom

Zoom is owned by each tab’s workspace state (`zoomPercent`), with constants and helpers in `src/utils/canvasZoom.ts`:

- Range: 50%–200%, step 10%, default 100%
- Keyboard: `Ctrl/Cmd + =`, `+`, or NumpadAdd zooms in; `Ctrl/Cmd + -` or NumpadSubtract zooms out; `Ctrl/Cmd + 0` resets to 100%
- Wheel: `Ctrl/Cmd + wheel` zooms based on delta direction
- Electron zoom lock: visual zoom limits are clamped to 1, zoom factor is pinned to 1, and `zoom-changed` resets to 1

A single capture-phase `keydown` handler in `App.tsx` routes zoom actions to the **active tab only**. The PDF viewer’s toolbar presets and controls call the same controlled zoom setter. Because Chromium page zoom is locked, the application chrome never scales; only the active canvas does. Zoom is persisted per tab and survives tab switches.

## Help & Support and optional telemetry

`src/components/SupportModal.tsx` renders the in-app **Help & Support** dialog, opened from the `?` sidebar button above Settings or **File → Help & Support**. It has two tabs: **Quick Start** (workspace essentials, Omnis AI setup, and verified Omnis Arithmos formulas) and **Keyboard Shortcuts** (bindings that exist in this release). Below the tabs are the shared **Updates & Version** controls (current version, **Check for Updates**, download progress, and **Restart & Install**) and an interactive **Feedback & Bug Report** composer with a category selector (**Bug Report**, **Feature Request**, **General Feedback**), a message textarea, and a read-only diagnostics summary. `src/utils/supportDiagnostics.ts` formats the diagnostics block, builds `mailto:` links (`maliseni@chizalabs.com`, subject `[Omnis Feedback - <Category>]`), formats the complete clipboard report, and reads support configuration through `omnisApp.getSupportInfo()`. Email, public support board, and copy-report actions use `app:openExternal` → `shell.openExternal` (which accepts `http:`, `https:`, and `mailto:`) or the clipboard helpers. Diagnostics contain only Omnis version, OS platform/architecture, active theme, AI mode, and Electron version.

`electron/updaterService.ts` owns auto-updates through `electron-updater`:

- `autoUpdater.setFeedURL({ provider: 'github', owner: 'Maliseni1', repo: 'omnis-releases' })`, `autoDownload = false`, and `autoInstallOnAppQuit = true`.
- Unpackaged runs (`!app.isPackaged`) never call `checkForUpdates`; every update IPC returns the friendly `Development mode — updates disabled` status instead of throwing.
- Packaged builds schedule an automatic background check 5 seconds after `app.whenReady()`. The background check auto-downloads an available update; the renderer shows a bottom-right **Restart & Update Now** / **Later** banner when `update-downloaded` fires.
- Manual checks are available in **Settings → Workspace → Updates & Version** and **Help & Support**. The button reflects live states (`Checking...`, `Omnis is up to date`, `Update vX.X.X available — Download`, `Downloading (45%)...`, `Restart & Install`).
- `update-available` forwards `{ version, releaseNotes, releaseDate }`, `download-progress` forwards `{ percent, transferred, total, bytesPerSecond }`, and `update-downloaded` forwards `{ version, releaseNotes, releaseDate }`; each transition also broadcasts `updater:status`.
- `updater:install` marks the app close guard as confirmed and calls `autoUpdater.quitAndInstall(false, true)`.

The support board URL is resolved in `electron/supportInfo.ts` from `OMNIS_SUPPORT_URL`, then `package.json` `bugs.url` (`https://github.com/Maliseni1/omnis-releases/issues`), then `https://github.com/Maliseni1/omnis-releases/issues/new` as a last-resort fallback; only `http:`/`https:` URLs are accepted.

`electron/telemetryService.ts` owns the privacy-first startup ping:

- On first launch it creates `userData/telemetry.json` (mode `0600`) with a random UUID `installId`, `enabled: true`, schema version, and creation timestamp. The install ID stays in the main process and is never sent to the renderer.
- **Settings → Workspace → Privacy & Diagnostics** renders the **Share anonymous usage & crash statistics** toggle. Changes call `telemetry:setEnabled` and persist to `telemetry.json`; disabling skips the ping entirely on the next launch.
- After `app.whenReady()` creates the window, `sendLaunchPing()` runs fire-and-forget with a 5-second abort timeout (`timer.unref()`). Network/HTTP failures return quietly and never block or surface at startup. The launch window is already created before the ping starts.
- The official `@aptabase/electron` SDK is initialized in `electron/main.ts` before the `ready` event with the built-in Omnis Aptabase project key, overridable via `APTABASE_APP_KEY` (or `OMNIS_APTABASE_APP_KEY`).
- At startup, `app_started` is tracked with `{ version, platform, arch }` only when the toggle is enabled.
- The renderer can call `telemetry:track` through the `omnisTelemetry.track` preload bridge. The handler allowlists `workspace_opened` (`{ type: 'docx' | 'pptx' | 'xlsx' | 'pdf' }`), `template_used`, and `ai_action_run` (`{ mode: 'cloud' | 'offline' }`), rejects unknown names or extra properties, and never forwards file names, contents, paths, or prompts. Disabled telemetry skips the SDK call entirely.
- Configuration is environment-only:
  - `OMNIS_ANALYTICS_URL` alone: `POST` JSON `{ event: "app_launched", installId, version, platform, arch }` to that custom REST endpoint.
  - `OMNIS_ANALYTICS_URL` + `OMNIS_APTABASE_APP_KEY` (custom or self-hosted Aptabase): Aptabase ingest `POST <url>/api/v0/event` with the `App-Key` header and `{ timestamp, sessionId, eventName: "app_launched", systemProps, props: { installId, version, platform, arch } }`. A URL on an `aptabase` hostname requires the key, and an endpoint with no path gets `/api/v0/event`.
  - `OMNIS_APTABASE_APP_KEY` alone with a `US`/`EU` key: infers `https://us.aptabase.com/api/v0/event` or `https://eu.aptabase.com/api/v0/event`.
  - No configuration: the service still keeps the local `telemetry.json` state but sends nothing.

## Testing and CI

- Pure utility modules under `src/utils/` have Vitest suites (AI vault/execution/ribbon actions, appearance, canvas zoom, dictation normalization, editor defaults, export helpers, workspace prefs/session/state, mirror/parser helpers).
- Run `pnpm --filter omnis-desktop test` for the desktop suite, `pnpm --filter omnis-desktop lint` for ESLint, and `pnpm --filter omnis-desktop build` for `tsc -b` plus the Vite build.
- GitHub Actions CI runs lint and build for the desktop package on pushes to `main` and `feature/**` plus pull requests. Tagged `v*` releases build and publish Linux packages.

## Related documentation

- [User Guide](USER_GUIDE.md)
- [Keyboard Shortcuts](KEYBOARD_SHORTCUTS.md)
- [Changelog](../CHANGELOG.md)
