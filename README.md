![EY Biodiversity Challenge — geospatial machine learning](docs/project_cover.png)

# EY Biodiversity Challenge

A geospatial machine learning project predicting the presence or non-presence of frog species across southeastern Australia using environmental and climate variables.

**Technology stack:** Python · JupyterLab · TerraClimate · Planetary Computer · XGBoost · random forest · logistic regression

*Recorded results: 0.8217 validation F1 (XGBoost) and 0.8765 public leaderboard score (random forest).*

## Overview

The task is a binary species-presence prediction problem using six environmental predictors.

### Environmental predictors

| Variable | Description |
| --- | --- |
| srad | Solar radiation |
| vap | Vapor pressure |
| tmax | Maximum temperature |
| tmin | Minimum temperature |
| ppt | Precipitation |
| soil | Soil moisture |

## Approach

1. **Feature extraction:** sample TerraClimate environmental data at the training and test coordinates using Microsoft's Planetary Computer STAC API.
2. **Data preparation:** validate feature and label alignment, prepare numerical predictors, and preserve missing values for model-specific imputation.
3. **Model training:** compare logistic regression, XGBoost and random forest on an 80/20 stratified validation split. Fit mean imputation only on the training fold, using the same fitted transformation for validation.
4. **Submission:** refit each model and its preprocessing on the complete training data, generate predictions for the test IDs, and save the selected random forest pipeline.

**Skills demonstrated:** Geospatial data processing, climate feature engineering, exploratory data analysis, supervised learning, ensemble methods, reproducible preprocessing, validation, and competition submission preparation.

## Results

| Model | Original validation F1 | Original public leaderboard score |
| --- | ---: | ---: |
| Logistic regression | 0.7678 | — |
| XGBoost | **0.8217** | — |
| Random forest (selected for submission) | 0.8069 | **0.8765** |

XGBoost achieved the highest reported internal validation F1 score, while random forest was selected for the original competition submission. The validation and leaderboard scores are separate evaluation results. The table and the original competition artifacts are historical, not new leaderboard submissions.

![Original project confusion matrix](results/confusion_matrix.png)

## Getting started

Use Python 3.11 or 3.12. From your terminal:

```bash
git clone https://github.com/petatevik/EY-Biodiversity-Challenge-.git
cd EY-Biodiversity-Challenge-
python -m venv .venv
```

Activate the environment in Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies and launch JupyterLab:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Select the new environment as the Jupyter kernel. Run the following notebooks in order, using **Restart Kernel and Run All Cells**:

1. [EY_Biodiversity_Feature_Extraction.ipynb](notebooks/EY_Biodiversity_Feature_Extraction.ipynb) — retrieve climate variables, extract features for the original CSVs, and write feature tables. Requires internet access to the Planetary Computer.
2. [EY_Biodiversity_Preprocessing_and_Analysis.ipynb](notebooks/EY_Biodiversity_Preprocessing_and_Analysis.ipynb) — validate and prepare the extracted feature tables.
3. [EY_Biodiversity_Model_Training.ipynb](notebooks/EY_Biodiversity_Model_Training.ipynb) — compare models, refit on all training rows, and generate submissions and the final model.

Supplementary workflows:

- [Biodiversity_Challenge_Benchmark.ipynb](notebooks/Biodiversity_Challenge_Benchmark.ipynb) — standalone benchmark using the included GeoTIFF.
- [TerraClimate.ipynb](notebooks/TerraClimate.ipynb) — separately demonstrate retrieving climate data and exporting a new GeoTIFF; requires internet access.

The notebooks detect the repository root automatically. New features, predictions, figures and serialized models are written to the ignored `generated/` directory. They do not overwrite the original competition outputs in `results/`. Only load serialized models from trusted sources.

## Repository contents

| Path | Contents |
| --- | --- |
| [data/](data/) | Original training and test CSVs and benchmark GeoTIFF |
| [notebooks/](notebooks/) | Feature extraction, analysis, model training and supplementary geospatial workflows |
| [results/](results/) | Original submission CSVs, screenshots and confusion matrix |
| [docs/](docs/) | [Original project report](docs/Tatevik_Petrosyan_ML_Project_Report.pdf) |
| [requirements.txt](requirements.txt) | Python dependency specifications |

## Notes

- All five notebooks were checked for Python syntax and repository-relative paths.
- Preprocessing and the logistic regression and random forest training workflows were tested locally using feature tables retained from the original project archive. Both models reproduced their four-decimal validation F1 scores in the table, and the resulting submissions contained 2,000 aligned test IDs. Random forest model reload was also verified.
- The complete dependency installation, XGBoost execution, GeoTIFF benchmark, and fresh remote climate data retrieval were not tested in that local environment. Reproduction of the entire workflow still requires these steps.
- The random stratified validation split does not guarantee spatial independence. Spatially blocked validation would be a useful future extension.
- The original model hyperparameters and original competition results have been retained; the updated notebooks do not report a new leaderboard score.
