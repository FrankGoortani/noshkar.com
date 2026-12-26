# noshkar.com

Landing page for **Noshkār** (نشخوار) — a modern Persian brand built around the idea of *rumination as transformation*. Music, podcast, and ideas at the intersection of AI, philosophy, and creative synthesis.

Deployed via **GitHub Pages** to [noshkar.com](https://noshkar.com).

---

## Structure

```
├── index.html           # homepage (music, singles, about)
├── nimeh-khab/          # album page + per-song lyric pages
├── moohat/              # single · نشخوار 013
├── roshan-bemoon/       # single · نشخوار 014
├── baghlavayi/          # single · نشخوار 015
├── laate-kooche-khalvat/ # single · نشخوار 016
├── nakoneh-pir-beshim/  # single · نشخوار 017
├── starlight/           # single · نشخوار 018
├── halam-khoobeh/       # single · نشخوار 023
├── styles/main.css      # shared typography, layout and view controls
├── robots.txt, sitemap.xml, llms.txt  # update when a release page is added
├── assets/analytics.js  # Umami loader; every page includes it in <head>
├── assets/noshkar.png   # primary ouroboros mark (also used for favicon / OG)
├── assets/alborz.webp   # homepage panorama
├── assets/icons.svg     # shared SVG symbols
├── assets/fonts/        # local variable fonts and licenses
├── assets/singles/      # single cover art (480 / 1200 jpg)
├── assets/nimeh-khab/   # album cover art
├── CNAME                # tells GitHub Pages the custom domain
├── .nojekyll            # disables Jekyll processing (serves files as-is)
└── LICENSE              # MIT (code); brand marks reserved
```

Each single page is self-contained static HTML: cover art, catalog number,
Persian + Latin title, SoundCloud/YouTube links, and the full lyric in RTL.

The brand system, guidelines, and design tokens live in a separate private repo: `noshkhar` (project deck). This repo holds the public site. See [PRODUCT.md](PRODUCT.md) and [DESIGN.md](DESIGN.md) for the site brief and design notes.

---

## Local preview

No build step. Any static server works:

```bash
# python
python3 -m http.server 8080

# or node
npx --yes serve -l 8080 .
```

Open <http://localhost:8080>.

---

## Deploy

Pushes to `main` auto-deploy via GitHub Pages.

### DNS (GoDaddy → GitHub Pages)

Configure these records at GoDaddy for `noshkar.com`:

**Apex A records** (point `noshkar.com` at GitHub's servers):

| Type | Host | Value           | TTL |
|------|------|-----------------|-----|
| A    | @    | 185.199.108.153 | 600 |
| A    | @    | 185.199.109.153 | 600 |
| A    | @    | 185.199.110.153 | 600 |
| A    | @    | 185.199.111.153 | 600 |

**AAAA records** (IPv6, optional but recommended):

| Type | Host | Value                        | TTL |
|------|------|------------------------------|-----|
| AAAA | @    | 2606:50c0:8000::153          | 600 |
| AAAA | @    | 2606:50c0:8001::153          | 600 |
| AAAA | @    | 2606:50c0:8002::153          | 600 |
| AAAA | @    | 2606:50c0:8003::153          | 600 |

**CNAME for www subdomain:**

| Type  | Host | Value                      | TTL |
|-------|------|----------------------------|-----|
| CNAME | www  | frankgoortani.github.io.   | 600 |

**Remove** any parked / forwarding records GoDaddy added by default (they interfere).

### GitHub Pages settings

In the repo, go to `Settings → Pages`:

1. Source: `Deploy from a branch`
2. Branch: `main` / `root`
3. Custom domain: `noshkar.com`
4. Enforce HTTPS: on (enable after DNS verifies — usually within an hour)

The `CNAME` file in this repo already tells Pages about the custom domain; the settings UI is the mirror of that file.

---

### Adding a release page

1. Include `<script defer src="/assets/analytics.js"></script>` in the page's `<head>`.
2. Add its URL to `sitemap.xml` and `llms.txt`.
3. Copy the `<iframe class="player">` line from another single and change the SoundCloud URL and title.

A push that changes HTML or the sitemap also notifies Bing and Yandex (`.github/workflows/indexnow.yml`).

---

## Attribution

The Alborz panorama was generated for this site. The album and single covers are the original release artwork. The vinyl is a CSS illustration.

Fraunces, DM Sans and Vazirmatn are self-hosted from Fontsource. Their SIL Open Font Licenses are in `assets/fonts/`. The SoundCloud and YouTube symbols come from [Simple Icons](https://simpleicons.org/) (CC0).

[GetSongBPM](https://getsongbpm.com) — BPM and key data. Required attribution per their API terms.

---

## License

MIT for code. See `LICENSE`. Brand assets (logo, wordmark نشخوار / Noshkār) are not covered by the MIT license and remain reserved.
