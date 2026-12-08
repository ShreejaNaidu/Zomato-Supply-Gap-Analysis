# Zomato Bangalore — Supply & Quality Gap Analysis

Exploratory analysis of **51,717 restaurant listings across 17 attributes** identifying where supply growth has outpaced service quality in the Bangalore market.

**Tech:** Python · pandas · NumPy · Matplotlib

---

## Questions

1. **Where is the online-ordering gap?** How many well-rated restaurants have not enabled online ordering — an addressable conversion opportunity.
2. **Which listings are churn risks?** High visibility paired with poor ratings, where a bad experience reaches a large audience.
3. **Where is supply densest, and does quality keep up?**

---

## Findings

### 1. The best-rated restaurants are the least converted

**41% of high-rated restaurant brands (4.0+) have not enabled online ordering** — 583 of 1,400.

More importantly, the share *rises* with rating: the better a restaurant is regarded, the less likely it is to offer online ordering. That inverts the usual assumption that weak listings are the ones missing features, and it identifies the platform's cleanest conversion opportunity — demand is already proven, only the channel is absent.

### 2. 122 listings are highly visible but poorly rated

Applying **votes ≥ 500** (visibility proxy, well above the median) and **rating < 3.5**, 122 listings surface frequently while delivering a weak experience — the highest-leverage targets for quality intervention.

### 3. BTM is the densest zone and rates below average

| | Value |
|---|---|
| BTM listings | **5,124** (highest in Bangalore) |
| BTM average rating | 3.57 |
| City average rating | 3.70 |
| Difference | **−0.13** |

Supply growth in BTM has outrun service quality — the clearest case in the dataset of density without a matching quality floor.

---

## A note on method

The dataset stores **listings, not restaurants**. Each restaurant appears once per category it is listed under (Buffet, Delivery, Dine-out, etc.), so a single outlet can occur 6–8 times.

Metrics are therefore reported on three explicit bases, because the answer changes materially between them:

| Basis | Count | High-rated (4.0+) without online ordering |
|---|---|---|
| Raw listings | 41,665 rated | 32.5% |
| Unique outlets (name + location) | 9,249 | 36.8% |
| **Unique brands (name)** | **6,649** | **41.6%** |

The headline 41% is measured on the **unique-brand** basis, which treats a chain as one business rather than counting every outlet and every category listing. On raw listings the figure reads ~33%, because chains that *have* enabled online ordering hold disproportionately more listings.

Every headline figure in the notebook states its basis. Density figures use the full dataset including unrated (`NEW`) restaurants, since density is a supply measure; rating averages necessarily use the rated subset only.

---

## Data cleaning

- **`rate`** arrives as free text — `'4.1/5'`, `'3.9 /5'`, `'NEW'`, `'-'`, or missing. `NEW` and `-` mean *too few reviews to rate*, not *rated zero*, so they become `NaN` and are excluded from rating analysis rather than depressing averages.
- **`approx_cost(for two people)`** carries thousands separators and reads as text; parsed to numeric.
- The two large free-text columns (`reviews_list`, `menu_item`) account for most of the file size and are not used, so they are excluded at read time.

---

## Dataset

[Zomato Bangalore Restaurants](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants) — Kaggle, ~548 MB uncompressed.

**Not included in this repository** (GitHub's file limit is 100 MB). Download `zomato.csv` from the link and place it alongside the notebook.

---

## Running it

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook zomato_bangalore_analysis.ipynb
```

All outputs and charts are pre-rendered in the committed notebook, so it can be read on GitHub without running anything.

---

## Caveats

- Ratings and votes are a **2019 snapshot** — not a time series, so no trend claims are made.
- Vote count is a **proxy** for visibility, not a direct impressions measure.
- Rating metrics describe the rated population (80.6% of listings) only.
