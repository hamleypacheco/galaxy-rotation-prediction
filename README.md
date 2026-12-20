# Galaxy Rotation Speed Prediction

A supervised machine learning project investigating whether galaxy
rotation speeds can be predicted using galactocentric radius and
rotation speeds calculated from visible matter.

## Overview

This project combines statistical inference, exploratory data analysis,
and machine learning to investigate discrepancies between observed
and calculated galaxy rotation speeds.

The analysis uses observational data from the SPARC dataset.

## Dataset

- 153 galaxies
- 3,168 observations after preprocessing
- 122 training galaxies
- 31 testing galaxies
- 80/20 galaxy-level train-test split

### How to Run

#### 1. Download the Dataset

Download both original SPARC data files:

- [SPARC_Lelli2016c.mrt](https://zenodo.org/records/16284118/files/SPARC_Lelli2016c.mrt?download=1)
- [MassModels_Lelli2016c.mrt](https://zenodo.org/records/16284118/files/MassModels_Lelli2016c.mrt?download=1)

Place both files in the same directory as the Jupyter notebook.

### 2. Install Dependencies

    pip install -r requirements.txt

### 3. Run the Notebook

    jupyter notebook galaxy_rotation_prediction.ipynb

Run all cells sequentially to reproduce the analysis,
visualizations and model evaluation.

## Technologies

- Python
- NumPy
- pandas
- SciPy
- scikit-learn
- Matplotlib

## Methodology

- Data cleaning and preprocessing
- Exploratory data analysis
- Hypothesis testing and confidence intervals
- Multiple linear regression
- Model evaluation and residual analysis

The dataset was split by galaxy rather than individual observations
to prevent data leakage between training and testing sets.

## Model Performance

| Metric | Baseline Model | Linear Regression |
|---|---:|---:|
| MAE (km/s) | 79.52 | 22.40 |
| RMSE (km/s) | 88.75 | 29.73 |
| R² | -0.039 | 0.883 |

The regression model reduced mean absolute error by 71.83%
compared with the training-mean baseline.

## Model Visualizations

### Observed vs. Predicted Rotation Speeds

![Observed vs. Predicted](observed-vs-predicted.png)

The regression model achieved an R² of 0.883 on previously
unseen galaxies. The red dashed line represents perfect
predictions.

### Residual Analysis

![Residual Analysis](residuals.png)

The residual distribution shows greater prediction variability
at higher rotation speeds, suggesting that additional
relationships may not be fully captured by the linear model.

## Key Findings

- Observed rotation speeds exceeded calculated speeds by
  40.12 km/s on average across galaxies.
- The 95% confidence interval for the mean difference was
  35.94–44.30 km/s.
- Radius and calculated rotation speed provided useful
  predictive information for previously unseen galaxies.

## Limitations

- The model assumes a linear relationship between predictors
  and observed rotation speed.
- Results depend on the selected training and testing galaxies.
- Predictive performance does not establish a physical explanation
  for the observed discrepancies.

## Data Source

SPARC — Spitzer Photometry and Accurate Rotation Curves.

Lelli, McGaugh & Schombert (2016).

https://astroweb.cwru.edu/SPARC/

## Author

Hamley Pacheco,
Florida International University,
Mathematical Sciences
