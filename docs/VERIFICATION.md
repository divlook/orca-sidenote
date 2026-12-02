# Verification

Run tests and checks only for code you trust. Orca can execute them locally without a sandbox. Do not change real user notes, settings, or storage to test failures. Use isolated in-memory storage and dedicated test notes. Confirm deletion only in an isolated store.

## Runtime, configuration, and dependencies

Choose the smallest check or scenario that exercises the changed behavior and affected contracts. Expand coverage for a failure, a shared-contract impact, an explicit request, or a release requirement. Reuse existing coverage; add a test for an uncovered, plausible user-visible failure. Stop when the scoped checks pass, and report any unavailable checks.

Run selected commands from the repository root:

```sh
npm run typecheck
npm test
npm run build
/Applications/Orca.app/Contents/Resources/bin/orca plugin check . --json
/Applications/Orca.app/Contents/Resources/bin/orca plugin validate . --json
```

These commands check types, portable behavior, generated assets, and plugin validity. `validate` is offline and does not run plugin code. `plugin check` does not render this HTML panel. Test the relevant behavior in Orca too. Record Orca and Node versions, results, and checks you did not perform.

Pull request CI runs `npm ci`, `npm run build`, and `npm test` on Ubuntu with Node.js 22. Portable tests cover the TypeScript models, Source editor, and release tooling. CI does not run Orca-dependent typechecking or plugin checks, or render the panel. The release workflow builds assets for the version PR.

For a focused run, use `npm run test:model`, `npm run test:editor`, or `npm run test:release`. Release tests use temporary Git repositories and isolated GitHub API fixtures. They do not contact GitHub or require Orca.

For documentation-only changes, check affected links and headings; check changed commands against current scripts or installed CLI help. Record those checks instead of running builds or behavior tests.

## Installation and activation under team policy

If the change affects installation, access approval, or activation, use the supported path relevant to the change in an environment that permits it. Use a trusted [distribution](RELEASE.md#prepare-a-distribution) or [development folder](DEVELOPMENT.md#load-the-development-folder), as appropriate. Review the requested access and grant it through Orca's normal approval flow if you approve. Open **Note** and confirm you can edit and save a test note. Check the **DEV** badge only for a development installation.

Record the path and observed outcome. If team policy prevents the check, report it as **Not run** and record the reason. Do not bypass the policy.

## Manual behavior

Use test notes and an approved disposable panel where native dialogs must be exercised. Use an isolated in-memory host for hostile inputs and injected storage failures.

### Manage note cards

- **SideNote restart:** In an approved local installation, save a test note in a local test worktree and restart SideNote. Without restarting Orca, reopen **Note** in the same worktree and confirm it shows the saved text. Make a small edit, then reopen **Note** to confirm the edit persisted.
- Add from the heading icon and bottom button. Each must append an expanded editable blank card, scroll to it, and focus its body even while storage is slow. Empty locations must not create a card automatically. Check that cards grow independently and use the available width, the list has one vertical scrollbar, wide Preview code scrolls horizontally, and card toolbars stay visible while scrolling. Check the list scrollbar in light and dark themes, including hover, wheel and keyboard scrolling.
- Mix reading and editing cards, minimize them, change mode while minimized, expand, reorder with grip drag and keyboard, and switch worktrees. Check stable note IDs, persisted order, cursor, selection, undo and content isolation. Check first-block summaries for multiline paragraphs, lists/tasks, headings, fenced code with language labels, leading empty blocks, and empty notes. Nonempty summaries must have a literal `...` suffix, including short summaries. The original body must stay unchanged.
- Exercise label filter OR selections, **No label**, clear, counts, filtered-empty state, scoped persistence and failure retry. Check temporary unmatched cards, empty-card pruning exceptions, hidden editor state, visible-slot pointer and keyboard reordering, and displayed-only bulk controls. Delete and reset selected labels in an isolated store. Check that stale selections do not bind to new IDs.

### Verify worktree focus

- **Focus compatibility:** For changes affecting focus or Orca compatibility, test on Orca v1.4.267, the [manifest](../orca-plugin.json) minimum. Run the snapshot query in [Troubleshooting](MAINTENANCE.md#troubleshooting). Inspect actual rows for absent `hostId` versus explicit `null`. Compare `truncated`, `totalCount`, and the number of returned rows to determine whether the list is complete. Repeat with a paired environment or a larger catalog if available. If `readSnapshot` rejects a row, record its type and position or a scrubbed ID. Omit private paths and host details.
- Trigger repeated worktree-change notifications without changing the host or path. During delayed checks, keep the cards and location label visible but disable editing and note actions. Confirm that a same-scope result retains card DOM, filter presentation, reading/minimized modes, selection, scroll, and undo, and that only the latest result can unlock the panel. Switch cards only after confirming a different host or path. Missing, failed, ambiguous, or truncated focus must hide the previous scope, disable editing, and show **Location unavailable** when focus cannot be verified.
- With both local and paired remote worktrees reporting active, focus the remote worktree. Check **Remote worktree not supported**, with no editing, focus verification error, or local notes shown. A paired server that reports an omitted host from its own pairings should still be recognized.
- While focus is pending, remote, or unverifiable, check that label management, backup/restore, and bulk deletion cannot start. Confirm local data actions work with a confirmed local worktree or confirmed idle focus with no hosts paired; an ambiguous null focus with paired hosts must keep those actions disabled. Start a local transfer, switch to a remote worktree, and check that backup still targets the local store while copying to the remote workspace is blocked.

### Edit and read Markdown

- Check Enter continuation and exit for nested unordered, ordered, and task lists, literal fenced code, multiple cursors, and multiline paste.
- When touching input limits, verify text beyond the former cap is not truncated. Check that autosave failures retain the full draft and offer retry without normal pending/success labels.
- Toggle renderer-created tasks by click and Space. Check undo, focus, exact markers, save retry, duplicate tasks, CRLF/Unicode, stale events, and read-only transitions. Raw HTML inputs stay disabled. Check alignment in tight, loose, nested, ordered, quoted, and wrapped lists at narrow widths, including Chinese and Korean text.
- Check inline code, nested lists, and light, dark, and same-scheme theme changes. Single LF and CRLF breaks in paragraphs and list continuations must render as line breaks while blank lines separate paragraphs. Known, aliased, unknown, and missing code languages must all retain escaped Preview text and whitespace without syntax highlighting. Mermaid fences remain ordinary code. Check Source Markdown highlighting. Check sanitization of raw HTML, JavaScript links, and images. Viewing must not write storage.
- Check all Source help shortcuts, including Change All Occurrences by Cmd/Ctrl+F2, Find/Replace controls and Find-first Escape. Check keyboard Cut/Copy/Paste with the OS clipboard in an approved disposable Orca panel, and record that native check separately. Check whole-line copy/paste, multiple cursors, exact mixed separators, internal/external drag, denied clipboard access and readiness changes.
- In the editing context menu, check that Cut and Copy are enabled when eligible, Change All Occurrences is available, and Paste is disabled. Select All must select only the current note without changing content or adding an undo step; existing content undo must still work. In reading mode, the menu must offer only Copy Markdown and copy the whole underlying raw Markdown with or without a selection.
- In both context menus, check that long labels wrap without clipping or overflowing a narrow viewport. For the disabled Paste action, hovering or keyboard-focusing its info control must show platform-specific guidance (Cmd+V on macOS, Ctrl+V on Windows/Linux); hovering elsewhere on the row must not. Verify the explanation stays visible at viewport edges without moving the menu, covering its trigger, or interfering with clicks. It must disappear on pointer leave, blur, or Escape as applicable. Verify the accessible description with a screen reader.
- In editing mode, wrap forward and backward selections with `(`, `[`, `{`, `"`, `'`, and backtick. The original text must remain selected. Check empty and mixed empty/nonempty cursors. Empty cursors must insert only the typed character without auto-closing. Check ordinary typing of asterisks and underscores. Exercise undo and mixed line separators.
- Check **Cmd+B**, **Cmd+I**, **Cmd+Shift+X**, and **Cmd+K** with selections and empty cursors. Check inserted Markdown, escaped link labels, cursor placement, repeated shortcuts, multiple selections, undo, and readiness changes.
- Paste a single HTTP or HTTPS URL by keyboard over ordinary single-line text. Check the resulting Markdown link. Check empty cursors, linewise paste, multiline selections, code, existing links, images, autolinks, and non-URL clipboard text. Check multiple selections, undo, mixed line separators, and readiness changes.
- Test Korean, Japanese and Chinese native IME candidates, composing Enter and rapid note switches in an approved disposable Orca panel. Synthetic composition events and isolated browser clipboard fixtures do not verify native IME or OS clipboard behavior. Record the OS, Orca version and untested prerequisites.

### Open links safely

- In an approved disposable panel, check HTTP and HTTPS links with Default browser, Orca, and Ask every time, including cancellation. Orca must open a new browser tab. `mailto:` must open externally. Check persistence, delayed preference writes, failed-write rollback, retry, and unreadable settings. Check access reapproval when upgrading from a version without `workspace:write`. Approval alone must open nothing.
- Use isolated local worktrees and test files. Check that relative links resolve from the worktree root. Contained absolute and `file://` links must open in Orca's editor. Exercise outside paths, unsupported protocols, ambiguous and stale scopes, host changes, wrong-host routes, symlink escapes, and remote file links. Rejected links must show an error and open no destination. Check remote web links and focus changes while an opening action is pending.
- Check link activation by click and Enter. Check focus return after choosing or cancelling the chooser. Rendered links must have no native `href`. Middle-click and context-menu actions must not bypass routing. Check that sanitization removes `file:` URLs from media attributes.

### Change settings and manage stored notes

- Check Note Settings, Keyboard Shortcuts, and the transfer dialog in light, dark, and narrow views. Scroll by wheel and keyboard: only the dialog body should scroll, without horizontal overflow or moving the note list. Headers, footers, and close controls must stay visible, and shortcut instructions and the key legend must scroll with the body. Check Tab wrapping, Escape, and focus return on close. In Note Settings, verify focus return from both Close controls and confirm unsaved label drafts are retained.
- Open **Back up or restore notes…** from **Note Settings**. Check that the header and footer back controls and Escape close only the nested dialog and return focus to **Back up or restore notes…**. Check the back controls have the accessible name **Back to Note Settings**.
- During an in-flight transfer operation, neither back control nor Escape should close the dialog. Check transfer initiation and readiness afterward.
- Check independent line-number and per-note deletion-confirmation controls, reload persistence, delayed writes, failed-write rollback, and retry. Controls remain enabled during normal writes.
- In label settings, check named color dropdowns by pointer and keyboard for new and existing labels. Open preference and label color dropdowns and check that only one menu can be open at a time. Check that the menu stays in the body, can scroll, and closes when the body scrolls. Escape must close the menu before the dialog and return focus to its trigger.
- Preference choices must save automatically. Edit two label rows and confirm their unsaved indicators, enabled **Save changes** controls, and drafts survive saving one row and reordering. Check revert, pending, success, failed save and retry, including focus and caret preservation. Exercise add, delete and reset confirmation in an isolated store.
- In an isolated mount fixture, verify supplied-root scoping and independent dropdown-binding disposal. Dispose during pending preparation or writes, then remount: in-flight work must settle and release its lease without late UI or focus changes, and sibling bindings must remain usable.
- In an isolated store, check default per-note confirmation, cancellation, and deletion of only the captured ID. Check context changes while confirming and recovery from a failed deletion. Check immediate deletion with confirmation Off and re-enabling confirmation. Changing the setting alone must delete nothing. The bulk-delete confirmation must remain separate.
- In an isolated store, test deletion with queued saves, late loads, unloaded targets, partial failure and retry, preserved settings, and cleared editor models and undo.
- In an isolated store, test backup and restore with saved notes, failed and empty drafts, duplicate identities, conflicts, protection cancellation, limits, partial failures, and retry. Check stale selection during a delayed preview. Check native picker and save dialogs separately in an approved disposable panel.

For isolated browser smoke testing, serve the actual `src/panel.html`, `src/panel.css`, and built `dist/panel.js` with an in-memory implementation of the frame host. Exercise the production DOM and CodeMirror through real browser input. Record this separately from an installed-Orca screenshot: the isolated host does not verify Orca bridge permissions, native clipboard, file dialogs, or IME. Never route this fixture to real user storage.

## Record verification results

Include the changed behavior, commands and scenarios exercised, environment, observed results, and remaining checks in the change report. For the restart and focus compatibility checks, record the exact Orca and SideNote versions, observed results, and any scenarios not run.

Distinguish an isolated browser run from an installed-Orca check. Synthetic host bridges do not test Orca permissions, native clipboard, file dialogs, or native IME. Record each native check separately when you perform it.

