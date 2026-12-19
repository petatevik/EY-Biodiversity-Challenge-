# EY Biodiversity Challenge

An end-to-end geospatial machine learning project predicting the presence or non-presence of frog species across southeastern Australia using environmental and climate variables.

## Project workflow

1. **Geospatial feature extraction:** link training and test coordinates to TerraClimate data accessed via Microsoft's Planetary Computer STAC API.
2. **Environmental features:** extract temporal medians over November 2017–November 2019 for the target region.
3. **Data preparation:** handle missing numeric values with mean imputation and exclude raw identifiers and coordinates from predictor features.
4. **Model comparison:** compare logistic regression, XGBoost and random forest with an 80/20 stratified validation split.
5. **Submission:** choose and serialize the final model for the Zindi challenge.

### Features

| Variable | Description |
| --- | --- |
| srad | Solar radiation |
| vap | Vapor pressure |
| tmax | Maximum temperature |
| tmin | Minimum temperature |
| ppt | Precipitation |
| soil | Soil moisture |

## Recorded model performance

| Model | Internal validation F1 score | Public leaderboard score |
| --- | ---: | ---: |
| Logistic regression | 0.7678 | — |
| XGBoost | **0.8217** | — |
| Random forest (selected for submission) | 0.8069 | **0.8765** |

XGBoost obtained the highest reported internal validation F1 score. Random forest was selected for the final submission and recorded a public leaderboard score of 0.8765. These figures are from the original project documentation; the experiments have not been rerun for this README. Internal F1 and leaderboard scores are presented separately because the evaluation settings differ.

## Project materials

[Download the original EY Biodiversity Challenge archive](EY%20Biodiversity%20Challenge.zip) to inspect the implementation and supporting materials.

The original project documentation identifies the serialized final model as `best_frog_model.pkl`. Only load serialized Python models from sources you trust.

## Skills demonstrated

- Geospatial data processing and climate feature engineering
- Data cleaning and exploratory analysis
- Supervised learning, ensemble models and model evaluation
- Reproducible competition workflow and model selection

## Limitations

A random stratified split does not guarantee spatial independence. Future work could use spatially blocked validation and fit preprocessing exclusively within each training fold to assess generalization to unseen regions. These are proposed improvements, not claims about experiments already performed.
