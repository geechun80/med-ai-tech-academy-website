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

## Contact details

- WhatsApp: +62 877-7688-1966 (`var CONTACT=` in `index.html`, `var CONFIG =` in `katalog-produk.html`)
- Email: mediatech.academy@gmail.com
- Showroom: Jakarta, Indonesia (`showroom` in `var CONTACT=`)

Every course and product button opens WhatsApp with a ready-written message about that topic.
On phones, a bar at the bottom of the screen offers "Programmes" and "Chat on WhatsApp"
(landing page) or shows how many products are picked with "Daftarkan minat" (catalogue).

## When moving to the real domain

1. Remove the `<meta name="robots" content="noindex, nofollow">` line from both pages.
2. Change `og:image`, `og:url` and the canonical link in both pages to the new domain,
   e.g. `https://www.your-domain.id/assets/og-image.jpg`.
