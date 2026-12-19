# Changelog

All notable changes to Omnis are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to its desktop package versioning (`apps/desktop/package.json`).

## [0.1.1] - 2026-12-19

### Added

- **Omnis AI assistant** with Cloud and Offline modes, file-aware chat and quick ribbon actions (Summarize, Translate, Fix Grammar, Rewrite/Polish), and Smart Generate actions for documents, slides, and spreadsheets.
- **Multi-Key AI Vault**: store keys for multiple cloud providers, name and reorder them, choose the active key, and automatically fail over to standby keys when a key hits a quota/rate limit (15-minute cooldown) or is invalid. Keys are encrypted with Electron `safeStorage` in the main process, with a private-file fallback when a keyring is unavailable; the renderer only receives masked previews.
- Cloud provider support with key-prefix detection and defaults for Gemini (`gemini-2.5-flash`), Claude (`claude-sonnet-4-5`), OpenRouter (`openrouter/free`), OpenAI (`gpt-4o-mini`), and OpenCode Zen (`deepseek-v4.1-flash-free`).
- **Offline AI** via an Ollama-compatible endpoint (default `http://localhost:11434`, `qwen2.5:3b`), with model status checks, an in-app model download with progress, and an option to continue in Offline Mode when cloud keys are exhausted.
- **Live dictation** with microphone capture, a floating Dictation Pill (waveform, timer, Pause/Resume, Stop), local Whisper transcription via `@xenova/transformers` with cached models, cloud transcription (OpenAI, OpenRouter, Gemini) with vault failover, and spoken punctuation/formatting commands.
- **Unified canvas-only zoom** across all workspaces: `Ctrl/Cmd + =/+/-/0`, `Ctrl/Cmd + wheel`, and PDF toolbar presets scale only the active tab’s canvas between 50% and 200%. Chromium page zoom is locked so workspace chrome never scales; each tab keeps its own zoom.
- **Start screen and Template Gallery** with live template previews, search, category filters, and built-in native templates (documents, presentations, Arithmos sheets, and text).
- **AI template generation**: describe a template, pick Document / Presentation / Arithmos Sheet, and generate a native file through the active AI provider, with a local structured draft fallback when the provider is unavailable.
- **Rich document workspace** enhancements: named styles, paragraph and page layout controls, visual guides (rulers, crop marks), formatting marks, Markdown and plain-text editors with live preview, and dictation insertion.
- **Presentation editor and slideshow**: element editing, theme selection, slide sorter/normal views, and full-screen presenting (`F5`, arrow/Space/Page navigation, `Esc` to exit).
- **Omnis Arithmos** spreadsheet tools: formulas (`IF`, `SUM`, `AVERAGE`/`AVG`, `COUNT`, `MIN`, `MAX`), number formats, conditional formatting, data validation, charts (bar, column, line, area, pie/donut) with palettes, freeze panes, sort/filter, tables, merges, links, notes, find/replace, and print setup.
- **Unified export panel** with format options matched to the file kind: documents (PDF, DOCX, MD, TXT), presentations (PDF slides, PPTX), and spreadsheets (XLSX, CSV, PDF with orientation and gridline options). Merge open text files into one text document.
- **Appearance customization**: 8 theme presets, 6 accent options, and 3 interface densities, with isolated white paper/slide/grid surfaces so document output is independent of the UI theme.
- **Settings** organized into Appearance, Updates & Version, Intelligence, Editor (defaults for documents, visual guides, spreadsheets, and presentations), and Workspace (launch behavior, default view/zoom, snapshots, unsaved-close guard, and privacy toggle).
- **Help & Support modal**: opened from the `?` sidebar button above Settings or **File → Help & Support**, with **Quick Start** and **Keyboard Shortcuts** tabs, plus an in-app **Feedback & Bug Report** composer (category selector, message box, system diagnostics, **Send via Email** to `maliseni@chizalabs.com`, **Open Public Support Board**, and **Copy Report to Clipboard**). Diagnostics include Omnis version, OS platform/architecture, active theme, AI mode, and Electron version only, with no files, paths, or API keys.
- **Optional anonymous telemetry**: a random local `installId` stored in `userData/telemetry.json`, an enabled-by-default **Share anonymous usage & crash statistics** toggle in Settings → Workspace, and a non-blocking `app_launched` startup ping (`{ installId, version, platform, arch }`) to a custom REST endpoint (`OMNIS_ANALYTICS_URL`) or Aptabase (`OMNIS_APTABASE_APP_KEY`), failing silently offline.
- **Standalone Linux & Windows installers**: electron-builder targets AppImage/`.deb` on Linux and NSIS on Windows, with `.docx`, `.pptx`, `.xlsx`, `.csv`, and `.pdf` file associations that open double-clicked files in a new tab. Packaging metadata, update checks, and support links point to the public releases repository `https://github.com/Maliseni1/omnis-releases`, with `OMNIS_SUPPORT_URL` as an env override.
- **Workspace resilience**: per-tab zoom/scroll/cursor/ribbon/undo state, autosave recovery snapshots for dirty tabs, unsaved-change close protection, and a manual update check against GitHub releases.

### Changed

- Rebranded the assistant to **Omnis AI** with a typewriter welcome and contextual quick prompts.
- Start screen layout refreshed with featured templates, recent files, and a searchable gallery.
- Workspace preferences moved into Settings with reset-to-defaults actions.
- Sidebar and workspace navigation controls updated for the new shell layout.

### Fixed

- New blank documents and text files now open genuinely empty instead of inserting the old placeholder sentence; rich-text editors show only a CSS placeholder hint when empty.
- Help & Support now uses an in-app feedback composer instead of opening a private GitHub issue URL that could 404.
- Invalid cloud keys are now marked invalid and failover moves to the next saved key instead of repeatedly retrying a rejected key.
- Workspace file navigation controls behave consistently when switching tabs and workspaces.
- Dictation punctuation normalization preserves ordinary prose (for example, “period” as a noun) while still converting spoken commands.

For implementation details, see [Architecture](docs/ARCHITECTURE.md). For usage, see the [User Guide](docs/USER_GUIDE.md) and [Keyboard Shortcuts](docs/KEYBOARD_SHORTCUTS.md).
