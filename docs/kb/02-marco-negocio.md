# Marco de negocio — ecommerce CRO (este tipo de caso)

Válido para un log de eventos de tienda. Este caso es cosmética, oct-2019 → feb-2020.

## Las 3 únicas formas de subir el negocio (brief)

1. **Más clientes** = más visitas × mayor conversión.
2. **Más frecuencia** = los mismos compran más veces.
3. **Mayor ticket** = más unidades o más caro en la misma compra.

CRO, aquí, es accionar esas tres palancas. No es solo el botón del checkout.

## Journey que el brief describe vs lo que el log ve

| Etapa del brief | ¿Está en el fichero? |
|---|---|
| Paid / orgánico / directo | No (no hay canal) |
| Views de producto | Sí (`view`) |
| Añadir al carrito | Sí (`cart`) |
| Quitar del carrito | Sí (`remove_from_cart`) |
| Compra | Sí (`purchase` a nivel ítem) |
| Checkout (pasos, pago, guest) | No |
| Cross-sell / recomendación | Se **construye** (no viene hecha) |
| Retargeting / email | No |

## KPIs del brief — cómo se operan aquí

| KPI | Definición operativa en este log | Cuidado |
|---|---|---|
| Visitas / views | Conteos de `view` o de sesiones con `view` | Decir cuál. |
| Conversión | Compras / visitas, **con unidades escritas** | Evento ≠ sesión ≠ usuario. |
| Frecuencia | Nº de sesiones (o días) con `purchase` por `user_id` | Ventana de 5 meses. |
| Ticket medio | Suma de `price` de `purchase` / nº de **pedidos** | Pedido ≈ `user_session` con purchase, no la fila. |
| Tasa abandono carrito | Sesiones con `cart` y sin `purchase` | No `remove/cart`. |
| LTV | Etiquetar como histórico o como modelo futuro | Sin margen ni horizonte largo. |
| CPA | **No calculable** | Hueco. |
| AOV | = ticket de pedido | Ver ticket medio. |
| Churn | Inactividad desde última purchase | No contractual. |

## Palancas operativas (brief)

- **Customer journey:** dónde se cae el funnel que sí se observa.
- **Clientes:** RFM (Hughes: quintiles independientes → 125 celdas) para campañas distintas.
- **Productos:** qué se ve y no se compra; qué se saca del carrito; qué se recomienda junto.

## Cosmética (solo lo que se puede afirmar)

Es un ecommerce de cosmética de tamaño medio (origen REES46). Hábitos típicos del vertical (reposición, sets, marca) son **hipótesis** hasta verlas en el log. No usar conversión “media de beauty” de un blog.

## Contexto de mercado (P1, no del cliente)

CNMC: comercio electrónico en España 114.800 M€ en 2025 (+20,6 % vs 2024); nota 3 jul 2026. Sirve para “el sector no está plano”; **no** explica la evolución plana de **esta** tienda en 2019–2020.
