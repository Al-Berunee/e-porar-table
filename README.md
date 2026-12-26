# e-Porar Table

A personal 3D bookshelf and reading table for PDF, EPUB and text files, by **Abdullah Al Maruf** (Jamalpur, Bangladesh), [alberunee.me](https://www.alberunee.me).

Books are stored in your own browser (IndexedDB), so the library works fully offline and files never leave the device. It is an installable PWA.

## Features

- 3D bookshelf with cloth and leather bindings, shelves, bookends and room lighting (morning, noon, golden hour, dusk, night, candle), with rain, fireplace and candle sounds
- Add books from files, a whole folder as a shelf, or the built-in catalogue of free public-domain books
- Reading mode on phone and desktop: one page at a time on narrow screens, two pages on wide screens, swipe or tap the page edges to turn
- Zoom: pinch on touch screens, Ctrl + mouse wheel or touchpad pinch on desktop, double tap or double click on a page, the + and − buttons in the reader tray, the + and − keys, and a reading glass
- Bookmarks: the flag button while reading, shown again on the go-to-page slider
- Highlighter, pen, pencil and eraser, search inside a book, contents, notes
- Paper choices, books that wear as you read, backup and restore of the whole library in one file
- Export and import, so the library can move between devices

## Put it on GitHub Pages

1. Create a public repository named `e-porar-table` on GitHub.
2. Upload everything in this folder to the repository root, keeping the folders (`css`, `js`, `assets`, `fonts`, `icons`, `vendor`) as they are. `index.html` must sit at the root. Uploading through the GitHub website works, but the folder is large, so `git push` from your computer is faster and safer.
3. In the repository, open **Settings → Pages**, set **Branch** to `main` and folder to `/ (root)`, then save.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/e-porar-table/`.

To run it on your own computer, serve the folder with any static server, for example `python -m http.server 8000`, then open `http://localhost:8000`. Opening `index.html` directly as a file will not work, because the app uses JavaScript modules and a service worker.

## Licence and credit

e-Porar Table is based on [Folio](https://github.com/proclus381/folio) by proclus381, modified by Abdullah Al Maruf on 26 December 2026 (name, owner details, visible zoom buttons, phone tray layout).

Folio and e-Porar Table are free software under the GNU General Public License v3. See `LICENSE` and `COPYRIGHT`. There is no warranty. Bundled parts keep their own licences, listed in `COPYRIGHT`: three.js and pdf-lib (MIT), PDF.js (Apache 2.0), and the typefaces (SIL Open Font License 1.1).

Books fetched through the catalogue are not part of this app and stand under the terms their files name.
