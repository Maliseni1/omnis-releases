# Keyboard Shortcuts

Shortcuts use `Ctrl` on Windows/Linux and `Cmd` on macOS unless noted. Only bindings wired to handlers in the current release are listed.

> **Note:** Some sidebar buttons display shortcut hints (`Ctrl/Cmd + 1` for Home, `Ctrl/Cmd + J` for Omnis AI, `Ctrl/Cmd + ,` for Settings). Those labels are not bound to key handlers in this release — use the sidebar buttons or ribbon controls instead.

## Global Workspace & Tabs

| Shortcut | Action |
| :--- | :--- |
| `Ctrl/Cmd + N` | Open the New File menu |
| `Ctrl/Cmd + O` | Open a file |
| `Ctrl/Cmd + S` | Save the active file |
| `Ctrl/Cmd + Shift + S` | Save As |
| `Ctrl/Cmd + P` | Print the active file |
| `Ctrl/Cmd + W` | Close the active tab (prompts before discarding unsaved changes) |
| `Ctrl/Cmd + Tab` | Switch to the next tab |
| `Ctrl/Cmd + Shift + Tab` | Switch to the previous tab |
| `Ctrl/Cmd + F` | Find in the active workspace (document search, rich-text find/replace, spreadsheet find, or PDF search) |
| `Esc` | Close an open modal, popover, or menu where supported; cancel an AI edit animation; exit slide show |

## Unified Canvas Zoom

Zoom applies only to the active tab’s canvas; application chrome never scales. Range: 50%–200% in 10% steps.

| Shortcut | Action |
| :--- | :--- |
| `Ctrl/Cmd + =` or `Ctrl/Cmd + +` (also Numpad `+`) | Zoom in by 10% |
| `Ctrl/Cmd + -` (also Numpad `-`) | Zoom out by 10% |
| `Ctrl/Cmd + 0` | Reset zoom to 100% |
| `Ctrl/Cmd + mouse wheel` | Zoom the active canvas in/out |

Each tab remembers its own zoom level.

## Omnis Docs

Applies to document files (DOCX/HTML) and editable text workspaces. Some shortcuts depend on **Edit** mode.

| Shortcut | Action |
| :--- | :--- |
| `Ctrl/Cmd + F` | Find in the document |
| `Ctrl/Cmd + H` | Find and replace (edit mode) |
| `Ctrl/Cmd + A` | Select all document content (edit mode) |
| `Ctrl/Cmd + K` | Insert a hyperlink (edit mode) |
| `Ctrl/Cmd + Enter` | Insert a manual page break (edit mode) |
| `Enter` in find/replace fields | Find next match / replace current match |
| `Esc` in find/replace fields | Close the find/replace bar |
| `Ctrl/Cmd + Z` / `Ctrl/Cmd + Y` | Undo / redo via native editor history where supported; the top toolbar also provides per-tab Undo/Redo history |

## Omnis Slides (Editor & Slideshow)

### Slides editor

Select an element on the slide first.

| Shortcut | Action |
| :--- | :--- |
| `Delete` / `Backspace` | Delete the selected element |
| `Enter` | Edit the selected element’s text (not available for images) |
| `Ctrl/Cmd + D` | Duplicate the selected element |
| `Arrow keys` | Nudge the selected element by 1 px |
| `Shift + Arrow keys` | Nudge the selected element by 10 px |
| `Esc` | Close the context menu; when editing text, exit text editing; otherwise deselect the element |

### Slideshow

| Shortcut | Action |
| :--- | :--- |
| `F5` | Start the slide show from the active presentation |
| `Esc` | Exit the slide show |
| `ArrowRight` / `Space` / `PageDown` | Next slide |
| `ArrowLeft` / `PageUp` | Previous slide |

## Omnis Arithmos

Applies to XLSX/XLS/CSV spreadsheets. Cell navigation shortcuts apply when the grid has focus.

| Shortcut | Action |
| :--- | :--- |
| `Arrow keys` | Move the active cell |
| `Shift + Arrow keys` | Extend the selection |
| `Tab` / `Shift + Tab` | Move right / left |
| `Enter` / `Shift + Enter` | Move down / up |
| `F2` | Edit the active cell (when editing is enabled) |
| Start typing a printable character | Begin editing the active cell with that character |
| `Delete` / `Backspace` | Clear the contents of the selected cell(s) |
| `Ctrl/Cmd + C` | Copy |
| `Ctrl/Cmd + X` | Cut |
| `Ctrl/Cmd + V` | Paste |
| `Ctrl/Cmd + A` | Select the entire sheet |
| `Shift + Space` | Select the current row |
| `Ctrl/Cmd + Space` | Select the current column |
| `Ctrl/Cmd + F` | Find |
| `Ctrl/Cmd + H` | Replace |
| `Ctrl/Cmd + K` | Insert link |
| `Ctrl/Cmd + Z` / `Ctrl/Cmd + Y` | Undo / redo |
| `Ctrl/Cmd + D` | Fill down |
| `Ctrl/Cmd + E` | Flash Fill |
| ``Ctrl/Cmd + ` `` | Show Formulas |
| `F9` | Calculate Now (recalculate formulas when calculation is Manual) |
| `Shift + F9` | Calculate Sheet |
| `F7` | Spelling |
| `Shift + F7` | Thesaurus |
| `Alt + F8` | Macros |
| `Esc` | Cancel cell editing |

### While editing a cell

| Shortcut | Action |
| :--- | :--- |
| `Enter` | Commit and move down |
| `Shift + Enter` | Commit and move up |
| `Tab` | Commit and move right |
| `Shift + Tab` | Commit and move left |
| `Esc` | Cancel the edit |

### Related

- [User Guide](USER_GUIDE.md)
