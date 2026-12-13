# Forest Fires Prevention

Regression and classification analysis of the factors linked to the area burned by forest fires.

## Business Understanding

Forest fires damage ecosystems, property and livelihoods, and firefighting resources are limited. This project studies which weather, fire danger, location and seasonal conditions are linked to larger fires, to support prevention planning.

## Data

[UCI Forest Fires dataset](https://archive.ics.uci.edu/dataset/162/forest+fires) (ID 162), from Montesinho Natural Park, Portugal: 517 records, 12 predictors and 1 target (`area`, burned area in hectares).

## Methods

1. Exploratory data analysis
2. Multiple linear regression on `log1p(area)`, with indicator, quadratic and interaction terms
3. Model diagnostics (residuals, Q-Q plot, Cook's Distance)
4. Ridge and Lasso regularization
5. Logistic regression (above or below median area)

## Results

| Model | Result |
|---|---|
| Complex linear regression | R² = 0.081, adjusted R² = 0.026 |
| Baseline linear regression | Test MSE = 2.19 (log scale) |
| Ridge | Test MSE = 2.29 |
| Lasso | Test MSE = 2.17 |
| Logistic regression | Test accuracy = 45% |

## Conclusion

The predictors explain very little of the variation in burned area. Lasso improves only slightly on the baseline, and logistic regression does worse than always predicting the majority class (about 51%). These models are not reliable enough for practical fire prediction.

## How to Run

```bash
pip install ucimlrepo pandas numpy matplotlib seaborn statsmodels scikit-learn
jupyter notebook C06M08Lab.ipynb
```

The notebook downloads the data itself, so an internet connection is needed.
