# Glow by Gina

Website for [GlowByGina.com](https://glowbygina.com) — a skincare and facial spa in Canal Fulton, OH.

## Project Structure

```
glowbygina/
├── public/          ← Deploy this directory to Cloudflare Pages
│   ├── index.html
│   ├── style.css
│   ├── main.js
│   └── images/      ← Web-optimized images referenced by the site
├── assets/          ← Raw/source files (not deployed)
│   ├── BRAND-AND-CONTENT.md
│   └── *.png / *.webp
└── README.md
```

## Deployment

Hosted on **Cloudflare Pages** — set the build output directory to `public`.

No build step required. Push to `main` to deploy.
