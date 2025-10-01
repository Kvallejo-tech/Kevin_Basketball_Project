# Can You Build a Championship NBA Team? (Python)

A clean, resume-ready Python pipeline exploring which team stats predict **Wins**.

## What this project does
- Loads team-level per-game stats (2016–17 to 2022–23; COVID seasons excluded).
- EDA with clear plots (Wins distribution; key box-score stats).
- Linear & Ridge regression to predict **Wins** with evaluation metrics.
- Saves publication-quality figures to `figures/`.

## Files
- `nba_wins_eda_model.ipynb` — polished Jupyter notebook (Python).
- `src/train_model.py` — command-line script to reproduce results.
- `requirements.txt` — minimal dependencies.
- `figures/` — plots saved here.
- `data/team_dat.csv` — place your dataset here (see expected columns).

## Expected columns
Team, Season, Wins, Field_Goals, Threes_Made, Free_Throws, Assists, Rebounds, Turnovers, Steals, Blocks, Fouls

## Quickstart
```bash
pip install -r requirements.txt
python src/train_model.py --csv data/team_dat.csv --outdir figures
```