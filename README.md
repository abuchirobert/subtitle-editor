# ASS Subtitle Editor

A free, browser-based editor for `.ass` / `.ssa` subtitle files. Load a video and a subtitle file, see the subtitles rendered live on the video, and edit text, timing, and styles with a CapCut-style timeline.

**100% client-side.** Nothing is ever uploaded — your video and subtitle files never leave your computer. There is no server, no account, no tracking. The entire app is a single HTML file.

## Features

- Live subtitle preview on the video, honoring each line's ASS style (font, color, size, bold/italic, outline, opaque box, alignment, margins)
- Editable line list: start/end timestamps, style, actor, and text on every row, with CPS (characters-per-second) warnings
- CapCut-style timeline: draggable playhead scrubbing, drag blocks to move, drag edges to retime, zoom levels, follow-playhead
- Split a subtitle at the playhead (`S` or `Ctrl+B`)
- Undo / redo for everything (`Ctrl+Z` / `Ctrl+Y`), up to 200 steps
- Aegisub-style Style Manager: create/copy/rename/delete styles, colors with opacity, outline width, shadow, opaque box (BorderStyle 3), 3×3 alignment, margins, live preview
- Font picker backed by your installed system fonts (Local Font Access API in Chrome/Edge, with a common-fonts fallback elsewhere)
- Autosave straight back to your `.ass` file on disk (Chrome/Edge, File System Access API) — plus a manual "Save .ass" download that works in any browser

## Usage

Open the page, then drag & drop a video file and a `.ass` file anywhere on it (or use the Load buttons). In Chrome/Edge you'll be asked once for permission to save changes back to the file; after that every edit autosaves within ~1 second.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `S` or `Ctrl+B` | Split line at playhead |
| `[` / `]` | Set selected line's start / end to playhead |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `↑` / `↓` | Previous / next line |
| `←` / `→` | Seek 1s (with `Shift`: 40 ms) |

## Run locally

Just open `index.html` in a browser. No build step, no dependencies.

## Deploy

It's a static single file — any static host works (Vercel, Netlify, GitHub Pages). No build command; output directory is the repo root.

## License

MIT
