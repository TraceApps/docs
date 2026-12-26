# Notes, checklists, and labels

How notes are stored and behave, for when the [feature tour](features.md) isn't enough detail.

## Text notes

The body is stored as Markdown in `notes.body_md`. The editor is [TipTap](https://tiptap.dev/) with its Markdown extension, so what you see as bold, lists, headings, quotes, and code is saved as `**bold**`, `- item`, `# Heading`, `> quote`, and backticks. A single line break inside a paragraph is saved as a Markdown hard break (two trailing spaces), so notes pasted from plain text keep their lines. Tables are saved as Markdown tables (GitHub's `| a | b |` form), a `|` in a cell as `\|` and a line break in a cell as `<br>`; the editor keeps each cell to one paragraph and the first row as the header, because that's all a Markdown table can hold.

Titles are separate from the body and optional. An untitled note shows its first lines on the card.

## Checklists

Each checklist item is its own row with a stable id (a UUID generated on the device that created it), its text, checked state, and position. Items are never replaced as a whole list: adding, editing, checking, reordering, or deleting touches only that item, and a delete leaves a tombstone. That's what lets two phones edit the same list offline and still merge cleanly (see [How sync works](../mobile/sync.md)).

Switching a checklist to text writes one line per item, with checked items wrapped in `~~strikethrough~~`, separated by blank lines. Switching text to a checklist turns each non-empty line into an item, strips bullets and numbering, and treats `- [x]` tasks and struck-through lines as checked.

Checked items collect under a bar that counts them, which also carries **Uncheck All** and **Delete Checked**: a shopping list is the same list next week, so putting the whole thing back, or clearing out what is done, is one tap rather than one per item. Each offers a single undo that puts back exactly what went, deleted items returning where they were and still ticked. Both send the same writes a single tick or delete sends, one per item, so they work with no connection and merge the same way. Unchecking never moves a repeating item on; only ticking one off does that. Uncheck All is on the [watch](wear.md) too, under the list of what is done; deleting stays on the phone and the web, where an undo is easy to reach.

**Paste a list** and each line becomes its own item, without its bullet or number, and `- [x]` and struck-through lines come in checked. It works in any item and in the **List item** row at the bottom, for up to 500 lines, and one undo takes the whole paste back out.

**Sort A to Z**, in **More Options** (the three dots), puts the whole list in alphabetical order, with numbers by value (2 before 10) and empty items last. Checked items are sorted too, so one you uncheck later is already in its place. Undo puts the earlier order back. Both work offline, and neither is offered on a list you can't edit.

When every item on a checklist is checked, the `checklist.completed` [webhook](webhooks.md) fires.

## Due dates and Tasks {#due}

A checklist item can have a due date: a calendar day, stored as `due_date` on the item and synced with it, so there's no time zone to get wrong. It can also repeat (`due_repeat`: daily, weekdays, weekly, monthly, or yearly); ticking a repeating item moves its date to the next occurrence after today and leaves it unchecked, on the server and on the device alike, so every client and Trace get the same result. When an item is ticked is kept too (`checked_at`), for the Completed section in Tasks. See [Tasks](features.md#tasks). Set it from the item's calendar button in the editor or from the Tasks view. The Tasks view lists unchecked items that have a due date plus every unchecked item on checklists set to Show in Tasks (your own and ones shared with you), grouped by due date or by list; checking one there checks it in its note. Show in Tasks is stored as `notes.in_tasks` for a note's owner and on the membership for someone it's shared with, so each person chooses for themselves; a checklist named Tasks starts out shown. Trace and MCP see an item's due date in `get_note`, list tasks with `list_tasks` (`all_checklists` for every open item), turn Show in Tasks on or off with `show_in_tasks` on `create_note` and `update_note`, and set dates and repeats with `set_due_date` (`repeat`: daily, weekdays, weekly, monthly, yearly, or none) or the `due` argument of `add_checklist_items`. Ticking a repeating item with `check_checklist_item` reports the `next_due` date instead of marking it done.

**Tasks Due** (in Settings, Notifications, off by default) sends one notification a day at the time you pick (9:00 by default) listing items due today and overdue, and opens the Tasks view when tapped. It uses the same delivery as reminders: on Android the phone schedules it, in a browser it fires while NoteTrace is open, and with a push service the server sends it once per day in your time zone (catching up until 20:00 if the server was down at that time). Nothing is sent on a day with nothing due.

## Links between notes {#links}

Type `[[` in a text note to pick another note by title, or type the whole `[[Note title]]`; it becomes a link chip. Tap the chip to open that note. If no note has that title yet, NoteTrace offers to create it. In the Markdown body the link is plain `[[Note title]]`, the same syntax Obsidian and other Markdown apps use, so it survives export and import.

A note that other notes link to shows a **Linked From** section at the bottom of the editor, listing those notes. Titles match ignoring case.

When you rename a note, links to it in your own notes update to the new title once you close the editor, so a half-typed title never touches your links. Links in notes that other people own and share with you aren't changed, and nothing is rewritten when another note already has the old or the new title, since those links could belong to it.

## Images, voice notes, and files {#attachments}

Images are stored per note in `note_attachments`, each with a stable id, like checklist items, so adding or removing an image on one device merges with changes elsewhere. The file itself is uploaded to the server's uploads folder first (scaled down in the browser when it's a large photo); a note links to files on its own server only. In Android local mode photos are saved on the phone and uploaded by the first sync after you connect. A note holds up to 50 images.

Voice notes are audio attachments in the same table, with their length (`duration_ms`), a waveform of 64 bar heights (`waveform`), and, once transcribed, the transcript's timestamped lines (`segments`, seconds from the start). A transcript of a voice note, or the text [Trace read from an image](trace.md#image-text), is saved on that attachment as `extracted_text` and included in search. All of it syncs with the attachment. Audio a browser can't play (Google Keep's 3GP and AMR) is converted to M4A by the server's built-in ffmpeg on upload. Uploads are stored under a file extension the server picks from the file's type, and served with headers that stop a browser treating one as a page. See [Voice notes](voice-notes.md).

A drawing is an image attachment whose `drawing` column keeps its strokes as JSON: the sheet (`paper` or `dark`, and a grid), and each stroke's tool, color, size, and points (with stylus pressure). The PNG in `url` is what every screen, export, and search sees; the strokes are only sent when the drawing is opened for editing (`GET /api/notes/:id/attachments/:uuid/drawing`), so a note list stays light, and they sync with the attachment. The server checks a drawing's shape before storing it and caps it at 5,000 strokes and 4 MB. Editing replaces the picture and the strokes together.

Any other file (a PDF, a document, an archive, a video) is an attachment in the same table too, with the name it was added under (`name`, folders stripped), its size (`size_bytes`), and, for a PDF, a picture of its first page (`preview_url`, a JPEG uploaded alongside it). A PDF's text and a text file's contents are read on the device when the file is added and saved as `extracted_text`, so search finds them. The server keeps a document's own extension when it's a known, harmless kind (`.pdf`, `.docx`, `.zip`, and so on) and stores anything else, including HTML and SVG, as `.bin`. Only pictures, audio, and video are served to display in place; every other file is served as a download (`Content-Disposition: attachment`), and NoteTrace shows PDFs and text itself, from the file's bytes, with PDF.js (scripting off). A file's picture that's still on an Android phone in local mode waits for the next upload pass, and the file itself syncs without it. See [Files](features.md#files).

## Pin, archive, trash

- **Pin** keeps a note in the pinned section. Archiving or trashing a note unpins it.
- **Archive** moves a note out of the grid and into the Archive view, where it can still be searched.
- **Trash** keeps a note for 30 days. A server task checks every 15 minutes and permanently deletes notes trashed longer than that; in Android local mode the app does the same when it opens. Permanent deletes sync to every device.

## Labels

Labels belong to the account that made them and have an optional color and icon. Tap the dot beside a label there to pick its color and one of 48 icons; the icon replaces the dot in the sidebar, the icon rail, and the label picker, and syncs with the label. Label names are unique per account, ignoring case. Deleting a label removes it from its notes but doesn't delete the notes.

On a [shared note](sharing.md), labels are personal: each person sees only the labels they added.

A slash in a name nests a label: `Home/Garage` and `Home/Kitchen` show under `Home` in the sidebar and in the label picker, each group folds, and opening `Home` shows notes from `Home` and every label under it. Nesting is only in the name, so it survives export, import, and sync unchanged.

To keep a label's notes off the Notes page, tap the eye beside it in **Edit Labels** (**Hide from Notes**). It covers pinned notes and the labels nested under it, and it follows you to every device. A note with several labels is hidden if any one of them is. Hidden notes still show under their label, in search, and in Reminders and Tasks; the Android notes widget leaves them out too. A line on the Notes page says how many are hidden, and tapping it shows them until you leave the page.

**Settings, Notes, Label Order** sets how labels are listed in the sidebar, the icon rail, the label picker, and search filters, on every device:

- **A to Z** (the default): new labels fall into place.
- **Most Used:** the labels with the most notes first. A parent counts the notes of the labels nested under it.
- **Custom:** your own order. Drag the handles in **Edit Labels** to set it. Nested labels always stay with their parent, so dragging a parent moves its group.

## Order and density {#order}

Notes are newest edit first until you drag one; then Notes, Shared with Me, and label views use **Your Order**, saved as a setting so every device shows the same arrangement. Reordering doesn't change a note's edited time or add to its version history. New notes appear at the top. **Settings, Appearance, Note Order** switches between the two.

**Card Density** in the same place makes cards compact: smaller text, fewer checklist lines, and link previews without their image.

## Link previews {#link-previews}

When a note contains a link, the card shows a preview of the first one: the page title, its image, and the site. Your NoteTrace server fetches the page (not your browser or phone), through the same address checks webhooks use, and keeps the result for a week. Links to private or loopback addresses get no preview unless the server has `ALLOW_PRIVATE_LINK_PREVIEWS=1`, the same for every account: previews load on their own for links other people put in shared notes. Turn previews off in **Settings, Appearance, Link Previews**. They need a server, so Android local mode doesn't show them.

## Colors

Notes can be one of sixteen colors (ember, clay, amber, sand, lime, moss, sage, mint, sky, tide, indigo, plum, orchid, rose, bark, slate) or the default. Each color has a dark and a light variant, so a colored card stays readable in either theme.

## Search

**Ctrl+K** (**Cmd+K**) focuses search from anywhere in the app. Search uses SQLite FTS5 over titles, bodies, checklist item text, voice note transcripts, and text read from images, kept current by database triggers. Each word you type matches as a prefix, and all words must match. Results are limited to the view you search from (Notes, Archive, Trash, or a label).

## Timeline view {#timeline}

**Timeline** in **View Options** (in the page header) switches the notes to a timeline: one column of notes grouped by the day each was last edited (Today, Yesterday, the weekday for the past week, then dates). Pinned notes stay at the top. The choice is remembered on each device and applies to Notes, Archive, Trash, and labels.

## Version history

Snapshots are stored on the server in `note_versions`:

| Reason | When |
|---|---|
| Edit | The first change after 10 minutes without a snapshot, so one editing session is one restore point |
| Restore | Before restoring an older version, and before switching between text and checklist |
| Conflict | When a device pushes an edit older than the server's copy; the older edit is saved here instead of being lost. From 1.2.0, only when the note's title or text was changed in both places: changes to different parts of a note are both kept (see [How sync works](../mobile/sync.md#two-edits-of-the-same-thing-the-newer-edit-of-each-field)) |

The newest 50 snapshots per note are kept. Android local mode keeps its own history on the device.

## Related

- [Reminders](reminders.md)
- [Sharing](sharing.md)
- [How sync works](../mobile/sync.md)
