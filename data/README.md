# Competition data

This project was developed using the **NTU Deep Learning Week Datathon 2026 — Track 1: Smart Campus Analytics** competition inputs.

The labelled file contains 8,000 hourly energy-usage observations from 12 buildings and 8 building types. The unlabelled file contains 3,000 observations for prediction. Features include building identity and type, hour, day of week, month, temperature, humidity, occupancy and previous energy usage.

Raw competition records are **not included** because public redistribution rights have not been established. Obtain the original files through the organisers' authorised access channel, if available, and comply with the competition data terms.

## Expected files

Place the original inputs inside this directory:

- `Track 1 Training Dataset.csv` — labelled training records, including the `energy_usage` target.
- `Track 1 Testing Dataset.csv` — unlabelled competition inputs.
- `sample_submission.csv` — expected identifiers and prediction format.

The notebook checks that these inputs exist. It generates a prediction CSV and Joblib model under the ignored `outputs/` directory when run with the original data.

## Reproducibility

The portfolio notebook preserves the original team's modelling approach, 15 saved figures and selected aggregate results. It has not been rerun against the original competition inputs in this portfolio edition. The 3.1116 RMSE is the original internal holdout result, not an official competition score.
