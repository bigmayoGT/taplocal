# Bendito Café
Mobile NFC / QR landing page at https://bigmayogt.github.io/taplocal/benditocafe/. Deploy the folder directly with GitHub Pages. The HTML includes all styles and scripts. Google Fonts is the only external page dependency.

## Product images
Each transparent 900 × 1125 WebP in `img/drinks/` is scaled proportionally onto a shared baseline. Cards without a dedicated photograph reuse the closest category photo. The detail sheet reuses the selected card’s image and original alt text.

| Filename | Menu cards and detail sheet | Other uses |
| --- | --- | --- |
| latte-caramel-macchiato.webp | Caramel macchiato | Hero #1, Review group, Open Graph composite |
| latte-vainilla.webp | Vainilla, White mocha, Chai | — |
| latte-mocha.webp | Mocha, Espresso | — |
| latte-pistachio.webp | Pistachio latte | — |
| latte-brown-sugar.webp | Brown sugar shaken | — |
| matcha-coco.webp | Bendito matcha coco, Matcha cloud, Pistachio matcha | Hero #2, Review group, Open Graph composite |
| matcha-mango.webp | Mango matcha | — |
| matcha-strawberry.webp | Strawberry matcha, Berries matcha | Hero #5 |
| frappe-caramelo.webp | Mango, Fresa, Caramelo, Mazapán | — |
| frappe-oreo.webp | Oreo, Mocha | Hero #3, Review group, Open Graph composite |
| frappe-taro.webp | Taro | — |
| fresas-con-crema.webp | Fresas con crema | Hero #4 |
| cafe-caliente-capuchino.webp | Americano, Capuchino, Chocolate abuelita | Hero #6 |

## Maintenance
- Hero order, category index, display text and glow color live on the six `.slide` elements. Keep carousel list buttons in the same order.
- Edit menu items inside each `.board`. The sheet reads the button title, photo and description. The arrow buttons cycle through that category.
- Keep `img/menu.webp` and `img/menu-big.webp` for the full menu viewer, `img/og.webp` for sharing, and both icons.
- Each external action carries a working destination and a `data-go` key. With `const LIVE = true`, the page rewrites it to `go/<key>/` and preserves the query string. Routes: directions, waze, review, instagram, message.
- The badge and today highlight use America/Phoenix. If hours change, update `service`, `paint`, the hours table and the openingHoursSpecification in JSON-LD together.
- Temporary hours from Instagram: Thursday–Monday, 2–8 PM. Google lists Thursday–Sunday, 9 AM–2 PM. Confirm with owner. Address in use: 3827 N 59th Ave, Phoenix, AZ 85031 (Instagram lists 85033). No published prices.
