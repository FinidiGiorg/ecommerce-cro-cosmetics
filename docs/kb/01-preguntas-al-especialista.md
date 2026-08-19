# Preguntas al especialista (fase 1)

Hazle estas preguntas **antes** de pintar rankings o de copiar un benchmark. Son las de cualquier caso CRO con log de eventos; entre paréntesis, la respuesta para **este** ecommerce de cosmética.

El analista pregunta. El especialista contesta en lenguaje de palanca.

---

## 1. ¿Qué estamos maximizando?

**Pregunta:** ¿Facturación, margen, conversión o LTV?

**Este caso:** **facturación** vía visitas × conversión × ticket (y frecuencia). No hay coste ni ads. El margen no se puede optimizar con el fichero. El LTV del brief es un activo a construir con matices (ver pregunta 6).

## 2. ¿Qué es una “visita”?

**Pregunta:** ¿Hit de página, sesión o usuario?

**Este caso:** el brief llama *views* a las páginas de producto (`event_type = view`). La **sesión** es `user_session`. La conversión del brief (“compras sobre visitas”) hay que **definirla** antes de calcularla: ¿purchase/sesión, purchase/view, o usuarios compradores/usuarios?

Hasta que no esté escrita la definición, no se compara con GA4 ni con “el sector”.

## 3. ¿El abandono de carrito es el de Baymard?

**Pregunta:** ¿Carritos de sesión que no compran, líneas quitadas, o 1 − purchase/cart?

**Este caso:** Baymard mide **pedidos no completados** sobre carritos iniciados (media 70,22 % en 50 estudios). Aquí hay eventos `cart`, `remove_from_cart` y `purchase`. `remove/cart` **no** es abandono de carrito. El proxy más cercano: sesiones con al menos un `cart` y cero `purchase`.

## 4. ¿Se puede calcular el CPA?

**Pregunta:** ¿Hay gasto de captación?

**Este caso:** no. Paid ads están en el *journey* del brief, no en las tablas. Sin impresiones ni coste, CPA y ROAS son hueco. Palanca “más visitas” se mira por volumen y mix temporal del log, no por eficiencia de media.

## 5. ¿Cliente = persona?

**Pregunta:** ¿`user_id` es un humano?

**Este caso:** ID persistente del dataset REES46. Sirve para RFM y recomendador. No afirmar “N clientes únicos” como personas físicas (cookie, dispositivo, cuenta). Pareto y recurrencia van por `user_id` y se etiquetan así.

## 6. ¿Eso que llamamos LTV lo es?

**Pregunta:** ¿Valor futuro o caja ya cobrada?

**Este caso:** 5 meses, setting **no contractual** (el cliente no avisa al irse). Fader & Hardie: CLV es valor **futuro** descontado. `sum(price)` de `purchase` es **valor histórico observado**. Se puede entregar como “gasto en ventana”; no como LTV a 12 meses. Churn del brief = proxy de inactividad, no baja de contrato.

## 7. ¿Hay ticket medio de pedido o de línea?

**Pregunta:** ¿AOV de transacción o precio de evento purchase?

**Este caso:** cada fila `purchase` es un **ítem comprado**, no un pedido. El AOV del brief exige agrupar por `user_session` (o por usuario-día). Si no se agrupa, se infla el número de “compras” y se deprime el ticket.

## 8. ¿Qué hay que entregar el lunes?

**Pregunta:** ¿Lista de emails, recorte de catálogo, o reglas de recomendación?

**Este caso:** acciones CRO **ancladas a un número del log**, en este orden de palanca:

1. Conversión del funnel que sí se ve (view → cart → purchase; abandono de sesión).
2. Frecuencia / reactivación por celdas RFM (quién ya compró).
3. Ticket: mix de producto + recomendación item-item (quién compra qué junto).

Sin checkout en el dato, “pasar de 4 pasos a 2” es hipótesis de diseño, no hallazgo.

---

Si en un caso futuro hay margen, ads o checkout, **rehaz esta ficha**. El error clásico es arrastrar el Profit de Superstore o el 70 % de Baymard a este log.
