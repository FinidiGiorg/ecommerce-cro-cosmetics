# Ecommerce CRO — Cosmetics Retail Analytics

End-to-end Conversion Rate Optimisation (CRO) analysis on a cosmetics ecommerce event log. Covers funnel analysis, cart abandonment, temporal trends, RFM segmentation, churn modelling, cohort retention and item-item recommendation.

## Problem

Given a 5-month event log from a cosmetics ecommerce (Oct 2019 – Feb 2020), identify the main levers to increase revenue through: more visits, higher conversion, higher ticket and better retention.

## Dataset

SQLite database `ecommerce.db` (~256 MB) — **not committed** (too large for GitHub).

Source: [REES46 / Open CDP — eCommerce Events History](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop).

| Table | Calendar month |
|-------|---------------|
| `2019-Oct` | October 2019 |
| `2019-Nov` | November 2019 |
| `2019-Dec` | December 2019 |
| `2020-Jan` | January 2020 |
| `2020-Feb` | February 2020 |

**Scale:** 2,095,076 events · 448,679 sessions · 163,936 user_ids.

## Notebooks

```
notebooks/intermedios/
├── 01_Conversion_Definicion.ipynb      # Q1 — Official conversion KPI (3.44 %)
├── 02_Abandono_Carrito.ipynb           # Q2 — Cart abandonment (87.1 %)
├── 03_Dropoff_Funnel.ipynb             # Q3 — Funnel drop-off: view → cart
├── 04_Tendencia_Temporal.ipynb         # Q4 — Monthly & daily trends, Black Friday
├── 05_Recompra_Pareto.ipynb            # Q5 — Repeat purchase & revenue concentration
├── 06_RFM_Segmentacion.ipynb           # Q6 — RFM segmentation (quintiles)
├── 07_Churn_Inactividad.ipynb          # Q7 — Churn / BG-NBD model / cohort retention
├── 08_AOV_Ticket_Pedido.ipynb          # Q8 — Average Order Value (40.21 €)
├── 09_Mix_Carrito_vs_Compra.ipynb      # Q9 — Brand mix: removed vs purchased
├── 10_Recomendacion_Item_Item.ipynb    # Q10 — Item-item co-purchase recommender
├── 11_LTV_Valor_3M.ipynb               # Q11 — 3-month cohort value (not CLV)
└── 12_RFM_Recency_Frequency_Monetary.ipynb  # Q12 — Full RFM with business segments

entregables/
└── cuadro_mando_insights.html          # Interactive CRO dashboard
```

## Key Findings

| KPI | Value |
|-----|-------|
| Session conversion | **3.44 %** |
| Cart abandonment | **87.1 %** |
| One-shot buyers | **79.7 %** (1 order only) |
| Repeat buyers | 20.3 % · avg spend 126 € vs 39 € |
| Total revenue (5 months) | **621,327 €** · avg ticket 40.21 € |
| Champions segment (RFM) | ~1,650 IDs · ~38 % of revenue |
| 3M value — Oct cohort | 26 € mean · **median 0 €** |

**Main levers:** (1) reduce view→cart drop-off, (2) increase k=1 repurchase rate (today 9–18 %), (3) win-back "at risk" RFM segment with p(alive) < 0.5.

## Stack

Python · pandas · NumPy · Plotly · Seaborn · Matplotlib · scikit-learn · lifetimes · Jupyter · SQLite

## Setup

```bash
pip install pandas numpy plotly seaborn matplotlib scikit-learn lifetimes jupyter
# Download ecommerce.db from Kaggle and place in datos/brutos/
# Run 01_Conversion_Definicion.ipynb first (generates ecommerce_limpio.pickle)
# Then run remaining notebooks in any order
```
