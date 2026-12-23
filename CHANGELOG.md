# Changelog

All notable changes to Omnis are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to its desktop package versioning (`apps/desktop/package.json`).

## [1.0.0] - 2026-12-23

### Added

- **Omnis AI assistant** with Cloud and Offline modes, file-aware chat and quick ribbon actions (Summarize, Translate, Fix Grammar, Rewrite/Polish), and Smart Generate actions for documents, slides, and spreadsheets.
- **Multi-Key AI Vault**: store keys for multiple cloud providers, name and reorder them, choose the active key, and automatically fail over to standby keys when a key hits a quota/rate limit (15-minute cooldown) or is invalid. Keys are encrypted with Electron `safeStorage` in the main process, with a private-file fallback when a keyring is unavailable; the renderer only receives masked previews.
- Cloud provider support with key-prefix detection and defaults for Gemini (`gemini-2.5-flash`), Claude (`claude-sonnet-4-5`), OpenRouter (`openrouter/free`), OpenAI (`gpt-4o-mini`), and OpenCode Zen (`deepseek-v4.1-flash-free`).
- **Offline AI** via an Ollama-compatible endpoint (default `http://localhost:11434`, `qwen2.5:3b`), with model status checks, an in-app model download with progress, and an option to continue in Offline Mode when cloud keys are exhausted.
- **Live dictation** with microphone capture, a floating Dictation Pill (waveform, timer, Pause/Resume, Stop), local Whisper transcription via `@xenova/transformers` with cached models, cloud transcription (OpenAI, OpenRouter, Gemini) with vault failover, and spoken punctuation/formatting commands.
- **Unified canvas-only zoom** across all workspaces: `Ctrl/Cmd + =/+/-/0`, `Ctrl/Cmd + wheel`, and PDF toolbar presets scale only the active tab’s canvas between 50% and 200%. Chromium page zoom is locked so workspace chrome never scales; each tab keeps its own zoom.
- **Start screen and Template Gallery** with live template previews, search, category filters, and built-in native templates (documents, presentations, Arithmos sheets, and text).
- **AI template generation**: describe a template, pick Document / Presentation / Arithmos Sheet, and generate a native file through the active AI provider, with a local structured draft fallback when the provider is unavailable.
- **Omnis Docs** full ribbon set: Insert (tables with a live ghost preview, pictures, shapes, icons, links, symbols, text boxes, online video, margin comments, page borders), Design (document themes, style sets, Colors/Fonts/Paragraph Spacing pickers and custom themes), Layout (Breaks, Hyphenation, Arrange), References (table of contents, citations and bibliography, captions, Researcher, Index, Table of Authorities), Review (track changes and review tools), Draw (pen/pencil/highlighter SVG ink that is saved with the document), and View (Print/Web Layout, Immersive Reader, Page Movement, precision rulers, guides, and color preview modes). Named styles, page setup, formatting marks, and Markdown/plain-text editors with live preview remain.
- **Document Info panel** (**File → Document Info**): title, author, tags and notes, word/character counts, editing time, created/modified dates, version history with restore, lock editing, and an inspector that removes author metadata before sharing.
- **Your Display Name** (**Settings → Workspace**, stored as `omnis-user-name`): signs new comments and replies in Omnis Docs and Arithmos (falling back to “You” when blank) and fills the Document Info author for files that have none.
- **Omnis Slides**: shapes, transitions and bullet animations; smart blocks, tables, charts, and picture formatting; dedicated text box formatting; multi-select with align/distribute controls and slide backgrounds; an expanded design gallery; a six-layout slide picker with placeholder hints; a dedicated **Slide Master** editing mode; slide sorter with sections; and a slideshow with presenter view, presenter HUD, laser pointer, and ink annotations (`F5`, arrow/Space/Page navigation, `Esc` to exit).
- **Omnis Arithmos** complete ribbon set (File | Home | Insert | Formulas | Data | Review | View | AI):
  - **Formula engine** with about 135 functions (financial, logical, text, date & time, lookup including `XLOOKUP`/`XMATCH`, math, statistical, information), `^`/`%`, whole-column/row ranges, cross-sheet references, defined names, cycle detection, and standard error codes (`#NAME?`, `#VALUE!`, `#NUM!`, `#N/A`, `#REF!`, `#DIV/0!`). Formula autocomplete and an Insert Function builder with argument help.
  - **Automatic reference updates**: inserting or deleting rows and columns rewrites formulas on the sheet, cross-sheet references on other sheets (`=Sheet1!A1`), and defined names; renaming a sheet rewrites every reference to it.
  - **Home**: clipboard with Paste Values/Formatting and Format Painter, font sizing, text orientation and indent, a WCAG-AA Cell Styles gallery, row/column sizing and AutoFit, tab color, sheet protection, and Fill Down/Right/Up/Left.
  - **Insert**: PivotTables and Recommended PivotTables, Line/Column/Win-Loss sparklines, slicers and timelines, a full chart suite (Column, Bar, Line, Area, Pie, Donut, Waterfall, Funnel, Scatter, Bubble, Radar, Treemap, Combo) with Recommended Charts, pictures, shapes, icons, SmartArt, threaded comments, text boxes, WordArt, signature lines, embedded objects, headers and footers, symbols, and an equation builder.
  - **Formulas**: Name Manager, Define Name, Create from Selection, Trace Precedents/Dependents, Show Formulas, Error Checking, Evaluate Formula, Watch Window, and Automatic/Manual calculation (`F9`, `Shift+F9`).
  - **Data**: From Text/CSV, From Web, and From Table/Range with Queries & Connections and Refresh All; Text to Columns, Flash Fill (`Ctrl+E`), Remove Duplicates, Consolidate; Goal Seek, Data Tables, and Forecast Sheet; Group/Ungroup outlines and Subtotal; hardened sort, filter, and validation.
  - **Review**: Spelling (`F7`), Thesaurus (`Shift+F7`), Workbook Statistics, Check Accessibility with one-click fixes, Allow Edit Ranges, Protect Workbook, Translate, and Smart Lookup.
  - **View**: Normal, Page Break Preview, and Page Layout views sharing one print layout with PDF export; Custom Views; Zoom to Selection; Freeze Panes at the active cell; Split panes; View Side by Side with synchronous scrolling; and declarative Macros (`Alt+F8`) with built-in macros that cannot run code.
  - Number formats, conditional formatting, data validation, freeze panes, header filters, tables, merges, links, notes, find/replace, and print setup. Exported `.xlsx` files store calculated results as cached values.
- **PDF Studio**: lazy page rendering with smooth scrolling, an auto-hiding reading bar with page jumps and previous/next, zoom presets with fit-width/fit-page, rotation, outline drawer, text search, print, and clean PDF export.
- **Unified export panel** with format options matched to the file kind: documents (PDF, DOCX, MD, TXT), presentations (PDF slides, PPTX), and spreadsheets (XLSX, CSV, PDF with orientation and gridline options). Merge open text files into one text document.
- **Appearance customization**: 8 theme presets, 6 accent options, and 3 interface densities, with isolated white paper/slide/grid surfaces so document output is independent of the UI theme.
- **Settings** organized into Appearance, Updates & Version, Intelligence, Editor (defaults for documents, visual guides, spreadsheets, and presentations), and Workspace (launch behavior, default view/zoom, snapshots, unsaved-close guard, and privacy toggle).
- **Help & Support modal**: opened from the `?` sidebar button above Settings or **File → Help & Support**, with **Quick Start** and **Keyboard Shortcuts** tabs, plus an in-app **Feedback & Bug Report** composer (category selector, message box, system diagnostics, **Send via Email** to `maliseni@chizalabs.com`, **Open Public Support Board**, and **Copy Report to Clipboard**). Diagnostics include Omnis version, OS platform/architecture, active theme, AI mode, and Electron version only, with no files, paths, or API keys.
- **Optional anonymous telemetry**: the official `@aptabase/electron` SDK initialized before the `ready` event with the built-in Omnis Aptabase project key (overridable via `APTABASE_APP_KEY` or `OMNIS_APTABASE_APP_KEY`), an `app_started` event (`{ version, platform, arch }`), and an allowlisted `telemetry:track` bridge for `workspace_opened` (`{ type }`), `template_used`, and `ai_action_run` (`{ mode }`) milestones, all skipped when the enabled-by-default **Share anonymous usage & crash statistics** toggle in Settings → Workspace is off. A random local `installId` in `userData/telemetry.json` still backs the non-blocking `app_launched` ping to a custom REST endpoint (`OMNIS_ANALYTICS_URL`) or Aptabase (`OMNIS_APTABASE_APP_KEY`), failing silently offline.
- **Standalone Linux & Windows installers**: electron-builder targets AppImage/`.deb` on Linux and NSIS on Windows, with `.docx`, `.pptx`, `.xlsx`, `.csv`, and `.pdf` file associations that open double-clicked files in a new tab. Packaging metadata, update checks, and support links point to the public releases repository `https://github.com/Maliseni1/omnis-releases`, with `OMNIS_SUPPORT_URL` as an env override.
- **Workspace resilience**: per-tab zoom/scroll/cursor/ribbon/undo state, autosave recovery snapshots for dirty tabs, unsaved-change close protection.
- **Automatic & manual updates**: `electron-updater` is configured for the GitHub `Maliseni1/omnis-releases` feed with a packaged-build guard (`Development mode — updates disabled`), a background check 5 seconds after startup that auto-downloads updates, a bottom-right **Restart & Update Now** / **Later** banner, and shared **Check for Updates** controls in **Settings → Workspace** and **Help & Support** (checking, up-to-date, available, download progress, and restart states).

### Security

- The renderer runs sandboxed with web security on and a Content-Security-Policy; the preload exposes an allowlisted IPC bridge instead of a generic one.
- The main process authorizes every renderer file path; folder grants are session-only and skip dotfiles.
- Rendered and imported HTML is sanitized with DOMPurify (YouTube and Vimeo embeds still render).
- Saves are atomic, so PDF, image, and other binary files are no longer corrupted on write.
- AI requests time out and fail over to the next key; Gemini keys are kept out of request URLs.

### Changed

- Rebranded the assistant to **Omnis AI** with a typewriter welcome and contextual quick prompts.
- Start screen layout refreshed with featured templates, recent files, and a searchable gallery.
- Workspace preferences moved into Settings with reset-to-defaults actions.
- Sidebar and workspace navigation controls updated for the new shell layout.

### Fixed

- DOCX saves keep page margins and page properties; the DOCX page canvas stays centered and unclipped when zoomed.
- Saved and exported files appear in the Explorer immediately, and Document Info shows the file's real creation time.
- Opening the same file twice no longer leaves a blank canvas, and the unsaved-close prompt no longer force-quits early.
- New blank documents and text files now open genuinely empty instead of inserting the old placeholder sentence; rich-text editors show only a CSS placeholder hint when empty.
- Help & Support now uses an in-app feedback composer instead of opening a private GitHub issue URL that could 404.
- Invalid cloud keys are now marked invalid and failover moves to the next saved key instead of repeatedly retrying a rejected key.
- Workspace file navigation controls behave consistently when switching tabs and workspaces.
- Dictation punctuation normalization preserves ordinary prose (for example, “period” as a noun) while still converting spoken commands.

For implementation details, see [Architecture](docs/ARCHITECTURE.md). For usage, see the [User Guide](docs/USER_GUIDE.md) and [Keyboard Shortcuts](docs/KEYBOARD_SHORTCUTS.md).
