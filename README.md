# Apple Books — Flipbook Studio

A tactile, Apple Books–inspired flipbook reader built as a lightweight Progressive Web App (PWA). Open PDFs, eBooks, Word documents, comics/manga, Markdown, and more — with 3D page-curl physics, **flippable PDF Reader Mode**, **Bold Text**, highlights with sticky notes, Markdown export, in-book search, Table of Contents, Read Aloud (TTS), and persistent IndexedDB library storage.

## Live PWA

**https://lastborn00-1.github.io/apple-books-flipbook/**

- **iPhone (Safari):** Share → Add to Home Screen
- **Android (Chrome):** Menu (`⋮`) → Install app

## Supported Formats (100% Client-Side)

| Format | Extensions | Notes |
| --- | --- | --- |
| PDF | `.pdf` | Fixed-layout view via PDF.js **plus** flippable **Reader Mode** (`book-type` icon or `Aa` menu) with header/footer cleanup, de-hyphenation, `A−` / `A+` text size, and Bold Text |
| EPUB | `.epub` | Reflowable chapters, cover & inline images, TOC, native themes, `A−` / `A+` text size, Bold Text |
| Word | `.docx` | Reflowable conversion via lazy-loaded `mammoth.js` (essays, reports, notes) |
| Comics / Manga | `.cbz`, `.zip` (images), loose images | Natural page sorting, full-bleed art, pairs with RTL (Manga) mode |
| Markdown | `.md`, `.markdown` | Headings, quotes, lists, code blocks, auto-generated TOC |
| Plain Text | `.txt` | Auto-paginated serif pages with chapter detection |
| FictionBook | `.fb2` | XML metadata, author, sections, and reflowable text |
| HTML Articles | `.html`, `.htm`, `.xhtml` | Reader-mode article extraction and pagination |

*(Legacy `.doc`, `.pptx`, and `.xlsx` are intentionally skipped to keep everything fast and serverless.)*

## Features

- **Flippable PDF Reader Mode**: One tap switches any text-based PDF into Apple Books–style reflowable pages with repeated header/footer & page-number removal, de-hyphenation, heading/bullet detection, exact source-page sync back to Original PDF, and **Bold Text** toggle — still 100% flippable with 3D page curl.
- **3D Page-Curl Reader**: Centered closed covers, dynamic stacked paper edges, subtle paper grain, realistic single-page mirrored paper backs, and **Curl / Fade / Instant** turn styles.
- **Persistent IndexedDB Library**: Deterministic SHA-256 fingerprinting keeps bookmarks, highlights, notes, and reading progress attached across reloads.
- **Two-Page Spread, Single Page & RTL (Manga)**: Switch layout, direction, text size (`A−` / `A+`), and Bold Text from the `Aa` menu.
- **Themes & Display**: Original, Quiet (sepia), Paper, and Bold (dark) with optional night-safe PDF inversion and true browser Full Screen (`F`).
- **Search & Navigation**: Full-text in-book search (`Cmd/Ctrl+F`), **Contents** tab (TOC), floating live scrubber preview, and lazy `IntersectionObserver` thumbnails.
- **Highlights, Sticky Notes & Export**: Press-and-hold text (or toggle Highlighter) to highlight in 5 colors, copy, attach notes, and export as Markdown (`.md`).
- **Read Aloud (`R`) & Reading Goal**: Built-in Web Speech API narration with auto page-turn, plus a daily 15-minute reading goal ring.

## Local Development

```bash
git clone https://github.com/lastborn00-1/apple-books-flipbook.git
cd apple-books-flipbook
python3 -m http.server 8000
```

Then open `http://localhost:8000` in Chrome or Safari. *(No Python code is part of the app — it's pure HTML, CSS, and vanilla JavaScript.)*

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
