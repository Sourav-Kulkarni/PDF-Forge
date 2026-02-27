# PDFForge
A basic client-side browser-based secure PDF Processing Toolkit.

I built this because I was tired of uploading sensitive documents to random websites just to do basic PDF tasks. Every "free" PDF tool online is either paywalled, ad-ridden, or quietly processing your files on a server somewhere. PDFForge runs entirely in the browser — your files never leave your device.

## Features

- **Merge** — Combine multiple PDFs into one, with drag-to-reorder before merging
- **Split** — Split a PDF into individual pages, or define multiple custom page ranges that each produce their own output file, with first/last page previews per range to confirm before splitting
- **Reorder pages** — Drag and drop page thumbnails to rearrange or remove pages, with smooth live reordering and no full re-renders
- **PDF → PNGs** — Convert each page of a PDF to a PNG image at selectable resolution (96–288 dpi), with batch ZIP download
- **PNGs → PDF** — Pack PNG, JPG or WebP images into a PDF at fit-to-image, A4 or Letter page size

## Privacy

No servers. No uploads. No tracking. Everything is processed locally using [PDF.js](https://mozilla.github.io/pdf.js/) and [pdf-lib](https://pdf-lib.js.org/) — both running entirely client-side in your browser.

## Deploy

It's a single `index.html` file. Drop it on any static host or subdomain — no build step, no dependencies to install.