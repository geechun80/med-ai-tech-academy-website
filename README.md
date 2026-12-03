# Med-AI Tech Academy website

Bilingual (English / Bahasa Indonesia) website for Med-AI Tech Academy: hands-on medical AI,
robotics and rehabilitation technology training in Indonesia, with a technology showroom,
local AI for clinics and hospitals, and workforce development.

Live site: https://med-aitech.com/ (Biznet GioCloud NEO Web Hosting; the GitHub Pages copy at
https://geechun80.github.io/med-ai-tech-academy-website/ was the temporary preview)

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
On phones, a floating bar at the bottom of the screen offers Academy, Technology, AI solutions
(the one for the section being read is highlighted) and WhatsApp (landing page) or shows how many products are picked with "Daftarkan minat" (catalogue).

## Hosting

Live at https://med-aitech.com on Biznet GioCloud NEO Web Hosting (cPanel, server
`web5-cpn.neohosting.id`, site IP `103.125.180.19`). DNS is in Biznet NEO DNS: an A record for
`@` → `103.125.180.19`, and `www` is a CNAME to `med-aitech.com`. AutoSSL (Let's Encrypt) renews
the certificate automatically.

### Updating the live site

cPanel pulls this GitHub repo (Git Version Control, repository
`/home/medaitep/repositories/med-ai-tech-academy-website`) and copies the site into
`public_html` using `.cpanel.yml`.

1. Commit and push to `main` on GitHub.
2. In cPanel → Git Version Control → Manage → Pull or Deploy: click **Update from Remote**,
   then **Deploy HEAD Commit**.

`.htaccess` forces https and the address without www, adds safety headers and blocks folder
listings. `og:image`, `og:url` and the canonical links use full `https://med-aitech.com/`
addresses; keep them that way.
