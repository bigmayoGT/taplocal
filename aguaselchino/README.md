# Aguas Frescas El Chino · landing page

Mobile-first tap page (NFC / QR) for **Aguas Frescas "El Chino"**, a weekend aguas frescas stand in San Luis Río Colorado, Sonora, México.
Live at: https://bigmayogt.github.io/taplocal/aguaselchino/

## Files
- `index.html` — the whole page: HTML, CSS and JS in one file. No build step, no dependencies. Edit this file directly.
- `img/` — `logo.webp` (his cartoon logo), `cup-chamoy|lechera|hershey|frutal.webp` (one photo per drink style), `x-gomitas|donitas|fruta|coco.webp` (topping photos), `menu.webp` / `menu-big.webp` (official menu board), `chino.webp` (El Chino with cowboy hat), `og.webp`, icons.
- `go/<key>/index.html` — tiny redirect pages. Every outside button links to `go/<key>/` so a link can change in one place without reprogramming NFC tags. Keys: `directions`, `waze`, `instagram`, `tiktok`, `message`.

## Where things live in index.html
- Intro splash (cup filling, toppings dropping, "Toca para entrar"): `#intro`.
- Drink carousel: `const D = [...]` in the `<script>` (name, tag, color, photo, description).
- "Arma tu agua" order builder: `.builder` (size, topping, extras, quantity). The "Pedir" button copies a written order and opens his Instagram DMs.
- Hours / open-now badge: `const OPEN` (minutes since midnight, Sonora time `America/Hermosillo`, 0 = Sunday). Saturday and Sunday 12–5 PM.
- Colors / fonts: CSS variables at the top of `<style>` (`--pink`, `--blue`, `--sun`, `--ink`…). Fonts: Lilita One, Kalam, Nunito.
- `const LIVE = true` rewrites `a[data-go]` links to the `go/` pages.

## Real facts (do not invent anything else)
- Name: Aguas Frescas "El Chino". Instagram @elchino.rc (6K), TikTok @aguaselchino (10.7K followers, 202K likes), Facebook "Elchinorc".
- Location: Av. Tlaxcala y Calle 25, Col. Chula Vista 1, San Luis Río Colorado, Son. (street stand with a canopy). No Google listing yet.
- Hours: Saturdays and Sundays, 12:00–5:00 PM.
- Prices: Vaso chico $50 MXN, Vaso grande $70 MXN.
- New style: topping on top of the lid. Toppings: Lechera, Chocolate Hershey, Chamoy de pulpa. Drink styles on the menu board: Lechera (cremosita), Hershey (chocolate), Chamoy de pulpa (picante · frutal), Frutal (con fruta natural). Extras: gomitas, donitas, fruta, coco rayado "¡y muchos más!".
- Agua flavors change every weekend: ask at the stand or check Instagram stories.
- Slogan: "¿Déjate caer por un agua, no?" · "Más sabor, más diversión en cada vaso ♡". Quote from El Chino: "Neta, machín agradecido con todos ustedes."

## Rules
- Keep it one self-contained `index.html`, mobile-first (perfect at 360–430 px, no horizontal scroll), text in Spanish.
- Never invent flavors, prices, reviews or hours.
