# Ecommerce CRO — Cosmetics Retail Analytics

**Business analytics case:** end-to-end Conversion Rate Optimisation (CRO) on a cosmetics ecommerce event log. Covers funnel, cart abandonment, temporal trends, RFM segmentation, churn modelling, cohort retention and item-item recommendation.

---

## 📊 Dashboard — Start here

> Open **[`entregables/cuadro_mando_insights.html`](entregables/cuadro_mando_insights.html)** in your browser for the full interactive results: KPIs, funnel, all Q1–Q12 insights and prioritised action plan.

---

## Problem

Given a 5-month event log from a cosmetics ecommerce (Oct 2019 – Feb 2020), identify the main levers to increase revenue through higher conversion, higher ticket and better retention.

## Key Numbers

| KPI | Value |
|-----|-------|
| Session conversion | **3.44 %** |
| Cart abandonment | **87.1 %** |
| One-shot buyers | **79.7 %** (1 order only) |
| Repeat buyers | 20.3 % · avg spend 126 € vs 39 € |
| Total revenue (5 months) | **621,327 €** · avg ticket 40.21 € |
| Champions segment (RFM) | ~1,650 IDs · ~38 % of revenue |
| 3-month value — Oct cohort | 26 € mean · median 0 € |

**Main levers:** (1) reduce view→cart drop-off, (2) increase k=1 repurchase rate (today 9–18 %), (3) win-back "at risk" RFM segment with p(alive) < 0.5.

## Dataset

SQLite database `ecommerce.db` (~256 MB) — **not committed** (exceeds GitHub's 100 MB limit).  
Download from [Kaggle — eCommerce Events History in Cosmetics Shop](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop) and place in `datos/brutos/`.

**Scale:** 2,095,076 events · 448,679 sessions · 163,936 user_ids · Oct 2019 – Feb 2020.

## Notebooks

```
notebooks/intermedios/
├── 01_Conversion_Definicion.ipynb      # Q1 — Conversion KPI (3.44%) + generates pickle
├── 02_Abandono_Carrito.ipynb           # Q2 — Cart abandonment (87.1%)
├── 03_Dropoff_Funnel.ipynb             # Q3 — Funnel drop-off: view → cart
├── 04_Tendencia_Temporal.ipynb         # Q4 — Monthly & daily trends, Black Friday
├── 05_Recompra_Pareto.ipynb            # Q5 — Repeat purchase & revenue concentration
├── 06_RFM_Segmentacion.ipynb           # Q6 — RFM segmentation (quintiles)
├── 07_Churn_Inactividad.ipynb          # Q7 — Churn / BG-NBD model / cohort retention
├── 08_AOV_Ticket_Pedido.ipynb          # Q8 — Average Order Value (40.21 €)
├── 09_Mix_Carrito_vs_Compra.ipynb      # Q9 — Brand mix: removed vs purchased
├── 10_Recomendacion_Item_Item.ipynb    # Q10 — Item-item co-purchase recommender
├── 11_LTV_Valor_3M.ipynb               # Q11 — 3-month cohort value (not CLV)
└── 12_RFM_Recency_Frequency_Monetary.ipynb  # Q12 — Full RFM + business segments

cuadernos/                              # Earlier exploratory drafts
produccion/                             # Production recommender module (recomendador.py)

entregables/
└── cuadro_mando_insights.html          # ← Interactive dashboard (open this first)
```

## Stack

Python · pandas · NumPy · Plotly · Seaborn · Matplotlib · scikit-learn · lifetimes · Jupyter · SQLite

## Setup

```bash
pip install pandas numpy plotly seaborn matplotlib scikit-learn lifetimes jupyter
# Download ecommerce.db from Kaggle → datos/brutos/
# Run 01_Conversion_Definicion.ipynb first (generates ecommerce_limpio.pickle)
# Then run remaining notebooks in any order
```
