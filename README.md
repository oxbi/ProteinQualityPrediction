# Predicting Protein Quality Using Amino Acid Profiles

CS 210 final project. This project builds a small relational database of foods and amino acid data, computes a protein quality score from essential amino acid completeness, and trains classifiers to predict whether a food meets a complete-protein threshold.

## Setup

```bash
python -m venv venv
venv\Scripts\activate           # Windows
source venv/bin/activate        # Mac/Linux
pip install -r requirements.txt
```

## Run

```bash
python scripts/run_pipeline.py
```

Outputs:
- `results/reports/protein_ranking.csv` - foods ranked by Protein Quality Score
- `results/reports/model_metrics.txt` - classifier performance
- `results/figures/*.png` - generated visualizations

## Tests

```bash
pytest tests/
```

## Project structure

```text
data/sample/foods_sample.csv    sample dataset with 61 foods
data/processed/protein.db       generated SQLite database
sql/schema.sql                  relational database schema
src/config.py                   constants and reference amino acid pattern
src/data_loader.py              CSV reader
src/db_setup.py                 build schema and insert rows
src/preprocess.py               clean missing values
src/features.py                 amino acid feature engineering
src/scoring.py                  AAS, PQS, and completeness label
src/model.py                    Logistic Regression and Random Forest classifiers
src/visualize.py                visualizations
scripts/run_pipeline.py         end-to-end pipeline
scripts/download_usda.py        optional USDA API downloader
tests/test_scoring.py           unit tests
```

## Method

Each food is represented using essential amino acid values normalized per gram of protein. For each amino acid, the project compares the food's amino acid density to a reference amino acid requirement pattern.

```text
AAS = amino acid amount per gram of protein / reference requirement
PQS = digestibility factor * minimum AAS across essential amino acids
```

A score of 1.0 is used as the complete-protein threshold. Values above 1.0 mean the food meets or exceeds the reference pattern after the digestibility adjustment. Values below 1.0 mean at least one essential amino acid is limiting.

## Data

The sample dataset uses USDA FoodData Central nutrition values and covers 61 foods across 8 categories. To pull more data from the USDA API, register for a key at:

https://fdc.nal.usda.gov/api-key-signup.html

Then set `USDA_API_KEY` and run:

```bash
python scripts/download_usda.py
```

## Report figures

The main report figures are:
- amino acid density heatmap
- protein quality distribution by food category
- PCA/K-means amino acid similarity plot
- limiting amino acid count
- logistic regression coefficient plot
- top foods by Protein Quality Score

The PCA/K-means figure shows similarity in amino acid patterns. It should not be interpreted as proof of overall nutritional quality. Logistic Regression is included for interpretability, while Random Forest is included as a second model for comparison.
