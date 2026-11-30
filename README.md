# Med-AI Tech Academy website

Bilingual (English / Bahasa Indonesia) website for Med-AI Tech Academy: hands-on medical AI,
robotics and rehabilitation technology training in Indonesia, with a technology showroom,
local AI for clinics and hospitals, and workforce development.

Live site: https://geechun80.github.io/med-ai-tech-academy-website/

Plain HTML, CSS and JavaScript. No build step: open `index.html` in a browser, or host the
folder on any static web host (GitHub Pages, Netlify, Hostinger, etc.).

## Pages

| File | Page |
| --- | --- |
| `index.html` | Landing page (EN / ID switch top right) |
| `katalog-produk.html` | Mobility product catalogue and interest form (Indonesian) |

## Assets

| Folder / file | What it is |
| --- | --- |
| `assets/hero-loop.mp4` | Silent background video behind the hero |
| `assets/medai-intro-en.mp4`, `-id.mp4` | "Skilled hands, smarter care" introduction film (opens from "Watch the film") |
| `assets/care-beyond-limits-en.mp4`, `-id.mp4` | "Care beyond limits" film in the "Our vision" section |
| `assets/equip/` | Equipment photos (AI-generated in Google Flow, illustrative) |
| `assets/ai/` | Stills for the local-AI section |
| `assets/og-image.jpg` | Link-preview image for WhatsApp, LinkedIn and Facebook |

All films and photos are AI-generated concept material. Scenes are illustrative.

## Before going live

1. **Contact details** in `index.html`: search for `var CONTACT=` and fill in the WhatsApp
   number (international format, digits only, e.g. `6281234567890`), email and showroom city.
   Every course and product button then opens WhatsApp with a ready-written message.
2. **Catalogue WhatsApp** in `katalog-produk.html`: search for `var CONFIG =` and fill in the
   same WhatsApp number.
3. **Link previews:** `og:image` and `og:url` point to the GitHub Pages address. If you move
   to your own domain, change them in both pages, e.g. `https://www.your-domain.id/assets/og-image.jpg`.
