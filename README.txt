# GOLD Insurance or Drag? (2001–2024)

Reproducible workflow to analyze gold’s role in a Euro-area portfolio and regenerate all charts used in the slide deck.

## What this repo contains
- Notebook/code to build the annual dataset (2001–2024)
- Portfolio construction (60/40 and 80/20 families, with 0–10–20% gold)
- Figure generation (exports PNG + SVG to `output/figures/`)
- Aggregated tables to `output/tables/`

## Data (not redistributed)
This repository does **not** redistribute proprietary raw data files (e.g., MSCI ACWI).
You must obtain the original datasets from the providers and place them in `data/raw/`.

Expected filenames in `data/raw/`:
- `LBMA-gold_M-gold_M_EUR_AM_AVG.csv`
- `Bond Euro Area – 10Y benchmark yield (ECB).csv`
- `Inflation Euro Area – HICP (% yoy, mensile).csv`
- `892400 - MSCI ACWI Index  - FULL - 1998-12-31 - 2025-12-04  - Monthly.xlsx`

## Setup
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
