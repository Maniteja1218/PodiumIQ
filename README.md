# 🏎️ PodiumIQ – Formula 1 Podium Probability Prediction

PodiumIQ is a machine learning project that predicts the probability of each Formula 1 driver finishing on the podium (Top 3) in a race, given the starting grid of that race.

The project uses historical Formula 1 race data to identify patterns in driver performance, constructor performance, qualifying grid positions and circuit characteristics.

## 🧠 Machine Learning Models

PodiumIQ compares the following algorithms:

- Logistic Regression
- Random Forest Classifier
- Histogram-based Gradient Boosting

The best model is selected using validation Log Loss.

## 📊 Model Evaluation

The models are evaluated using:

- Log Loss
- Brier Score
- ROC AUC
- PR AUC (Average Precision)
- Accuracy
- Precision
- Recall
- F1 Score
- Top-3 Hits per Race

The dataset is divided chronologically:

| Dataset | Seasons |
|---|---|
| Training | 2018–2022 |
| Validation | 2023–2024 |
| Testing | 2025–2026 |

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib
