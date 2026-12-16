# PodiumIQ

Predicts each driver's probability of finishing on the podium (top 3) in a Formula 1 race, using historical results and the official starting grid.

## How it works
- 14 features covering grid position, recent team and driver form, and circuit history
- Chronological split: train 2018–2022, validation 2023–2024, test 2025–2026
- Compares Logistic Regression, Random Forest and HistGradientBoosting, and picks the lowest validation log loss
- Refits the selected model on all data before predicting

## Results
Selected model: HistGradientBoosting (learning rate 0.03, depth 2, 200 iterations)

| Metric | Validation | Test |
|---|---|---|
| Log loss | 0.2256 | 0.1982 |
| ROC AUC | 0.9305 | 0.9467 |
| F1 score | 0.6617 | 0.7021 |
| Correct podium drivers per race (of 3) | 2.00 | 2.09 |

## Run it
1. `pip install -r requirements.txt`
2. Put `f1_historical_data.csv` in the project folder.
3. `jupyter notebook podiumIQ_final.ipynb` and run all cells.

To predict another race, change `predict_upcoming_race(2026, 20)` in the last cell. The official starting grid must already be available through FastF1.
