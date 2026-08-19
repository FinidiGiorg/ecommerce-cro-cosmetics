# Agentes — Caso 3 Ecommerce cosmética (CRO)

Consultoría sobre log de eventos: insights + acciones CRO (visitas, conversión, ticket) y activos RFM / recomendador.

## Rol

El **especialista de negocio** (skill `especialista-ecommerce-cro`) se comprueba **primero**. El analista pica notebooks después.

## Orden

1. Agente → `.cursor/skills/especialista-ecommerce-cro/SKILL.md`
2. Fuentes → `docs/kb/00-prioridad-fuentes.md`
3. Preguntas al especialista → `docs/kb/01-preguntas-al-especialista.md`
4. Marco / anti-alucinación / bibliografía / diccionario → `docs/kb/02` … `05`
5. Dato → `datos/brutos/ecommerce.DB`

## Invocación

- *“Pregunta al especialista: …”*
- *“Usa el skill especialista-ecommerce-cro y …”*
- `@docs/kb/00-prioridad-fuentes.md` + pregunta concreta

## Reglas de oro

- Facturación sí; margen, CPA y checkout **no** están en el fichero.
- Abandono de carrito ≠ `remove_from_cart / cart`.
- `purchase` es línea de ítem; el pedido se agrupa por sesión.
- No usar el `informe_ejecutivo.md` actual como hallazgo.
- No abrir soluciones Kaggle hasta 3–5 hallazgos propios escritos.

## Idioma

Español de España.
