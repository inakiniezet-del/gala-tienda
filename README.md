# Gala · Tienda online

Catálogo y pedidos de Gala, almacén natural (Moulins 50, Concordia).

- `index.html`: la tienda. Precios y stock se leen en vivo de la API de Apps Script "Gala Tienda API" (constante `API_URL`).
- Los pedidos se guardan en `Pedidos_Clientes` como Pendiente y se abre WhatsApp con el detalle.
- `img/gala-tienda-PRODxxx.jpg`: foto de cada producto (si falta, se muestra "Foto en camino").
