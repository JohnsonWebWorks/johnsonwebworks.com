# johnsonwebworks.com

The website for Johnson Web Works, a web design and hosting studio in Maple Grove, MN.

A static site: plain HTML and CSS, no build step. Hosted on Cloudflare Pages.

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

## Deploying on Cloudflare Pages

- Framework preset: None
- Build command: (leave empty)
- Build output directory: `/`

Cloudflare serves `404.html` automatically for missing pages.

## Previewing locally

Open the site through a local web server, not by double-clicking the file:
`404.html` uses root paths (`/assets/...`) that only resolve when served.
