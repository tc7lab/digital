# TC7 Digital

Multilingual website for **TC7 Digital**, an independent digital studio for web design, clean web development, domain/DNS setup, technical SEO, and ongoing support.

Live GitHub Pages URL: https://tc7lab.github.io/digital/

## Highlights

- Unified cosmic dark mode design system in a single stylesheet (`styles.css`), zero external font requests (100% DSGVO-aligned)
- Approved Orbit SVG brand identity (`assets/brand/tc7-mark-transparent.svg`, `assets/brand/tc7-logo.svg`, `assets/brand/og-tc7.png`)
- Interactive 3D glass IDE and live preview showcase in the hero (`index.html`, `styles.css`, `app.js` tabs)
- Interactive WAI-ARIA four-layer web system (Structure, Interface, Performance, Search)
- Continuous left-to-right project showcase featuring real work (`Kimi.Studio` as client project, `TradingChill` as independent product)
- Multilingual support for German (`de`, default), Vietnamese (`vi`), and English (`en`) via `?lang=` URL parameter and `localStorage`
- Full `prefers-reduced-motion` support and interactive ambient light toggle
- Relative asset paths throughout so the exact same static files deploy cleanly on **GitHub Pages** (`/digital/`) and **Cloudflare Pages / Workers** (`/`)

## Architecture

- `index.html` — Semantic page structure, SEO metadata, Open Graph & Schema.org JSON-LD
- `styles.css` — Consolidated responsive dark cosmic design system
- `app.js` — Multilingual switching, interactive IDE tabs, scroll-spy, WAI-ARIA tabs, lightfield canvas, copy-email action, and `mailto:` contact form
- `impressum.html` / `datenschutz.html` / `legal.css` — Legal pages
- `wrangler.jsonc` — Cloudflare Workers Static Assets configuration
- `.nojekyll` — Disables Jekyll processing on GitHub Pages

## Deployment

- **GitHub Pages**: Automatically publishes the `main` branch root to `https://tc7lab.github.io/digital/`.
- **Cloudflare Workers / Pages**: Deploy directly via `npx wrangler deploy` or connect the repository in Cloudflare Pages (no build step required).
