# Diccionario — `ecommerce.DB`

Granularidad: **evento de producto**. Un pedido real son varias filas `purchase` de la misma `user_session`.

Periodo: 2019-10 → 2020-02. Tablas: `2019-Oct`, `2019-Nov`, `2019-Dec`, `2020-Jan`, `2020-Feb`.

Origen: REES46 / Open CDP, tienda de cosmética de tamaño medio.

| Campo | Rol de negocio | Trampa |
|---|---|---|
| `event_time` | Cuándo (UTC). Tendencia, hora, festivos. | No es zona del comprador. |
| `event_type` | `view` / `cart` / `remove_from_cart` / `purchase` | No hay `begin_checkout`. |
| `product_id` | SKU del log | Es el identificador de recorte/recomendación. |
| `category_id` | Categoría interna | Usar esta, no asumir nombres. |
| `category_code` | Taxonomía textual si existe | Suele faltar; no es el catálogo. |
| `brand` | Marca | Nulos frecuentes. |
| `price` | Precio del ítem en el evento | Sin moneda documentada. Sin coste. |
| `user_id` | Visitante persistente del dataset | No es DNI. RFM por este campo. |
| `user_session` | Sesión (se renueva tras pausa larga) | Unidad de “visita” y de “pedido” proxy. |
| `index` | Residuo de carga | No es clave de negocio. |

## Eventos ↔ GA4 (P1)

| Aquí | GA4 Help | Significado |
|---|---|---|
| `view` | `view_item` | Vio ficha. |
| `cart` | `add_to_cart` | Añadió. |
| `remove_from_cart` | `remove_from_cart` | Sacó. |
| `purchase` | `purchase` (línea de ítem) | Compró **ese** producto. |

## Lo que hay que fabricar (no viene)

| Concepto del brief | Receta mínima |
|---|---|
| Sesión con compra | `user_session` con ≥1 `purchase` |
| Pedido / AOV | agrupar `purchase` por `user_session` |
| Abandono carrito | sesiones con `cart` y 0 `purchase` |
| RFM | última purchase, nº pedidos, suma `price` por `user_id` |
| Conversión | escribir la fórmula en la celda **antes** del `groupby` |

## Calidad (comprobar, no asumir)

Duplicados de evento, `price` ≤ 0, `user_session` nulo, `purchase` sin `cart` previo, un mismo ítem view+cart+purchase en milisegundos. Hasta no pasar calidad, no hay insight de CRO.
