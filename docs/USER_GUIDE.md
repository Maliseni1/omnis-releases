# Omnis User Guide

Omnis is a desktop workspace for documents, presentations, spreadsheets, PDFs, and plain text, with AI assistance, live dictation, templates, and one export flow across formats. This guide covers daily use. For implementation details, see [Architecture](ARCHITECTURE.md); for key bindings, see [Keyboard Shortcuts](KEYBOARD_SHORTCUTS.md).

## Getting started

### Install and launch

Requires Node.js 18+ and pnpm 9.

```bash
pnpm install
pnpm --filter omnis-desktop dev
```

Prefer a packaged Linux build? See Build & Release (`pnpm --filter omnis-desktop dist` builds Linux AppImage and Debian packages).

When Omnis opens with no file, it shows the start experience with quick actions, recent files, featured templates, and the Template Gallery.

### Start screen and templates

- **Blank files**: start a new document (`.docx`), presentation (`.pptx`), Arithmos spreadsheet (`.xlsx`), or plain text file (`.txt`).
- **Open**: pick a file from disk, or reopen a recent file.
- **Template Gallery**: search and filter templates by category — **All**, **Documents**, **Presentations**, **Omnis Arithmos**, **Business**, **Academic**, and **Personal**. Each card renders a live preview of the built-in template. Opening a template creates a new, editable file in its native format.
- **Generate Custom Template with AI**: describe what you want, pick the target type (Document, Presentation, or Arithmos Sheet), and choose **✨ Generate**. The result opens as a new native file. If the selected AI provider is unavailable or returns unusable output, Omnis builds a structured local draft from your prompt instead and marks the result accordingly.

### Workspace basics

- The ribbon changes with the active file: Document, Presentation, Spreadsheet, PDF, Plain Text, and Markdown each show their own tabs.
- Use **Read** / **Edit** mode switching in the top workspace bar. PDFs and images are view-only. Omnis lets you choose whether `.docx` and `.pdf` open in Read or Edit by default in Settings → Workspace.
- Tabs can be switched, closed, duplicated, and managed from the tab context menu (Close, Close Other Tabs, Close Saved Tabs, Duplicate Tab, Close All Tabs).
- Drag and drop files onto the window to open them.

### Supported files

| Format | Open | Edit | Export |
| :--- | :---: | :--- | :--- |
| PDF | Yes | View only | PDF |
| DOCX / Word | Yes | Yes | PDF, DOCX, MD, TXT |
| PPTX / PowerPoint | Yes | Yes | PDF, PPTX |
| XLSX / XLS / CSV | Yes | Yes | XLSX, CSV, PDF |
| Markdown (`.md`) | Yes | Yes | PDF, DOCX, MD, TXT |
| TXT | Yes | Yes | PDF, DOCX, MD, TXT |
| HTML | Yes | Yes | PDF, DOCX, MD, TXT |
| Images (PNG, JPG, WebP, SVG) | Yes | View only | — |

RTF and ODT files open through the document workspace as text-based documents.

### PDF Studio

The PDF workspace renders pages lazily as you scroll, so large files open quickly. An auto-hiding reading bar offers page jumps (type a page number and press Enter, or Escape to revert), previous/next navigation, zoom presets and fit-width/fit-page controls, and rotation, alongside a document outline drawer and text search. PDF viewing, printing, and export are supported; PDF annotation editing is not part of this release.

## Omnis AI in 30 seconds

Omnis AI uses whichever default mode you select: **Cloud AI** (fast, needs a provider key and internet) or **Offline AI** (private, runs locally through an Ollama-compatible endpoint).

### 1. Open Settings → Intelligence

Choose one of the two mode cards:

- **Cloud AI (Fast & Smart)**
- **Offline AI (Private & Local)**

Your active mode is shown in the Omnis AI ribbon and AI chat panel.

### 2. Cloud mode: add a key

1. Pick a provider tile: **Gemini**, **Claude**, **OpenRouter**, or **OpenAI**.
2. Use the three-step **Get Key** guide if you do not have a key yet.
3. Paste your key and choose **Paste Key** (or save). Omnis detects the provider from the key prefix (`AIza…` Gemini, `sk-ant-…` Claude, `sk-or-…` OpenRouter, `sk-…` OpenAI), verifies the key, and stores it encrypted in the main process.

**Saved Keys (Multi-Key Vault)** appears once a key exists. From there you can rename a key, reorder it for priority, **Use** it to make it the active key, and delete it. You can save keys for several providers and switch between them without re-entering secrets.

If your active key fails:

- Quota, rate-limit, or usage-limit responses (`402`/`429` or matching provider messages) put the key in a 15-minute cooldown and Omnis automatically fails over to the next usable standby key, with a notice in the AI response.
- Invalid keys (`401`/`403`) are marked **Invalid Key** and skipped.
- If all saved keys are exhausted, the AI panel says so. When local AI is ready, click **Continue in Offline Mode** to run that request locally.

OpenCode Zen (`oc_…`, default model `deepseek-v4.1-flash-free`) is also supported by the key detection/service/vault even though it is not currently one of the cloud provider tiles.

Prefer environment variables? The main process also reads `OMNIS_AI_API_KEY` / `OMNIS_GEMINI_API_KEY`, `OMNIS_AI_CLOUD_PROVIDER`, `OMNIS_AI_CLOUD_MODEL`, and `OMNIS_AI_CLOUD_URL` when no saved key applies. See [Architecture](ARCHITECTURE.md#omnis-ai-service) for the full list.

### 3. Offline mode: run local AI

1. Install and start Ollama (or any Ollama-compatible server). The default endpoint is `http://localhost:11434` with model `qwen2.5:3b`.
2. Select **Offline AI** in Settings → Intelligence. Adjust the local model or server address if needed.
3. If the model is not present, use **Download Offline AI (1.9 GB)** in the Offline AI card. Progress streams into the Settings panel. The download goes through the configured Ollama server.

Offline AI keeps prompts and file content on your machine; cloud mode sends the active file context to the chosen provider.

### 4. Use AI on your file

- Open the AI chat from the sidebar **Omnis AI** button or the ribbon **AI** tab (**Chat**). The chat is scoped to the active file.
- Ask questions or request edits. Omnis can edit the active document, slides, or spreadsheet cells; create a new presentation, spreadsheet, or document from the current file’s content without overwriting the source; and answer general questions.
- The **AI ribbon** also exposes quick actions (Summarize, Translate, Fix Grammar, Rewrite/Polish) and file-aware Smart Generate actions.
- Applied edits animate on the canvas and can be undone from the tab’s toolbar undo history. Press `Esc` during an AI edit animation to cancel it.
- AI chat prompts can be dictated with the microphone button in the prompt bar.

## Live dictation

Use dictation to turn speech into text at the current caret.

1. Open a document (DOCX/HTML), plain text, or Markdown file in edit mode.
2. Click **Dictate** in the ribbon (available from the Home, AI, or text editor ribbon). Microphone permission is requested on first use.
3. Speak. The floating **Dictation Pill** appears at the bottom center with a live level waveform, elapsed timer, and **Pause/Resume** and **Stop** controls.
4. Press **Stop** to transcribe and insert the result at the caret. The transcription uses the dictation mode associated with your AI mode.

Dictation supports spoken punctuation and layout commands. Examples: “period”, “comma”, “semicolon”, “colon”, “question mark”, “exclamation mark”, “ellipsis”, “apostrophe”, “hyphen”, “dash”, “open parenthesis” / “close parenthesis”, “open bracket” / “close bracket”, “open quote” / “close quote”, “new line”, and “new paragraph”. Omnis applies context heuristics so ordinary prose such as “the period of the pendulum” is not rewritten.

- **Local mode** transcribes with Whisper (`@xenova/transformers`, default `Xenova/whisper-tiny.en`, cached in `userData/models/` after first use) entirely on your machine.
- **Cloud mode** sends audio to a configured cloud transcription provider (OpenAI, OpenRouter, or Gemini) using your vault keys and the same failover behavior as AI chat.
- Microphone permission errors, missing/busy devices, and transcription failures appear as visible feedback. Cancelled or stale transcriptions are discarded.
- Dictation is also available for AI chat prompts through the microphone button in the prompt bar.

## Omnis Arithmos (spreadsheets)

Omnis Arithmos is the spreadsheet workspace for `.xlsx`, `.xls`, and `.csv` files. Its ribbon follows the familiar layout: **File | Home | Insert | Formulas | Data | Review | View | AI**.

### Formulas

- Start a formula with `=`. The engine supports arithmetic (`+ - * / ^ %`), comparisons (`= <> < > <= >=`), text joining (`&`), cell references and ranges (`$` absolute references, whole columns `A:A` and rows `1:3`), cross-sheet references (`=Sheet2!B4`, `='Q1 Sales'!A1`), and defined names.
- About 135 functions across financial (`PMT`, `NPV`, `IRR`), logical (`IF`, `IFS`, `SWITCH`, `IFERROR`), text (`TEXTJOIN`, `SUBSTITUTE`), date & time (`EDATE`, `DATEDIF`), lookup (`XLOOKUP`, `VLOOKUP`, `INDEX`/`MATCH`), math (`SUMIFS`, `SUMPRODUCT`, `SUBTOTAL`), statistical (`AVERAGEIFS`, `STDEV.S`, `MEDIAN`), and information categories. Start typing a name for autocomplete, or use **Formulas → Insert Function** (or the `fx` button) for argument help and a live result.
- Errors surface as `#REF!`, `#DIV/0!`, `#VALUE!`, `#NAME?`, `#N/A`, and `#NUM!`; circular references are detected.
- **References follow the cells.** Inserting or deleting rows and columns updates formulas on the sheet, formulas on other sheets that point at it, and defined names; references into deleted cells become `#REF!`. Renaming a sheet rewrites every `=OldName!A1` reference and name to the new sheet name.
- **Formulas → Defined Names**: Name Manager, Define Name, Use in Formula, and Create from Selection. **Formula Auditing**: Trace Precedents/Dependents, Show Formulas (``Ctrl + ` ``), Error Checking, Evaluate Formula, and the Watch Window.
- The sheet recalculates automatically. Switch **Calculation Options** to Manual, then press `F9` (Calculate Now) or `Shift + F9` (Calculate Sheet).

### Formats and editing

- Number formats: General, Number, Currency, Accounting, Percentage, Date, with decrease/increase decimal controls.
- Text formatting, fills, borders, alignment, wrapping, and cell merging are on the Home ribbon.
- Use the formula bar or type directly into a cell. Double-click or press `F2` to edit without replacing content.
- Copy, cut, and paste selections with the standard shortcuts (`Ctrl/Cmd + C/X/V`).

### Insert: charts, PivotTables, and objects

- **Charts**: Column, Bar, Line, Area, Pie, Donut, Waterfall, Funnel, Scatter, Bubble, Radar, Treemap, and Combo, read from the current selection. **Recommended Charts** previews the best fits. Charts are draggable, resizable cards with data labels and custom series colors.
- **PivotTables** (and Recommended PivotTables) with a fields drawer for Rows, Columns, Values (Sum, Count, Average, Min, Max), and Filters. Pivots stay live as the source changes.
- **Sparklines** (Line, Column, Win/Loss), **Slicers**, and date **Timelines** for filtering.
- Pictures, shapes, icons, SmartArt, text boxes, WordArt, signature lines, embedded objects, headers and footers, symbols, and an equation builder.
- **Comments** are threaded, with replies, edit, resolve, and delete, and are signed with your display name (Settings → Workspace). Notes remain available alongside them.

### Conditional formatting

Rule types include cell value comparisons (greater than, less than, between, equal to), text that contains, duplicate values, data bars, and color scales. Rules can be enabled/disabled, reordered, and deleted from the Conditional Formatting panel.

### Data validation

Validation types: **List of Items**, **Whole Number**, **Decimal**, **Date**, and **Text Length**. Operators include Any value, Between, Greater Than, Less Than, and Equal To. Each rule can carry input and error messages.

### Data, Review, and View

- **Data**: import From Text/CSV, From Web, or From Table/Range and manage them in **Queries & Connections** (Refresh All). Text to Columns, Flash Fill (`Ctrl + E`), Remove Duplicates, Consolidate, Goal Seek, Data Tables, Forecast Sheet, Group/Ungroup outlines, and Subtotal. Sort and filter respect header rows and formula results.
- **Review**: Spelling (`F7`), Thesaurus (`Shift + F7`), Workbook Statistics, Check Accessibility with one-click fixes, Protect Sheet, Allow Edit Ranges, Protect Workbook, Translate, and Smart Lookup.
- **View**: Normal, Page Break Preview, and Page Layout (the previews match PDF export), Custom Views, Zoom to Selection, Freeze Panes, Split, View Side by Side with synchronous scrolling, gridlines and formula bar toggles, and **Macros** (`Alt + F8`) that record formatting and entry steps (they cannot run code).
- Find and replace, tables, hyperlinks, cell notes, and page orientation, margins, print area, and print gridlines for PDF/print output.

### Handy spreadsheet keys

- `Enter` commits and moves down; `Shift + Enter` moves up.
- `Tab` commits and moves right; `Shift + Tab` moves left.
- `Esc` cancels editing; arrow keys move; `Shift + arrows` extends the selection.
- `F2` edits the active cell; typing a printable character starts editing.
- `Delete` / `Backspace` clears contents.
- `Ctrl/Cmd + A` selects the whole sheet; `Shift + Space` selects the row; `Ctrl/Cmd + Space` selects the column.

## Export, print, and merge

### Unified export

Open **File → Export** and choose a format. Omnis uses native save dialogs and names files from the document title.

| File type | Formats |
| :--- | :--- |
| Documents | PDF, Word Document (`.docx`), Markdown (`.md`), Plain Text (`.txt`) |
| Presentations | PDF (one 16:9 slide per page), PowerPoint (`.pptx`) |
| Spreadsheets | Excel Workbook (`.xlsx`), CSV (active sheet), PDF Sheet |

Spreadsheet PDF export offers **Portrait/Landscape** orientation and a **Print gridlines** option. Exports are generated from the document model in the main process; preview/theme colors never alter the white paper output.

### Print

Use `Ctrl/Cmd + P` or File → Print to open the system print dialog. Printing applies a clean print stylesheet that renders only paper pages, slides, or sheet tables.

### Merge open files

**Merge** combines open text-based files in tab order into one `.txt` file with `===== filename =====` headers.

## Personalize Omnis

Open **Settings** from the sidebar or the gear button. Sections appear in this order: Appearance, Intelligence, Editor, Workspace (including Updates & Version and Privacy & Diagnostics).

### Appearance

- **Themes**: Omnis Midnight (default), Obsidian, Nordic Slate, Graphite, Deep Pine, Warm Umber, Daylight Studio, and Warm Parchment. The swatch grid in Settings shows the palette previews.
- **Accent color**: Default Theme Accent, Steel Blue, Slate Indigo, Muted Sage, Warm Amber, Neutral Silver.
- **Interface density**: Compact, Comfortable (default), Spacious. Density changes chrome spacing only; paper and slide surfaces stay fixed.
- Theme, accent, and density apply to the workspace chrome. Document paper, slides, and spreadsheet grids remain white/light with dark text for reliable exports; the explicit **dark page preview** option in document view changes only that preview.

### Editor defaults

Defaults applied when creating new files, with a **Reset to Defaults** button:

- **Spell Check** and **Auto-Save Documents** toggles (auto-save applies to files with a filesystem path).
- **Documents (.docx)**: default font (Calibri, Arial, Inter, Times New Roman, Georgia, Play), font size (10/11/12 pt), line spacing (1.15/1.2/1.5), page size (A4/Letter), and page margins (Normal 1", Narrow 0.5", Moderate).
- **Visual Guides**: horizontal ruler, margin crop marks, status bar.
- **Omnis Arithmos**: show gridlines, auto-recalculate.
- **Presentations**: aspect ratio (16:9/4:3) and editor theme (Midnight, Clean Light, Slate).

### Workspace settings

**Settings → Workspace** controls startup and session protection, with its own **Reset to Defaults** button:

- **Your Display Name**: the name that signs new comments and replies (Omnis Docs and Arithmos) and fills the **Document Info** author for files that have none. Leave it blank to sign comments as “You”.
- **On Launch Behavior**: Show Start & Template Gallery (default), Reopen Last Session’s Tabs, or Start with a Blank Document.
- **Default View & Canvas Zoom**: default Read/Edit mode for `.docx`/`.pdf`; default canvas zoom (Fit to Width, 100%, 110%).
- **Autosave & Unsaved Tab Guards**: automatic session snapshots on/off, snapshot interval (15s/30s/1m), and **Confirm Before Closing Unsaved Tabs**.
- **Privacy & Diagnostics**: **Share anonymous usage & crash statistics** (on by default). When enabled, Omnis sends one lightweight `app_launched` startup ping containing a random anonymous install ID, Omnis version, OS platform, and architecture. Turning it off stops all telemetry.

### Help & Support

Open **Help & Support** from the `?` sidebar button above Settings, or from **File → Help & Support**.

- **Quick Start** tab: workspace essentials, Omnis AI setup tips, and Omnis Arithmos formula basics.
- **Keyboard Shortcuts** tab: a scannable cheat sheet grouped by global workspace, canvas zoom, documents, slides, and spreadsheets.
- **Feedback & Bug Report**: choose **Bug Report**, **Feature Request**, or **General Feedback**, write a message, and use one of three actions:
  - **Send via Email**: opens your email app addressed to `maliseni@chizalabs.com` with subject `[Omnis Feedback - <Category>]` and the message plus diagnostics in the body.
  - **Open Public Support Board**: opens the configured public support board (`OMNIS_SUPPORT_URL` or `package.json` `bugs.url`, which points to `https://github.com/Maliseni1/omnis-releases/issues`, with `https://github.com/Maliseni1/omnis-releases/issues/new` as fallback).
  - **Copy Report to Clipboard**: copies the complete feedback message and diagnostics, with a **Copied** confirmation badge.
- **System diagnostics** are auto-attached to every report: Omnis version, OS platform and architecture, active theme, AI mode, and Electron version.

Diagnostics never include document contents, file paths, keys, or other personal data.

### Session recovery and tab state

Each tab remembers its own zoom, scroll position, cursor/cell, and last ribbon tab. Unsaved tabs are snapshotted periodically to local storage (only dirty tabs). If Omnis closes with unsaved tabs, the next launch offers **Restore Session** or **Discard**. Closing a dirty tab or window prompts to confirm first.

### Updates & Version

**Settings → Workspace → Updates & Version** and **Help & Support** show the current version (1.0.0 in this release) and an interactive **Check for Updates** button backed by `electron-updater` and the public releases repository `https://github.com/Maliseni1/omnis-releases`. The button reflects live states: **Checking...**, **Omnis is up to date**, **Update vX.X.X available — Download**, **Downloading (45%)...**, and **Restart & Install**. Packaged builds also check 5 seconds after startup and download updates in the background; when finished, a bottom-right banner offers **Restart & Update Now** or **Later**. In unpackaged development builds the control reports **Development mode — updates disabled**.

## Tips and troubleshooting

- **AI key rejected?** Recheck the key in Settings → Intelligence. `401/403` marks a key invalid; `429`/quota messages start a 15-minute cooldown and fail over to another saved key.
- **Offline AI says Ollama is missing?** Confirm Ollama is installed and running at the configured local URL (default `http://localhost:11434`), then download the local model from Settings.
- **Dictation has no sound input?** Check microphone permissions, make sure the input device is connected and not used exclusively by another app, then try again.
- **PDF controls hidden?** The PDF toolbar auto-hides after 2.5 seconds of inactivity; move the pointer over the viewer to bring it back.
- **Export to PDF looks different from dark mode?** Paper output is intentionally always light. The dark page preview is a viewing aid, not an export theme.
- **Where are my files and settings?** Files stay where you save them. Appearance, editor defaults, workspace preferences, vault metadata, and recovery snapshots live in local storage; AI secrets live encrypted in the app’s `userData/ai-config.json`; the anonymous telemetry install ID and on/off preference live in `userData/telemetry.json`.
- **Need to report a bug or disable telemetry?** Use **Help & Support → Feedback & Bug Report** to email, copy, or open the public support board, and use **Settings → Workspace → Privacy & Diagnostics** to turn anonymous usage statistics off. When enabled, Omnis reports `app_started` plus allowlisted `workspace_opened`, `template_used`, and `ai_action_run` milestones through the official Aptabase SDK using the built-in Omnis Aptabase project key (override with `APTABASE_APP_KEY` or `OMNIS_APTABASE_APP_KEY`), or `OMNIS_ANALYTICS_URL` for a self-hosted or custom analytics endpoint. Set `OMNIS_SUPPORT_URL` to point **Open Public Support Board** at your own tracker.

## Related documentation

- [Keyboard Shortcuts](KEYBOARD_SHORTCUTS.md)
- [Architecture](ARCHITECTURE.md)
- [Changelog](../CHANGELOG.md)
