# Prioridad de fuentes (primer chequeo)

El agente lee esto **antes** de contestar, citar un benchmark o proponer una acción CRO.

Si una cifra no cabe en este orden, **no se usa**. Se escribe el hueco.

---

## P0 — El caso (manda siempre)

Lo que hay en el repo y en el dato. Si choca con un paper o un benchmark, gana el caso.

| Fuente | Para qué |
|---|---|
| `proyecto-objetivos.md` | Objetivo, palancas, KPIs, entidades, preguntas semilla |
| `01_Diseño del proyecto.ipynb` | Mismo brief + customer journey |
| `datos/brutos/ecommerce.DB` | Hechos. Oct 2019–Feb 2020. Eventos. |
| Diccionario local `docs/kb/05-diccionario.md` | Qué es cada campo **aquí** |
| Notebooks propios con output | Única fuente de números del negocio |

No hay coste, margen, ads, checkout, email ni devoluciones en el fichero. Eso no se inventa.

---

## P1 — Organismos oficiales y documentación de producto

Definiciones y mercado. No sustituyen al dato del caso.

| Fuente | Uso permitido | Uso prohibido |
|---|---|---|
| [CNMC / CNMCData — comercio electrónico](https://data.cnmc.es/comercio-electronico/conjuntos-de-datos/conjuntos-de-datos) | Contexto de mercado ES (volumen, transacciones, CNAE). Citar fecha de publicación. | Trasplantar el crecimiento del sector al cliente. |
| [Google Analytics Help — eventos ecommerce](https://support.google.com/analytics/answer/9267735) | Nombres y sentido de `view_item`, `add_to_cart`, `remove_from_cart`, `purchase`. | Copiar “conversion rate de GA4” sin decir si es sesión o usuario. |
| [GA4 — configurar eventos ecommerce](https://support.google.com/analytics/answer/12200568) | Distinguir evento vs ítem vs transacción. | Tratar cada fila `purchase` como un pedido sin agrupar sesión. |
| INE / Eurostat | Solo si se pide contexto macro. | KPI del funnel del cliente. |

---

## P2 — Investigación primaria (instituto o paper)

Método, no cifra mágica. Siempre: autor, año, **definición del numerador/denominador**.

| Fuente | Uso permitido | Uso prohibido |
|---|---|---|
| [Baymard Institute — cart abandonment](https://baymard.com/lists/cart-abandonment-rate) | Orden de magnitud **de la literatura** (~70 % medio de 50 estudios; definición: carritos que no acaban en pedido). | Decir que “nuestro abandono es 70 %” si medimos `remove/cart` o `1 − purchase/cart` a nivel evento. |
| [Baymard — checkout usability](https://baymard.com/research/checkout-usability) | Hipótesis de palanca (formularios, guest checkout). | Prometer +35 % de conversión: es su hallazgo en sitios grandes con checkout auditable; **aquí no hay checkout**. |
| Hughes, RFM (quintiles 5×5×5) | Cómo puntuar Recency / Frequency / Monetary. | Confundir celda RFM con LTV. |
| Fader & Hardie (CLV) | LTV = valor **futuro** descontado. Distinto de gasto histórico. | Llamar LTV a `sum(price)` de 5 meses. |
| Sarwar et al. 2001 (item-item CF) | Lógica del recomendador de este caso. | Garantizar lift de ticket sin evaluación. |
| Kohavi, Tang, Xu (2020) | Un A/B es lo que establece causalidad. | Vender un % de impacto CRO sin experimento. |

---

## P3 — Practicantes con método propio (secundario)

CXL, Shopify Plus, NN/g: solo si el artículo **mide** y declara muestra. Sirven para hipótesis de palanca, no para rellenar un informe.

---

## P4 — No es fuente de cifra

- Blogs que reciclan Baymard/Statista sin ficha.
- “La conversión media del ecommerce es 2–3 %”.
- Wikipedia como definición de KPI.
- El fichero `entregables/informes/informe_ejecutivo.md` **actual**: mezcla palancas del brief con lifts (35–45 %, VIP 15–20 %, etc.) que **no** salen del dato. No citarlo como hallazgo.
- Soluciones públicas del dataset REES46/Kaggle **antes** de 3–5 hallazgos propios escritos.

---

## Cómo citar (obligatorio)

Formato: *fuente, qué mide, fecha o año, por qué aplica / por qué no*.

Ejemplo válido: “Baymard agrega 50 estudios de abandono de **pedido**; media 70,22 %. En este caso el equivalente hay que calcularlo por **sesión con cart y sin purchase**; no usar `remove_from_cart/cart`.”

Ejemplo inválido: “El abandono de carrito del sector cosmética es del 70 %.”
