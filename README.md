# json-viewer

A small browser tool for reading API payloads, especially ones full of image URLs.

**Live:** https://okanakdemirr.github.io/json-viewer/

![JSON tree with inline image thumbnails](docs/screenshot.png)

## Why it exists

I built this while working on an image-generation product. Every request and response
was a large JSON blob, and many of its values were links to generated images. Reading
them meant copying URL after URL into new tabs just to see what came back.

This tool turns the payload into a tree and shows each image link as a thumbnail right
where it sits, so you can check what went in and what came out at a glance. Click a
thumbnail to open the full image, then move through all images in the payload with the
arrow keys.

## What it does

- **JSON viewer:** paste or upload JSON and get a collapsible tree with type colours,
  counts and search (Ctrl/Cmd+F). Large nodes expand lazily, so big payloads stay fast.
- **Inline images:** any URL that looks like an image shows as a thumbnail. Turn them off
  to see the raw URLs. A link that fails to load falls back to its text.
- **Gallery:** a keyboard-navigable lightbox over every image in the payload.
- **Text comparer:** two panes with a word-level diff, for comparing two responses.
- **History:** the last 10 inputs of each kind, kept in your browser's localStorage.

Everything runs in the browser. Nothing you paste leaves your machine, apart from the
image requests the thumbnails make.

## Develop

`index.html` works as is: the committed `app.js` is the built bundle. Source lives in
`src/` as ES modules; building, linting and testing need Node.

```
npm install
npm run build     # bundles src/app.js into app.js (esbuild, IIFE)
npm run dev       # rebuild on save
npm test          # vitest (jsdom)
npm run lint
npm run format
```

After changing anything in `src/`, run `npm run build` and commit the regenerated
`app.js` with it. GitHub Pages serves the `main` branch.

See `CLAUDE.md` for architecture notes.
