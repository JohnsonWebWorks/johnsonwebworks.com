# johnsonwebworks.com

The website for Johnson Web Works, a web design and hosting studio in Maple Grove, MN.

A static site: plain HTML and CSS, no build step. Hosted on Cloudflare Workers (static assets).

## Files

| Path | What it is |
| --- | --- |
| `index.html` | Homepage, including its page script |
| `404.html` | "Page not found" page |
| `assets/site.css` | All styles, shared by both pages |
| `assets/favicon.svg` | Browser tab icon |
| `assets/jww-logo-dark-bg.png` | Logo recolored for the dark site |
| `assets/og-image.png` | 1200×630 preview image for shared links |
| `assets/jww-logo-original*.png` | Original black-on-white logos (not used by the pages) |
| `images/jww-logo.png` | Logo loaded by the email signature; keep this path |
| `robots.txt`, `sitemap.xml` | For search engines; update `sitemap.xml` when pages are added |
| `wrangler.jsonc` | Cloudflare config: serves this folder, with `404.html` for missing pages |
| `.assetsignore` | Repo files Cloudflare must not publish; add new non-site files here |

## Deploying on Cloudflare

In Workers & Pages: Create application → From Git repository → this repo.

- Build command: (leave empty)
- Deploy command: `npx wrangler deploy` (the default)

Every push to `main` redeploys. Settings come from `wrangler.jsonc`; keep the
Worker's name in the dashboard the same as `name` there (`johnsonwebworks`).

## Previewing locally

Open the site through a local web server, not by double-clicking the file:
`404.html` uses root paths (`/assets/...`) that only resolve when served.
