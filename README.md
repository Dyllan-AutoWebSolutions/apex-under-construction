# Apex holding page

Single "website under construction" page for apexconstruct.co.za, live until the full site launches.
Hosted on Netlify (no build step, publish directory = repo root). The full site is in `../site`.

- Background: `assets/holding-bg-*.webp`, made from `imagery/holding/holding-breaking.png` (KIE nano-banana-2-1, 8 Dec 2026).
  Alternative shot: `imagery/holding/holding-building.png`.
- WhatsApp button: 075 314 7597 with a pre-filled quote/info message. Call link uses the same number.
- `netlify.toml` sends every unknown path to this page (no 404s) and caches fonts/images.

At launch: in Netlify, link the same site to the full-site repo (or deploy the full site into it).
The domain and DNS stay attached to the Netlify site, so nothing changes at domains.co.za.
