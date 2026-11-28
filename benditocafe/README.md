# Bendito Café · landing page prototype

Mobile-first tap page (NFC / QR) for **Bendito Café**, 3827 N 59th Ave, Phoenix, AZ 85031.
Live at: https://bigmayogt.github.io/taplocal/benditocafe/

## Files
- `index.html` — the whole page: HTML, CSS and JS in one file. No build step, no dependencies. Edit this file directly.
- `img/` — drink photos (`d-*.webp`), Instagram photo (`trailer.webp`), menu (`menu.webp`, `menu-big.webp`), icons.
- `go/<key>/index.html` — tiny redirect pages. Every button links to `go/<key>/` so a link can be changed in one place without reprogramming NFC tags. Keys: `directions`, `waze`, `review`, `instagram`, `message`.

## Where things live in index.html
- Drinks (carousel + menu tabs): the `const D = [...]` array in the `<script>` (name, description, photo, menu items).
- Hours / open-now badge: `const OPEN` (minutes since midnight, Phoenix time; 0 = Sunday). Temporary hours: Thu–Mon 2–8 PM. The hours table is the `.hours` block in the HTML.
- Colors and fonts: CSS variables at the top of `<style>` (`--rose`, `--cocoa`, `--bg`…). Fonts: DM Serif Display, Caveat, Nunito (Google Fonts).
- `const LIVE = true` rewrites `a[data-go]` links to the `go/` redirect pages. Set it to `false` to link straight to the targets.

## Rules
- Keep it one self-contained `index.html` and mobile-first (test at 360–430 px wide, no horizontal scroll).
- Language: Spanish.
- Facts to confirm with the owner: hours (Instagram says Thu–Mon 2–8 PM, Google says Thu–Sun 9 AM–2 PM), zip code (85031 on Google, 85033 on Instagram), prices (not published).
- Google Place ID: `ChIJPwTT_yIVK4cRTD8xunErX74` (review link uses it).
