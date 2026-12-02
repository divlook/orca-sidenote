# Note filtering

See [Note labels](LABELS.md) for label behavior, the [Glossary](../GLOSSARY.md) for terminology, [Architecture](ARCHITECTURE.md) for runtime contracts, and [Data](DATA.md) for storage and transfer behavior.

## Purpose and boundaries

A label filter changes which cards are displayed, not which notes belong to the collection. Users can select multiple catalog labels and **No label**. A note matches any selected label, or **No label** if it is unlabeled. With no selections, all notes are shown. The initial filter is **All notes**.

The filter is saved separately for each exact host and project or worktree path. Backups exclude it, and changing it leaves note data and archive records unchanged.

Notes retain their manual collection order. Automatic sorting and creation or modification timestamps are not supported.

## Filter controls and empty state

The filter row below the heading contains a dropdown with multi-select rows for catalog labels and **No label**. It also shows the selection summary, **Clear**, and a displayed/total count. The menu stays open for multiple selections. The count includes temporarily displayed nonmatching cards. Clearing the filter shows the full collection in manual order.

When a nonempty collection has no displayed cards, a filtered-empty message offers a clear-filter action. **Add note** remains available. This state is distinct from an empty collection.

## Focus, new notes, and pending cards

If a focused note stops matching after its label changes, its card stays visible until focus leaves. Dragging does not end this temporary display.

New notes are always unlabeled. A new note remains displayed while it is focused or being edited, even when it does not match the filter; apply the filter when the card is exited. The existing empty-note pruning behavior remains in effect on an ordinary exit.

An explicit filter change takes effect immediately, including when it hides the active card. Using the filter alone does not prune an empty note. Hidden cards retain content, failed drafts, editor history, mode, and minimization.

A temporarily displayed nonmatching card shows **Filter pending**. In narrow panels, only the icon appears; its tooltip and accessible description explain that the card will hide when focus leaves.

## Reordering and bulk controls

Drag or use **Option+Up/Down** to reorder displayed cards, including temporarily displayed nonmatching cards. The moved cards fill the same set of slots in the full sequence; hidden notes stay in their positions.

For example, if the full sequence is `A, X, B, Y`, only `A` and `B` are displayed, and `B` is moved before `A`, the resulting full sequence is `B, X, A, Y`.

**Minimize all notes** and **Expand all notes** affect displayed cards only, including temporarily displayed unmatched cards. Filtering does not change the existing scopes of backup, restore, global deletion, or catalog operations.

## Catalog changes

Deleting a selected label removes its selection and keeps any **No label** selection. If no selections remain, all notes appear. Resetting the catalog removes selections for deleted labels. Selections never switch to newly created labels, even when the names match.

## Storage and integration constraints

If SideNote cannot read or save the filter preference, it shows an error. Select **Retry filter** to try again. See [Formats and limits](DATA.md#formats-and-limits) for the preference format and [Architecture](ARCHITECTURE.md) for how the filter is loaded and reconciled with catalog changes.

## Verification

See [Verification](VERIFICATION.md) for the verification workflow. Filter matching, persistence, failures, and displayed-slot reordering are covered in [note-filter.test.ts](../src/notes/note-filter.test.ts). Focus, pending indicators, and card state also require panel checks.
