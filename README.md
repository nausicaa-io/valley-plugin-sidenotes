<p align="center">
  <img src="gallery/icon.svg" width="80" height="80" alt="">
</p>

<h1 align="center">SideNotes</h1>

<p align="center">
  Write notes beside a Markdown note, a PDF, a recording or a web page without changing the file, anchored to the line, passage, page or second they are about.
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://img.shields.io/badge/Valley-plugin-4163e4" alt="Valley plugin"></a>
  <a href="manifest.json"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fnausicaa-io%2Fvalley-plugin-sidenotes%2Fmain%2Fmanifest.json&query=%24.version&label=version&color=4163e4" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/nausicaa-io/valley-plugin-sidenotes?color=4163e4" alt="License"></a>
</p>

<p align="center">
  <a href="https://github.com/nausicaa-io"><img src="https://github.com/nausicaa-io.png?size=56" width="28" height="28" alt="" align="center"></a>&nbsp;
  A plugin for <a href="https://github.com/valley-app">Valley</a> by <a href="https://github.com/nausicaa-io">nausicaa</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/notes.png">
  <img src="gallery/light/notes.png" alt="A design brief with its SideNotes in the right sidebar: notes on headings, lines and passages, with tags, flags and a checklist">
</picture>

## Notes beside the source

Open **SideNotes** in the right sidebar and choose **Create sidenote** to add a note for the place you are looking at. Each card shows its anchor, such as **Line 13**, the passage it refers to, **Page 2** or `1:42`, and clicking the anchor takes you back there. Notes are written in Markdown, so they can hold task lists, links and times, and they never change the file itself.

When you rename or move a file, its notes go with it, and notes on a Markdown line move along when lines above are added or removed. **Sort notes by** orders them by position in the file, by creation or by last change.

## Only what is on screen

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/pdf.png">
  <img src="gallery/light/pdf.png" alt="A field study PDF on page 2 with Aware mode on: the panel shows only the three notes anchored to passages on that page">
</picture>

Turn on **Aware mode** and the panel shows only the notes for the PDF page or the Markdown lines in view. In a PDF, select text and choose **Create SideNote from selection** to anchor a note to that passage.

## Notes on recordings

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/video.png">
  <img src="gallery/light/video.png" alt="A usability session recording paused at 1:43 with its time-stamped SideNotes listed beside it">
</picture>

Anchor a note on an audio or video file to a moment: **Now** takes the current playback time. With **Aware mode** on, the panel follows playback and shows the notes within 10 seconds of the current time.

## Flag what matters

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/flagged.png">
  <img src="gallery/light/flagged.png" alt="Flagged SideNotes from a recording, a PDF and two notes collected in the left sidebar, each with its source file">
</picture>

**Flag** a note and it appears in the left sidebar together with the flagged notes of every other file, each labelled with its file. Switch to all notes, narrow the list by file type with **SideNotes filter**, or search with **Filter flagged notes… (#tag)**.

## SideNotes in a note

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="gallery/dark/codeblock.png">
  <img src="gallery/light/codeblock.png" alt="A review note with two sidenotes code blocks: the flagged notes of a PDF and its notes tagged wayfinding, each with its page">
</picture>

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

---

## About this repository

SideNotes keeps margin notes anchored to a file, a heading, a line, a PDF selection, a media position or a web page.

This repository owns the plugin's interface, behavior, dependencies, schemas, tests, translations and compiled releases. It uses Valley manifest API 5 and the injected SDK 8.7 (vendored `@valley/plugin-sdk` 8.7.1, `@valley/plugin-tools` 6.1.0) and requires Valley desktop 0.1.0 or later. Notes, tags and path history live in the durable plugin datasets `notes`, `note_tags` and `path_history` in the realm's plugin data; updating the plugin, changing its branch or removing its installation keeps those records and the settings.

SideNotes can attach to any realm file, including code, Office documents, e-books, diagrams, canvas and drawing files, fonts, images and 3D files. These formats use whole-file notes without position or zoom anchors; Markdown and text, PDF, audio/video and web anchors remain available. Whole-file notes sort by Updated by default.

The left sidebar's file-type filter lists the configured extensions first, followed by additional extensions found in saved SideNotes in alphabetical order. **No extension** and **Web** appear when relevant. Discovery stays active when the configured list is empty and never changes the saved list. Long filter lists scroll.

## Installation

SideNotes is installed from its GitHub repository. In Valley, open Settings → **Plugins** → **GitHub**, choose **Add plugin**, paste `https://github.com/nausicaa-io/valley-plugin-sidenotes` into **Repository URL** and choose **Check repository**. Pick a branch under **Branch** (normally `main`) and choose **Install**. The repository includes the compiled plugin, so installation needs neither Git nor npm. Updates and branch changes are applied only when you choose them on the plugin's detail page; **Remove installation** keeps your notes.

## SideNotes for websites

A web tab is a `main_workspace` plugin tab with **no realm file**, so the host's
`activePath` is null while a site is focused. Surfing and SideNotes interact only
through optional versioned contracts; either plugin works normally without the
other.

- **Active Web context.** `Page.tsx` publishes the focused tab's
  `{instanceId,url,title}` through **`web.activeContext@1`** on mount / URL /
  title change; the host clears the owner-attributed state on unload
  (order-safe — a clear only fires if the instance still owns the context). Only the
  active tab per pane mounts, so the published context tracks the focused site.
  SideNotes reads it (`useActiveWebContext`) and, when no file is open, keys its
  notes off the **normalized URL** (exact page; fragment stripped, host lowercased,
  query kept) with the `web-selection` anchor.
- **Selection capture.** The address-bar's note button reads the guest's current
  text selection and lists compatible **`selection.textAction@1`** extensions for
  the Web surface. SideNotes provides one action shared with the PDF selection
  popover, keeps the draft in its own runtime store, and reveals its own panel.
  With no provider the affordance is a harmless no-op.

Clicking a Web note navigates through **`web.navigator@1`**. SideNotes never names
Surfing or reaches into its source, commands or state.

## Surface conventions

- **A `white-space: nowrap` chip in a shrinking flex item needs `overflow: hidden` + `text-overflow: ellipsis`** — shrinking the box does not clip the text, so SideNotes' left-panel anchor pill drew straight over the card buttons beside it while the right panel's identical badge (which had the clip) was fine.
- Flat To-Do and SideNotes sidebar lists keep separators between rows and beneath the final row. SideNotes flagged-note rows are full-bleed: the panel body has no horizontal padding, while the card keeps its content padding so normal separators and hover fills reach both panel edges.
- Files auto-reveal uses the exact same crosshair geometry as SideNotes Aware mode. In the right SideNotes header, sorting precedes Create so Create remains the final action.

## Package

- `manifest.json`: readable English identity, version, and paired `author` / `authorUrl` arrays.
- `config.json`: runtime entry points, permissions, contributions, datasets and the search source.
- `src/`: plugin interface and backend.
- `locales/`: English, German, Spanish, French and Simplified Chinese catalogs.
- `tests/`: package-owned checks using the portable SDK testkit; `tests/showcase/shots.json` describes the gallery pictures.
- `runtime/`: compiled installation artifact.
- `vendor/`: pinned SDK, testkit and build-tool archives for independent development.
- `SHOWCASE.md` and `gallery/`: the showcase shown on the website and in Valley's plugin details, with every picture in a dark and a light version.

Identity translations use `manifest.name` and `manifest.description`, including while disabled; fallback stays within the package's English catalog. Authors and their URLs are paired arrays.

## Development

Use Node 24.19.0 and npm 11.17.0. From this repository, run:

```sh
npm ci
npm run check
```

The package owns its dependencies, tests, localization and vendored SDK, tool and testkit archives; no Valley app checkout is required. `npm run check` validates imports, types and tests and builds `runtime/index.js`. Commit rebuilt runtime files with source changes.

Version 2.1 coalesces changes arriving during a pending note read into a fresh result. Panels retain loaded notes after a failed refresh, expose a localized **Retry** action, and ignore results completed after unmount.

## Workflow integration

Explicit Workflow blocks reuse this package's published owner commands through the authenticated SDK command bridge. Configure the application window and required targets before running. Schemas and owner identities are pinned; contract changes require reloading the integration. Writes retain existing grants, revision checks, undo behavior and authoritative receipts. Preview and block insertion perform no commands.

## License

MIT — see [LICENSE](LICENSE).
