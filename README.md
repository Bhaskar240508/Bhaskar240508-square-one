# Square One: Chess Elo Prediction

**Name:** <Bhaskar Jain>
**Roll number:** <260122013>

## Approach (Task 1)
- EDA of dtypes, disguised nulls, duplicates and rating sentinels.
- Cleaning: provisional `?` removal, sentinel filtering, deduplication by `game_id`, format normalisation, move counts rebuilt from UCI.
- Features: openings, captures, checks, castling timing, piece activity, game phase.
- Sequence encoding: out-of-fold TF-IDF + Ridge predictions.
- Model: CatBoost (MAE loss), one model per colour, seed 42.

Validation MAE: <166>

## Run
Place the three CSVs in a folder, set `DATA_DIR` to it, and run `task1/solution.ipynb` top to bottom.
