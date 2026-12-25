# Apple Books — PDF Flipbook Studio

A tactile, Apple Books–inspired PDF flipbook reader built as a lightweight Progressive Web App (PWA). Drop any PDF to read it with 3D page-curl physics, dynamic paper thickness, highlights with sticky notes, Markdown export, in-book search, PDF Table of Contents, Read Aloud (TTS), and persistent IndexedDB library storage.

## Quick Start (MacBook / Local)

```bash
git clone https://github.com/lastborn00-1/apple-books-flipbook.git
cd apple-books-flipbook
python3 -m http.server 8000
```

Then open `http://localhost:8000` in Chrome or Safari.

> You can also open `index.html` directly — all features work except offline service worker caching (`sw.js`), which requires `http://` or `https://`.

## Features

- **PDF Upload & Persistent Library**: Drag & drop one or multiple PDFs. Files are hashed deterministically (SHA-256) so bookmarks, highlights, notes, and reading progress stay linked, and binaries are stored locally in IndexedDB across reloads.
- **3D Page-Curl Reader**: Centered closed covers, dynamic stacked paper edges proportional to reading progress, subtle paper grain, realistic single-page mirrored paper backs, and **Curl / Fade / Instant** turn styles.
- **Two-Page Spread, Single Page & RTL (Manga)**: Switch layout and reading direction from the `Aa` menu.
- **Themes & Display**: Original, Quiet (sepia), Paper, and Bold (dark) with optional night-safe PDF inversion and true browser Full Screen (`F`).
- **Search & Navigation**: Full-text in-book search (`Cmd/Ctrl+F`) with snippet previews and match overlays, PDF Table of Contents (**Contents** tab), floating live scrubber preview, and lazy `IntersectionObserver` thumbnails.
- **Highlights, Sticky Notes & Export**: Press-and-hold text (or toggle Highlighter) to highlight in 5 colors, copy, attach notes, and export all highlights as Markdown (`.md`).
- **Read Aloud (`R`) & Reading Goal**: Built-in Web Speech API narration with auto page-turn, plus a daily 15-minute reading goal ring on the Library shelf.

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `←` / `→` / `Space` | Flip pages (RTL-aware) |
| `Cmd/Ctrl + F` | Search in book |
| `B` | Toggle bookmark |
| `R` | Toggle Read Aloud |
| `F` | Toggle Full Screen |
| `+` / `-` / `0` | Zoom in / out / reset |
| `Esc` | Close active panel or return to Library |
