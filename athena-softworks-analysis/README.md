# Athena Softworks — Market Research Analysis

A full marketing analytics project for Athena Softworks, a video game company deciding which of three games to launch and at what price. The analysis covers customer segmentation, pricing optimization, and market share simulation using survey data from 300+ gamers.

---

## Project Overview

Athena Softworks is evaluating three candidate games — **Warrior Guild**, **Seraph Guardians**, and **Evercrest** — and needs data-driven answers to:
- Who are the target customer segments?
- What is the revenue-maximizing price point for each game?
- Which game should they launch, and for whom?

---

## Repository Structure

```
athena-softworks-analysis/
├── README.md
├── data/
│   ├── Athena_survey_data.csv        # Raw survey data (n=300+)
│   └── athena_with_segments.csv      # Processed data with cluster labels
├── notebooks/
│   ├── Part3_Segmentation_v3.ipynb   # Factor analysis + K-means clustering
│   ├── Part4_Pricing.ipynb           # Gabor-Granger pricing + revenue projections
│   └── Part5_MarketShare.ipynb       # Market share simulation
├── report/
│   ├── Athena_Softworks_Analysis.pdf # Full written analysis
│   └── Athena_details.pdf            # Project brief and background
└── requirements.txt
```

---

## Analysis Pipeline

### Part 3 — Customer Segmentation
- **Factor Analysis**: Reduced 40 survey items (importance, enjoyment, frequency) into 11 interpretable motivational factors (e.g., Fantasy & Immersion, Strategy & Mastery, Action & Destruction)
- **K-Means Clustering**: Identified 4 distinct gamer segments from factor scores
- **Profiling**: Crosstabs and regression to characterize each segment by gender, age, and income

### Part 4 — Pricing Analysis
- **Gabor-Granger Method**: Computed willingness-to-pay curves for each game
- **Revenue Optimization**: Identified revenue-maximizing price per game
- **Segment Interest**: Regression of max price on cluster dummies to identify high-value segments
- **Revenue Projections**: Net revenue after Steam's tiered cut, royalties, dev costs, and fixed costs (assumes 30% conversion, 10M addressable market)

### Part 5 — Market Share Simulation
- **Aggregate Rankings**: Compared all 6 games by average preference rank
- **First-Choice Simulation**: Simulated market share among Athena's 3 games
- **Segment-Level Analysis**: Identified which segment prefers which game

---

## Tools & Libraries

| Tool | Purpose |
|------|---------|
| Python 3 | Core language |
| pandas, numpy | Data manipulation |
| scikit-learn | PCA, K-Means clustering |
| factor_analyzer | Factor analysis, KMO & Bartlett tests |
| statsmodels | OLS regression |
| matplotlib, seaborn | Visualizations |
| scipy | Chi-squared tests, hierarchical clustering |

---

## How to Run

1. Clone the repo and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the notebooks in order:
   ```
   Part3_Segmentation_v3.ipynb  →  Part4_Pricing.ipynb  →  Part5_MarketShare.ipynb
   ```
   > Part 3 generates `athena_with_segments.csv`, which Parts 4 and 5 depend on.

3. Input data (`Athena_survey_data.csv`) and notebooks should be in the same working directory, or update the `read_csv` paths accordingly.

---

## Key Findings

- **4 gamer segments** identified: competitive PvP players, story-driven explorers, casual socializers, and progression-focused grinders
- **Revenue-maximizing prices** vary by game (~$42–$74 depending on the title)
- **Warrior Guild** shows the broadest appeal; **Evercrest** skews toward high-income narrative-focused players
- Segment-level pricing strategy can meaningfully increase projected net revenue

---

## Data

The survey instrument covers 40 items across three dimensions:
- `imp.*` — importance ratings for game features (7-point scale)
- `enj.*` — enjoyment of game activities (7-point scale)
- `freq.*` — frequency of in-game behaviors (7-point scale)

Plus Gabor-Granger pricing data (`gg.maxprice`) and rank-order preferences for 6 games.
