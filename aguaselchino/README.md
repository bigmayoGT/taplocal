# Aguas Frescas El Chino

Página móvil del puesto en Av. Tlaxcala y Calle 25, Col. Chula Vista 1, San Luis Río Colorado, Sonora. Para NFC y QR, usa https://bigmayogt.github.io/taplocal/aguaselchino/.

## Publicación y contenido

Publica esta carpeta completa con GitHub Pages. El archivo index.html contiene el HTML, CSS y JavaScript. Solo las tipografías se solicitan a Google Fonts. Los archivos de img/drinks son WebP con transparencia para los siete sabores, la comparación ilustrativa de tamaños y los cuatro extras. Las fotos cup-*.webp corresponden a los cuatro estilos de la carta original. La imagen social mide 1200 × 630.

Los sabores ilustrados provienen del cartel de la Feria del Algodón. Su disponibilidad cambia cada fin de semana. Los estilos Lechera, Hershey, Chamoy de pulpa y Frutal se muestran aparte. El vaso chico cuesta $50 MXN y el grande $70 MXN. El total del pedido multiplica tamaño por cantidad. El cliente confirma disponibilidad y extras por mensaje.

## Mantenimiento

Los nombres y colores del carrusel están en menu.flavors. Las preparaciones están en menu.styles. Al cambiar la carta, actualiza también las tarjetas HTML y las opciones del formulario. El estado abierto o cerrado usa America/Hermosillo, sábados y domingos de 12:00 a 17:00. Conserva los mismos horarios en los datos estructurados y en la sección de ubicación.

Los enlaces usan un href real y data-go. Con const LIVE = true apuntan a go/directions/, go/waze/, go/instagram/, go/tiktok/ y go/message/. Para cambiar destinatarios, actualiza el redirect y el href de respaldo. El botón de pedido copia la selección y abre el mensaje de Instagram. Si el navegador bloquea el portapapeles, deja el pedido disponible en una caja de texto.
