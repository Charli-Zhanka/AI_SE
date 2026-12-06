# Personal Portfolio — Zhannur Yeleussizova

Static personal portfolio website for Zhannur Yeleussizova, a 3rd-year Information Systems student at KBTU. Built with semantic HTML5, modern CSS (custom properties, mobile-first Flexbox/Grid), and vanilla JavaScript with multilingual support (`kk`, `ru`, `en`).

No frameworks, no build step, no external CDNs, no web fonts, and no analytics.

## Project Structure

```text
/
├── index.html                   Single-page portfolio markup (data-i18n attributes)
├── style.css                    Mobile-first styles, custom properties, light theme
├── translations.js              All UI copy in kk, ru, and en (identical key sets)
├── i18n.js                      Language resolution (?lang= -> localStorage -> ru) & DOM updates
├── nav.js                       Mobile hamburger menu & active section tracking (aria-current)
├── favicon.svg                  Site icon
├── assets/
│   └── hero-illustration.svg    Local geometric SVG illustration
├── README.md                    Project overview, local run, and deployment guide
└── AGENTS.md                    Maintenance scope, conventions, and verification checks
```

## Features

- **Three languages (`KZ | RU | EN`)**: Priority order is `?lang=` URL query parameter, then `localStorage` (wrapped in `try/catch`), then `"ru"` by default. Missing keys fall back to `"ru"`.
- **Zero-reload switching**: Updates `<html lang>`, `<title>`, `<meta name="description">`, `aria-label`, `alt`, and all `[data-i18n]` text while preserving scroll position.
- **Accessible navigation**: Sticky header with `aria-current="location"` on the active section, skip link, keyboard-accessible hamburger menu on narrow screens, and an always-visible language switcher outside the menu.
- **Privacy-friendly**: No forms, no trackers, no third-party cookies; only the chosen interface language is stored locally in `localStorage`.

## Run Locally

Start a local static server from the project root directory:

```bash
python -m http.server 8000
```

Then open in your browser:

- Default language (`ru` or saved preference): `http://localhost:8000/`
- Kazakh: `http://localhost:8000/?lang=kk`
- Russian: `http://localhost:8000/?lang=ru`
- English: `http://localhost:8000/?lang=en`

## Deploy to InfinityFree

1. Open your InfinityFree control panel and launch **Online File Manager** (or connect via FTP/SFTP).
2. Navigate to the `/htdocs` directory for your domain or subdomain.
3. Upload all project files and the `assets/` folder directly into `/htdocs` preserving the structure:
   - `/htdocs/index.html`
   - `/htdocs/style.css`
   - `/htdocs/translations.js`
   - `/htdocs/i18n.js`
   - `/htdocs/nav.js`
   - `/htdocs/favicon.svg`
   - `/htdocs/assets/hero-illustration.svg`
4. Open your site over `https://` and verify that language switching, section anchors, and the SVG assets load cleanly.
