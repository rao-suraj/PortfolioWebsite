# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev`: Vite dev server
- `npm run build`: production build to `dist/`
- `npm run preview`: serve the production build locally

There is no test suite, linter or TypeScript. Use `npm run build` to check that changes compile.

## Architecture

This is a single-page personal portfolio (React 18 + Vite, plain JSX, no router, no state library). It is deployed on Vercel at https://www.raosuraj.com. `index.html` loads Vercel Analytics through `/_vercel/insights/script.js`.

- **`src/App.jsx`** holds nearly all content: hero, about, skills, projects, experience (`changelog.md`) and the contact form. Content is hardcoded JSX, not a separate data file. Editing portfolio content usually means editing this file.
- **Retro "OS window" theme**: each section is wrapped in `<Win title=… statusItems=[…]>` (`src/components/Win.jsx`), a fake desktop window with a title bar and status bar. The `statusItems` strings are hardcoded. For example, the "N items" count in the Toolbox window and "N objects" in the Projects window do not update when skills or projects change, so update them by hand.
- **`ProjectCard`** props: `title`, `desc`, `shipped` (bool: gold "DONE" folder vs "WIP"), and optional `live` / `demo` / `git` URLs. Each URL renders as a badge only when present.
- **`src/data/skillIcons.jsx`** exports an object that maps the display label (its key) to a hand-drawn inline SVG. The Toolbox grid renders it with `Object.entries`, so key order is display order. New icons should match the palette and stroke style: navy `#2D3142` strokes (width ~2), cream `#FAF6ED` and gold `#F0B040` fills, a 48×48 viewBox with a bordered square, and JetBrains Mono text.
- **Styling**: all of it is in `src/index.css`, with CSS variables in `:root` (`--cream`, `--navy`, `--gold`, `--mono`, `--sans`), plus some inline `style` props. There are no CSS modules or Tailwind.
- **Resume**: the nav link opens a confirm `Dialog`, then a Google Drive URL that is hardcoded in `confirmResume()` in `App.jsx`.
- **Contact form**: there is no backend. "Send" builds a `mailto:` link.

## SEO / static files

- `index.html` contains the SEO meta, Open Graph/Twitter tags (image at `public/assets/og-image.png`) and JSON-LD Person schema. Keep these in sync if the title, role or social links change.
- `public/` (`robots.txt`, `sitemap.xml`, `assets/` for images and favicon) is served from the site root. Reference these files as `/assets/...`.
- The hero image uses `<picture>` with a WebP source and PNG fallback (`PC_TRANSPARENT.*`).
