# TU Sathi — Static Website

A responsive, single-page TU Sathi coming-soon landing page built with HTML5, CSS3 and vanilla JavaScript. The layout and navy/orange/white identity follow the supplied reference screenshot. The supplied TU Sathi logo is used as the brand asset.

## Project structure

```text
TU-Sathi-Website/
├── index.html
├── robots.txt
├── sitemap.xml
├── README.md
├── css/
│   └── style.css
├── js/
│   └── script.js
└── assets/
    ├── images/
    │   ├── logo.webp
    │   └── hero-image.webp
    └── favicon/
        ├── favicon.ico
        ├── favicon-16x16.png
        ├── favicon-32x32.png
        └── apple-touch-icon.png
```

## Run locally

1. Extract the ZIP archive.
2. Open `index.html` in a modern browser. No build step or package installation is needed.
3. For a local HTTP preview, run `python -m http.server 8000` from the project folder and visit `http://localhost:8000`.

## Deploy

Upload the contents of this folder (not the enclosing ZIP) to the document root of any static host, such as GitHub Pages, Netlify, Cloudflare Pages or a standard web host. Keep the folder paths unchanged.

## Before deployment

- Confirm `https://tusathi.com/` is the final production domain. Update the canonical URL, Open Graph URLs, JSON-LD URL and `sitemap.xml` if the domain changes.
- Replace or confirm the cropped hero photograph and ensure you have permission to publish it.
- Add real resource pages and update the resource tiles when those pages are available. This landing page does not claim to provide notes, downloads, search or account features yet.
- Submit `https://tusathi.com/sitemap.xml` in Google Search Console after the domain is verified.
- Optional: add a Google Analytics tag only after configuring the correct measurement ID and privacy/consent requirements.

## Static-site scope

This project contains no backend, database, login, upload, search or content-management functionality. The website URL links open `https://tusathi.com/`; the resource cards are informational display tiles until their destination pages are created.


## Social link

The footer includes a Facebook button linked to the official page supplied for this project: https://www.facebook.com/profile.php?id=61593488120186.
