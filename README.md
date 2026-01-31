# chess-data-science

Data science exploration of chess game data, focusing on evaluations, openings, resignations, and piece imbalances. This repository includes data extraction scripts, analysis notebooks, and a short report.

## What’s inside

- `accuracy.ipynb` — accuracy and evaluation-related analysis.
- `openings.ipynb` — opening trends and distributions.
- `resignations.ipynb` — resignation patterns and timing.
- `piece-values.ipynb` — material imbalance and piece value analysis.
- `generateEvaluations.py` — scripts for deriving evaluation data.
- `generateOpenings.py` — scripts for deriving opening data.
- `generatePieceImbalance.py` — scripts for deriving material imbalance data.
- `data/` — expected location for CSV datasets used by the notebooks.
- `report.tex` — short written report with citations (`references.bib`).

## Quick start

1. Create and activate a Python virtual environment.
2. Install common data-science dependencies (e.g., `pandas`, `numpy`, `matplotlib`, `seaborn`, `jupyter`).
3. Launch Jupyter and open a notebook:

```bash
jupyter lab
```

## Data

The original CSV files are not included in this repository. Place the required CSVs in `data/` (or re-generate them using the scripts) before running the notebooks.

## Notes

- Notebooks are intended to be run independently; start with the one you care about.
- The scripts are small utilities used to generate or reshape data for analysis.
