# PM2.5 Prediction: Data Preparation

## Run
    pip install -r requirements.txt
    python etl/collect.py
    python etl/prepare.py
    python etl/eda.py

## Outputs
- data/processed/air_quality.csv
- reports/data_quality.md, reports/figures/

## Notes for preprocessing
- Target: target_pm2_5_next_1h
- Missing feature values are left empty for SimpleImputer
- Split train/test by timestamp, not randomly
- Outliers are flagged (pm2_5_outlier), not removed. The flag uses the whole dataset, so do not use it as a model feature

## Data credit
Open-Meteo Air Quality API, using CAMS (Copernicus) model data

## Reused from first project
- Extract logic, clean_data, validate_rows and the input schema (updated for full history)
