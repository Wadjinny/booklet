# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Browser-only Vue 3 app that turns a PDF into a printable cut-and-fold booklet. `README.md` covers the features and what each file in `src/lib` does.

## Commands

Run in `frontend/`.

```bash
pnpm install
pnpm dev        # http://localhost:5173
pnpm build      # into dist/
pnpm preview    # serve the build on http://localhost:4173
```

There are no tests, linter or type check. `src/lib/plan.js` and `src/lib/build.js` do not use the DOM, so page order and output can be checked
from a Node script, with `samplePdf()` as input.

A push to `main` deploys the live site: the workflow builds `frontend/`, rsyncs `dist/` to the server, then installs `Caddyfile` and reloads
Caddy. Push only when the user asks.

## Architecture

- **Flow:** `App.vue` holds the options and calls `buildBooklet()` 250 ms after any change. `build.js` calls `plan()`, then draws the PDF. The preview
  is that same PDF rendered by `render.js`, so it relies on the page order front 1, back 1, front 2, back 2.
- **Options:** `DEFAULTS` in `plan.js` lists them all. `App.vue` merges saved options from `localStorage` over it, except `range`, which is never
  kept. A new option needs its default there, its control in `App.vue`, and its use in `plan.js` or `build.js`.
- **Geometry:** PDF points with the origin at the bottom left; margins and creep are in mm and converted with `MM`. A strip is two cells side by side and
  carries 4 booklet pages. `flipAxis()` decides whether the backs mirror columns or rows, and in the rows case the back cells are turned 180°.
- **Strip labels** (`#1`, or `B1-1` with several booklets) are made both in `drawMarks()` in `build.js` and in `Tutorial.vue`. Keep them the same.
- "One side only" printing builds again with `split: true` at download time and gives two files. The preview still shows the combined PDF.
- `openPdf()` copies the bytes because pdf.js takes over the buffer it is given. Without the copy, the download would break.
