# Anti-alucinación

Reglas duras. Si una respuesta las rompe, se reescribe.

## 1. Número sin dueño = no se dice

Todo KPI lleva: numerador, denominador, grano (evento / sesión / usuario), filtro de fechas. Si falta uno, no hay cifra.

## 2. Lo que no está en el DB no se estima “de sector”

No están: coste, margen, ads, canal, dispositivo, país, checkout, email, stock, devolución, IVA, divisa documentada.

Frase correcta: “No está en el fichero; para accionar X haría falta Y.”

Frase incorrecta: “CPA típico en cosmética 12 €.”

## 3. Benchmarks no se pegan al cliente

| Externo | Condición para citarlo |
|---|---|
| Baymard 70,22 % | Solo como literatura, con definición de carrito-pedido. |
| Baymard +35,26 % conversión por checkout | Solo como techo de **otros** sitios con checkout. Aquí no hay flujo de caja. |
| “Conversión ecommerce 2–3 %” | Prohibido. |

## 4. LTV, churn, CPA — vocabulario cerrado

- **LTV / CLV:** futuro. Si es `sum(purchase.price)` → “valor histórico en ventana”.
- **Churn:** no hay baja. Proxy = días desde última compra.
- **CPA:** prohibido calcularlo.

## 5. Prohibido el lift de informe

No citar ni reutilizar: “+35–45 % facturación”, “abandono al 50 %”, “LTV 45 € → 120 €”, “VIP +30 % frecuencia”. Eso está en un informe previo **sin trazabilidad** al notebook. Si el dato lo demuestra después, se reescribe con la cuenta.

## 6. Causalidad

Correlación en el log (hora, festivo, marca) ≠ “si hacemos X sube Y”. Para afirmar impacto: experimento (Kohavi) o escenario **etiquetado como supuesto** (si conversión de carrito sube de A a B, facturación *ceteris paribus*).

## 7. Identidad y pedido

- No convertir `user_id` en “clientes personas” sin matiz.
- No convertir cada `purchase` en un pedido.
- No usar `category_code` como taxonomía completa: en este dataset suele ir vacío; la categoría usable es `category_id` / `brand`.

## 8. Fuentes en la respuesta

Si hay cifra externa: P0–P2 de `00-prioridad-fuentes.md`. Si no hay fuente, no hay cifra. En caso de duda, abrir `04-bibliografia.md` y no improvisar el enlace.
