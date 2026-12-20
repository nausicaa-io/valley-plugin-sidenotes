# SideNotes

## Notes beside any file

Write notes beside a Markdown note, a PDF, a recording or a web page without changing the file, anchored to the line, passage, page or second they are about.

![A design brief with its SideNotes in the right sidebar: notes on headings, lines and passages, with tags, flags and a checklist](gallery/dark/notes.png)

## Notes beside the source

Open **SideNotes** in the right sidebar and choose **Create sidenote** to add a note for the place you are looking at. Each card shows its anchor, such as **Line 13**, the passage it refers to, **Page 2** or `1:42`, and clicking the anchor takes you back there. Notes are written in Markdown, so they can hold task lists, links and times, and they never change the file itself.

When you rename or move a file, its notes go with it, and notes on a Markdown line move along when lines above are added or removed. **Sort notes by** orders them by position in the file, by creation or by last change.

## Only what is on screen

![A field study PDF on page 2 with Aware mode on: the panel shows only the three notes anchored to passages on that page](gallery/dark/pdf.png)

Turn on **Aware mode** and the panel shows only the notes for the PDF page or the Markdown lines in view. In a PDF, select text and choose **Create SideNote from selection** to anchor a note to that passage.

## Notes on recordings

![A usability session recording paused at 1:43 with its time-stamped SideNotes listed beside it](gallery/dark/video.png)

Anchor a note on an audio or video file to a moment: **Now** takes the current playback time. With **Aware mode** on, the panel follows playback and shows the notes within 10 seconds of the current time.

## Flag what matters

![Flagged SideNotes from a recording, a PDF and two notes collected in the left sidebar, each with its source file](gallery/dark/flagged.png)

**Flag** a note and it appears in the left sidebar together with the flagged notes of every other file, each labelled with its file. Switch to all notes, narrow the list by file type with **SideNotes filter**, or search with **Filter flagged notes… (#tag)**.

## SideNotes in a note

![A review note with two sidenotes code blocks: the flagged notes of a PDF and its notes tagged wayfinding, each with its page](gallery/dark/codeblock.png)

A `sidenotes` code block lists the notes of the current file or another one inside any note, filtered by flag or tag. Clicking a row opens the note in the SideNotes panel.

## How it fits

- **Your files stay untouched.** Notes, tags and their path history are saved in the realm's plugin data, not in the files they belong to.
- **Any file in the realm.** Markdown and text files, PDFs, audio and video get anchors; every other file type, from images to spreadsheets, takes whole-file notes.
- **Web pages.** With the Surfing plugin, notes attach to the page you are on, and the address bar's note button turns a text selection into the note's anchor.
- **Search and automation.** SideNotes appear in Valley search, and the Workflow plugin can list, open, create, edit and delete them.

## Settings

Settings → SideNotes:

| Setting | What it does | Default |
| --- | --- | --- |
| **Aware time range (seconds)** | How far from the current playback time a note on audio or video may be to show in **Aware mode**. | 10 |
| **Filter types** | The file extensions offered first in the left sidebar's **SideNotes filter**. | `.md .mp3 .mp4 .pdf` |

## Commands and shortcuts

| Command | Shortcut | What it does |
| --- | --- | --- |
| **Create SideNote from selection** | ⌘⇧H (Ctrl+Shift+H) | Starts a note anchored to the text selected in a PDF. |

The Valley CLI also runs **SideNotes: List annotations**, **SideNotes: Get annotation**, **SideNotes: Open annotation**, **SideNotes: Create annotation**, **SideNotes: Edit annotation** and **SideNotes: Delete annotation**.

## SideNotes code block

````markdown
```sidenotes
file: Research/Wayfinding field study.pdf
flagged: true
```
````

Without `file:` the block lists the notes of the note it is in; `url:` lists a web page's notes, `tag: #name` filters by tag and `limit:` sets the number of rows (20 by default, at most 100).

## Troubleshooting

- **"Could not load SideNotes. Try again."** Choose **Retry**; the notes already shown stay in place.
- **A note's anchor is marked as an issue.** The line, passage or page it points to has changed; **Show only notes with anchor issues** lists them so you can edit their anchors.

[repository]: https://github.com/nausicaa-io/valley-plugin-sidenotes
