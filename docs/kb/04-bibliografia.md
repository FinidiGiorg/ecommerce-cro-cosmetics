# Bibliografía (canónica)

Solo fuentes de P1–P2. Fecha de consulta de enlaces web: 17 ago 2026. El agente no añade blogs.

## El caso y el dato

- Brief: `proyecto-objetivos.md`, `01_Diseño del proyecto.ipynb`.
- Dataset: [REES46 — Cosmetics behavior events, Oct 2019–Feb 2020](https://rees46.com/en/datasets). Recogido vía Open CDP. Espejo habitual: Kaggle *eCommerce Events History in Cosmetics Shop* (mkechinov).
- Esquema de eventos alineable con [GA4 recommended events](https://support.google.com/analytics/answer/9267735): `view` ≈ `view_item`, `cart` ≈ `add_to_cart`, `remove_from_cart`, `purchase`.

## Mercado (oficial)

- CNMC (3 jul 2026): [comercio electrónico España 2025, 114.800 M€](https://www.cnmc.es/prensa/comercio-electronico-20260703).
- Microdatos / series: [CNMCData — comercio electrónico](https://data.cnmc.es/comercio-electronico/conjuntos-de-datos/conjuntos-de-datos) (nota metodológica en el propio portal).

## Definiciones de medición

- [GA4 Recommended events](https://support.google.com/analytics/answer/9267735) — cuándo dispara cada evento.
- [GA4 Set up ecommerce events](https://support.google.com/analytics/answer/12200568) — evento vs ítem.
- [GA4 Ecommerce scopes](https://support.google.com/analytics/answer/12947610) — transacción vs línea.

## CRO / checkout (investigación primaria)

- Baymard Institute: [Cart abandonment rate statistics](https://baymard.com/lists/cart-abandonment-rate) — media 70,22 % sobre 50 estudios; **definición de pedido**.
- Baymard Institute: [Checkout usability research](https://baymard.com/research/checkout-usability) — guidelines de flujo; el +35,26 % es su estimación en sitios grandes con checkout, no un KPI de este cliente.

## Clientes: RFM y valor

- Arthur M. Hughes — RFM por quintiles independientes (125 celdas). Texto de referencia: [Making Your Database Pay Off Using RFM](https://rfm.migmar.com/2010/03/28/making-your-database-pay-off-using-recency-frequency-and-monetary-analysis-by-arthur-middleton-hughes/).
- Miglautsch, J. — *Thoughts on RFM Scoring* (Journal of Database Marketing). Recency suele ser la palanca más predictiva. PDF: [jrmrfm.pdf](https://rfm.migmar.com/wp-content/uploads/2023/05/jrmrfm.pdf).
- Fader, Hardie — CLV = valor **futuro** descontado; distinto de rentabilidad histórica. Tutorial: [Probability models for customer-base analysis](https://brucehardie.com/talks/ho_cba_tut_art_13.pdf). Paper: Fader & Hardie (2009), *Journal of Interactive Marketing*.
- Fader, Hardie, Lee (2005) — *RFM and CLV: Using Iso-Value Curves*, JMR. RFM como resumen suficiente para modelos de repetición, no como el LTV mismo.

## Recomendación

- Sarwar, Karypis, Konstan, Riedl (2001). *Item-based collaborative filtering recommendation algorithms*. WWW 2001. DOI [10.1145/371920.372071](https://doi.org/10.1145/371920.372071). PDF GroupLens: [Item-Based-WWW-2001.pdf](https://grouplens.org/site-content/uploads/Item-Based-WWW-2001.pdf). Es la familia del recomendador item-item de este caso.

## Causalidad / experimentación (CRO serio)

- Kohavi, R., Tang, D., Xu, Y. (2020). *Trustworthy Online Controlled Experiments*. Cambridge University Press. [DOI 10.1017/9781108653985](https://doi.org/10.1017/9781108653985). OEC ≠ “la métrica que más sube”; revenue sola suele ser mala OEC.

## Cómo usar esta lista

1. Definir el KPI con GA4 + diccionario local.
2. Contrastar abandono/checkout solo con Baymard **si** el grano coincide.
3. Segmentar con Hughes; no venderlo como CLV (Fader).
4. Recomendar con Sarwar; medir efecto después (Kohavi) o como supuesto.
