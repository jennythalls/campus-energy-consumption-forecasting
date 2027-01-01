# Campus Energy Consumption Forecasting

**NTU Deep Learning Week Datathon 2026 · Track 1: Smart Campus Analytics**

How can campus operators anticipate hourly energy demand across buildings with different functions, occupancy patterns and weather conditions? This team project develops and evaluates regression models to predict hourly energy usage, supporting more informed campus energy-management and sustainability planning.

[View the final analysis notebook and original visualisations](campus_energy_forecasting.ipynb)

## Results at a glance

| Metric | Recorded result |
| --- | ---: |
| Labelled observations | 8,000 |
| Buildings / building types | 12 / 8 |
| Input features before and after interactions | 35 → 84 |
| Baseline linear regression validation RMSE | 3.6464 |
| Final linear regression validation RMSE | **3.1116** |
| Relative reduction in validation RMSE | **14.7%** |
| Final validation MAE | 2.4635 |
| Final validation R² | 0.9710 |
| Predictions generated for unlabelled competition inputs | 3,000 |

Results are taken from the team's final notebook and technical report. In the notebook, “Test RMSE” refers to the labelled holdout. The 3,000 unlabelled competition rows were used only for generating predictions. The RMSE values describe the **internal 80/20 validation split**, not the organisers' external checking tool or an official competition leaderboard score.

## Final model comparison

All four models were evaluated using the same engineered features and holdout observations. Lower RMSE and MAE are better; higher R² is better.

| Model | Training RMSE | Validation RMSE ↓ | Validation MAE | Validation R² |
| --- | ---: | ---: | ---: | ---: |
| **Linear Regression** | 3.1116 | **3.1116** | **2.4635** | **0.9710** |
| Random Forest (tuned) | 1.3005 | 3.4786 | 2.7172 | 0.9638 |
| Gradient Boosting (default) | 3.5291 | 3.7978 | 2.9692 | 0.9568 |
| Decision Tree (tuned) | 3.6427 | 4.5894 | 3.4352 | 0.9370 |

**Key finding:** building-type interactions lowered linear regression's validation RMSE from 3.6464 to 3.1116, with essentially no recorded train–validation gap. On this evaluation, the engineered linear model performed better than the tested tree-based alternatives. The default decision tree, in comparison, achieved zero training RMSE but 5.2529 validation RMSE, demonstrating a substantial overfitting gap.

## Approach

1. **Data preparation:** inspect types, duplicates and missingness; fill missing temperature, humidity, occupancy and previous usage using progressively broader grouped medians.
2. **Exploratory analysis:** examine consumption distributions, relationships with weather and occupancy, building-level differences, daily and weekly demand patterns, and correlations.
3. **Feature engineering:** one-hot encode categorical variables; encode hour and month with cyclical sine/cosine terms; add a second hourly harmonic and weekend indicator; introduce building-type interactions with occupancy, temperature, weekend and hourly patterns.
4. **Model training and tuning:** compare linear regression, decision tree, random forest and gradient boosting on an 80/20 random split. Use five-fold cross-validation on training observations for decision tree and random forest hyperparameter searches.
5. **Model selection and prediction:** select linear regression, refit on all 8,000 labelled observations, generate 3,000 predictions, validate submission format and export the trained model with its feature names.

## Potential impact

Hourly usage estimates could help campus operations teams understand demand patterns, identify high-consumption periods and prioritise energy-efficiency interventions. The analysis also highlights why different building functions may require different management strategies. These are potential applications, not measured real-world energy savings.

## Technical skills

Python · pandas · NumPy · scikit-learn · Matplotlib · seaborn · exploratory data analysis · feature engineering · regression modelling · cross-validation · hyperparameter tuning · model evaluation · Joblib

## Repository contents

| File | Purpose |
| --- | --- |
| [`campus_energy_forecasting.ipynb`](campus_energy_forecasting.ipynb) | Final portfolio notebook, original aggregate results and 15 saved visualisations |
| [`requirements.txt`](requirements.txt) | Python dependencies |
| [`data/README.md`](data/README.md) | Input file layout and dataset access notes |
| `.gitignore` | Excludes local competition data, generated predictions and model binaries |

## Running the notebook

1. Clone the repository and install its dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

2. Obtain the original competition data through authorised access and place the files in `data/` as described in [data/README.md](data/README.md).
3. Open the notebook from the repository root and run its cells sequentially. Prediction CSV and model files are generated in `outputs/`.

The raw competition files and trained model binary are not redistributed. The notebook is a cleaned copy of the team's final Colab notebook; its original modelling approach and recorded results are retained. Python syntax and notebook JSON were checked, but it has not been rerun end-to-end for this portfolio edition.

## Evaluation limitations

- Median imputation was performed before the original train–validation split. Fitting preprocessing within training folds would help avoid leakage.
- The same 20% holdout was used for feature and model selection, so the recorded performance may be optimistic. An independent evaluation set would strengthen the result.
- A random split may not measure future-period performance reliably; time-based validation should be explored.
- Building ID features describe known buildings and may limit generalisation to unseen buildings.
- The unlabelled test data have more missing values, making imputation uncertainty important. Gradient Boosting was not separately tuned.

## Attribution

Completed as a team project by Wayne Ong and teammates for NTU Deep Learning Week Datathon 2026, Track 1: Smart Campus Analytics. Original competition datasets remain with their providers. This portfolio presents the team's work and recorded internal validation results; it does not claim a competition ranking or deployed operational impact.
