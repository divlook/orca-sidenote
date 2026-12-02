# Usage

Open **Note** in Orca's right sidebar. Each host and folder has an ordered collection of Markdown notes. The **Add note** icon in the heading and the button after the last card append a blank, expanded note in editing mode and focus its body. Cards grow with their content; only the outer list scrolls vertically. Long code blocks in reading mode can scroll horizontally.

Use **Minimize all notes** and **Expand all notes** beside the heading's Add note button to change displayed cards, including temporarily displayed nonmatching cards. These controls preserve each card's reading or editing mode, note content, order, cursor, and undo history.

Each card has a drag grip, a label picker, and three other actions: **Read note / Edit note**, **Minimize note / Expand note**, and **Delete note**. Drag the toolbar outside the action buttons to a blue insertion line to reorder cards, or click the grip and press **Option+Up/Down**. Tab skips the grip and reaches the action buttons. Order saves for the current host and path.

Select **+ Label** or the current label on a card to [assign, replace, or clear its label](LABELS.md#card-presentation-and-selection).

Use the filter below the heading to [show notes with selected labels or no label](FILTERING.md#filter-controls-and-empty-state).

When focus leaves a card whose content is empty or only whitespace, the card is deleted without a confirmation dialog. Existing empty cards are not swept on load. Moving focus within a card, dragging, readiness changes, and switching worktrees do not trigger this deletion. If queued typing makes the note nonempty, it is retained.

Minimized cards show a single-line plain-text summary of the first nonempty top-level Markdown block. Paragraphs, lists, and code blocks use the whole block, with whitespace normalized for display. Nonempty notes have a literal `...` suffix; empty notes show **Empty note**. The summary affects display only; the original body stays intact. Every toolbar action remains available while minimized. Click the summary or choose **Edit note** to expand the card and focus its editor. Use the inward-pointing chevrons to minimize a card, or the outward-pointing chevrons to expand it without changing its reading or editing mode. Each note keeps its own selection, cursor, and undo history while you switch modes, minimize, reorder, or visit another worktree.

Use reading mode to read formatted Markdown and toggle task checkboxes with a click or Space. Single line breaks in paragraphs and list items remain visible; blank lines still separate blocks. Changes save normally and can be undone in that note's editor. Raw HTML checkboxes stay read-only. Images do not load. Long cards keep their toolbar visible while you scroll.

In reading mode, open HTTP and HTTPS links in your default browser, a new Orca browser tab, or a destination chosen each time. In note settings, **Open web links in** offers **Default browser** (the default), **Orca browser**, and **Ask every time**. `mailto:` links open externally. Relative file links resolve from the local worktree root; absolute paths and `file://` links within it open in Orca's editor. SideNote rejects links outside the worktree, unsupported protocols, and links from an ambiguous, stale, or wrong-host scope.

Before opening a local file, SideNote resolves its canonical path and checks that it is inside the worktree. Orca's editor API does not guard against a concurrent filesystem change between that check and opening the file.

Opening files requires the `workspace:write` permission. Review and approve the requested access when Orca asks. Approval does not open a link automatically.

The subtitle shows the current project and worktree. During **Switching…**, editing stays disabled until the new collection is ready. An ambiguous or unavailable location blocks editing. A confirmed development installation shows a **DEV** badge.

If SideNote confirms a remote worktree is focused, the subtitle shows **Remote worktree not supported**. Switch to a local worktree to use SideNote. **No active worktree** means SideNote confirmed that nothing is focused; **Location unavailable** means SideNote could not confirm the location. You cannot start label changes, note transfers, or bulk deletion until SideNote confirms the local store.

## Code blocks

Reading mode displays fenced code as escaped plain text, regardless of the language name:

````markdown
```typescript
const message: string = 'Hello'
console.log(message)
```
````

Code blocks preserve whitespace without syntax highlighting. Mermaid fences display their source as ordinary code. Viewing a note does not change its Markdown text.

## Note settings

**Confirm before deleting a note** defaults to On. A card's trash icon opens **Delete this note?** with **Cancel** and **Delete**. Deleting permanently removes only that note and its unsaved draft. The card leaves smoothly unless reduced motion is enabled. Changing worktrees dismisses the confirmation without deleting anything.

Turn confirmation Off to make future trash clicks delete immediately and irreversibly. Changing the setting itself deletes nothing, and you can turn it back on at any time. It does not affect the separate **Delete all notes…** action.

**Show Source line numbers** controls the gutter for all notes and defaults to On. **Default note mode** defaults to Editing. Choose Reading to open existing notes in reading mode and return edited notes to reading mode when focus leaves the card; new notes start in editing mode. Settings apply and save automatically. If saving a setting fails, its last successful value applies; change the control again to retry. Unreadable deletion confirmation, line-number, or default-mode preferences block editing until explicitly replaced. An unreadable web-link preference blocks web links, not editing.

The note mode, web-link destination, and label color dropdowns support arrow keys, Home, End, Enter, and Space. Escape closes an open dropdown before closing settings.

Open **Note Settings → Labels** to [manage the shared catalog](LABELS.md#catalog-management). Before deleting or resetting labels, read the warnings there.

There is no plugin character limit or character counter. Host storage quotas still apply, and writes can fail.

## Editing and shortcuts

On macOS, **Cmd+Option+Up/Down** adds a cursor above or below. Typing edits all cursors. Select the keyboard icon beside **Note** for the shortcut list. Press **Esc** or select **Close** to dismiss it.

In editing mode, typing `(`, `[`, `{`, `"`, `'`, or a backtick wraps selected text with the matching delimiters and keeps the text selected. An empty cursor inserts only the typed character, without auto-closing. Asterisks and underscores are not intercepted for wrapping.

Use **Cmd+B** for bold, **Cmd+I** for italic, and **Cmd+Shift+X** for strikethrough. These insert Markdown delimiters rather than toggling existing formatting. **Cmd+K** creates a Markdown link: selected text becomes the escaped label and the cursor moves to the empty destination; with no selection, the cursor moves inside the empty label.

Pasting a single HTTP or HTTPS URL over selected ordinary single-line text with the keyboard creates a Markdown link. Empty cursors and linewise paste insert the URL as plain text; selections in code, existing links, images, or autolinks are not converted.

Enter continues unordered lists, increments ordered lists, and creates unchecked tasks. Indentation is preserved. Enter on an empty item exits that list level. Ordered markers use at most nine digits and repeat the maximum number when reached. Quoted lists, literal code or HTML, selections, and mixed list/non-list cursor groups retain normal Enter behavior. Other pasted Markdown is not rewritten.

Right-click the editor for the custom **Cut** and **Copy** actions, which are enabled when eligible, **Change All Occurrences**, and **Select All**, which selects the whole current note. **Paste** is disabled. Paste with **Cmd+V** on macOS or **Ctrl+V** on Windows and Linux. The info icon beside **Paste** provides these instructions on hover and keyboard focus and to screen readers. Press **Escape** to dismiss the explanation. Use **Cmd+F2** (**Ctrl+F2** on Windows and Linux) for **Change All Occurrences**. In reading mode, the custom context menu offers only **Copy Markdown**, which copies the entire Markdown source regardless of any text selection. The editor preserves original Markdown, including mixed line separators.

Note changes save automatically without saving or success labels. If saving fails, an error and **Retry save** appear. See [Save notes](DATA.md#save-notes) before closing with unsaved changes.

## Your notes

See [Notes and data](DATA.md) for where notes live, what happens when you move or remove a worktree, and how older notes are loaded. Notes do not sync or back up automatically. [Back up your notes](DATA.md#back-up-notes) to a separate file. Before using **Delete all notes…**, read the [bulk deletion warnings](DATA.md#delete-all-notes).
