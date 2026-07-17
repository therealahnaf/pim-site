# PIM site

The public website for **PIM — the online prompt editor and workspace manager built on the
open PIM prompt workspace specification**.

The specification and reusable editor packages live in
[therealahnaf/pim](https://github.com/therealahnaf/pim). This repository contains only the
public website.

## Development

```bash
npm install
npm run dev -- --host 0.0.0.0 --port 5174
```

The site opens the editor at `http://localhost:5173` in development. Override the destination
with `VITE_EDITOR_URL`; production defaults to `/editor/`.

## Checks

```bash
npm run check
```

The visual direction follows `landing-page-style-and-structure.png` and uses the shadcn
`b7C9rdVrs` preset tokens.
