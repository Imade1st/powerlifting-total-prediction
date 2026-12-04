# Predicting Powerlifting Competition Totals

CMP6202 Artificial Intelligence and Machine Learning - Individual Project

A regression project predicting a powerlifter's competition total (`TotalKg`) from information known before a meet: sex, age, bodyweight and equipment. A baseline, Linear Regression, Decision Tree and Random Forest are compared using 5-fold cross-validation, tuned with GridSearchCV, and evaluated once on a held-out test set. The tuned Random Forest performed best (test MAE 75 kg, R2 0.66).

## Files
- Dataset zip file
- `Coursework.ipynb`: full annotated notebook (cleaning, EDA, modelling, evaluation)
- CMP6202 Individual Report Template 2026-27.: the written report

## Dataset

OpenPowerlifting snapshot (`openpowerlifting.csv`, 386,414 rows, 17 columns), released into the public domain by the OpenPowerlifting project.

- Download: https://www.kaggle.com/datasets/open-powerlifting/powerlifting-database
- Licence: https://www.openpowerlifting.org/dist/openipf/faq

This page uses data from the OpenPowerlifting project, https://www.openpowerlifting.org.

## How to run

1. Download `openpowerlifting.csv` from the github (will be provided with the colab)
2. Open `Coursework.ipynb` in Google Colab (File > Upload notebook).
3. Upload the CSV to your Google Drive and set `DATA_PATH` to its folder, or upload it to the Colab Files panel and set `DATA_PATH = "/content/"`.
4. Run all cells in order (Runtime > Run all). Hyperparameter tuning takes a few minutes.

## Requirements

Python 3 with pandas, numpy, matplotlib and scikit-learn (all pre-installed in Google Colab). Random seeds are fixed (`random_state=42`) so results are reproducible.
