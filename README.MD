# Predicting Song Loudness

## Aim

Develop a Lasso regression model to predict song loudness based on
its audio features and identify the three most influential features.

## Dataset

The dataset was obtained from [Spotify](https://www.spotify.com).

It contains 1,000 records with 11 features and one target variable.

### Features

- popularity
- acousticness
- danceability
- duration_ms
- energy
- instrumentalness
- liveness
- genre
- speechiness
- tempo
- valence

### Target Variable

- loudness

## Technologies

- Python 3.11
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Environment Setup

Create and activate a dedicated Conda environment:

```bash
conda create -n song-loudness python=3.11 -y
conda activate song-loudness
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

1. Open the project in VS Code.
2. Open the Jupyter notebook.
3. Select the `song-loudness` kernel.
4. Run all notebook cells.

## Model Performance

The Lasso regression model was optimised using five-fold
cross-validation and GridSearchCV.

### Best Hyperparameters

- Regularisation parameter (alpha): 0.1

### Results

- Cross-validation R²: 0.7076
- Test R²: 0.7485
- Test RMSE: 2.5921 dB

The model explains approximately 74.85% of the variance
in song loudness in the unseen test set.

### K-Fold Cross-Validation

| Metric | R² |
|--------|--------|
| Mean | 0.7034 |
| Standard deviation | 0.0319 |
| Minimum | 0.6443 |
| Maximum | 0.7362 |

### Feature Importance

<p align="center">
  <img src="images/feature_importance.png" alt="Lasso Feature Importance" width="750">
</p>

The three most influential features, ranked by absolute
standardised Lasso coefficient magnitude, are:

| Rank | Feature | Coefficient (approx.) |
|------|---------|-----------------------|
| 1 | energy | +3.64 |
| 2 | instrumentalness | -0.86 |
| 3 | danceability | +0.50 |

Energy is the strongest predictor of song loudness,
followed by instrumentalness and danceability.