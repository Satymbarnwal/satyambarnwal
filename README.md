# Satyam Barnwal — personal site

Static one-page site for Satyam Barnwal, Founder of ZAP Innovations Pvt Ltd.
Plain HTML/CSS/JS — no build step. Theme: white background, black text, orange
(`#E8430D`) accents. Strong SEO (meta, Open Graph, Twitter, JSON-LD schema,
sitemap, robots) and quiet scroll/typewriter animations. The portrait image is
intentionally static (never animated).

## Files

| File | Purpose |
|------|---------|
| `index.html` | The site |
| `404.html` | Not-found page |
| `satyam-cut.webp` | Portrait (LCP image, preloaded) |
| `robots.txt` | Crawler rules + sitemap pointer |
| `sitemap.xml` | Sitemap |
| `site.webmanifest` | PWA manifest |
| `client-package.json` | Zoho Catalyst Web Client Hosting config |

## Preview locally

```bash
python -m http.server 8099
# open http://localhost:8099
```

## Deploy to Zoho Catalyst (Web Client Hosting)

1. Install the CLI and log in:
   ```bash
   npm install -g zcatalyst-cli
   catalyst login
   ```
2. From this folder, initialize once (choose **Client / Web Client Hosting**,
   and point the public root at this directory):
   ```bash
   catalyst init
   ```
3. Deploy:
   ```bash
   catalyst deploy
   ```
4. In the Catalyst console, map the custom domain `satyambarnwal.com`.

## Custom domain

All absolute URLs in the metadata/schema point to `https://satyambarnwal.com/`.
If the domain changes, update `index.html`, `sitemap.xml`, and `robots.txt`.
