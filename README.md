EY Biodiversity Challenge: Technical Report
Technical Documentation
May 10, 2026
Phase 1: Environmental Feature Extraction
This Jupyter Notebook outlines the Phase 1: Environmental Feature Extraction process for the EY Biodiversity Challenge.
The goal is to take a list of geographical coordinates (Latitude and Longitude) and “attach” climate data to them from a
cloud-based satellite dataset.
Here is the step-by-step breakdown of the process:
1. Dependencies and Setup
Before processing, the environment must be configured with specific libraries.
• Library Installation: The code uses pip to install essential data science tools like xarray (for multidimensional
arrays), pandas (for tabular data), and planetary_computer (to access Microsoft’s satellite data).
• Data Loading: The local challenge files, Training_Data.csv (6,312 records) and Test.csv (2,000 records),
are loaded into memory. These files contain the coordinates where we need to find climate information.
2. Connection to Planetary Computer
Instead of downloading gigabytes of satellite data, the notebook connects directly to the cloud.
• STAC API: The code opens a connection to the Microsoft Planetary Computer API.
• TerraClimate Access: It specifically targets the TerraClimate collection, which provides monthly climate
records.
• Cloud Streaming: Using the zarr format, the notebook can stream only the specific parts of the data it
needs, rather than downloading the entire global dataset.
3. Spatial and Temporal Slicing
To save time and computational power, the massive global dataset is “cut” down to size.
• Geographic Slicing: The dataset is restricted to Southeastern Australia (Longitude: 139.94 to 151.48; Latitude:
-39.74 to -30.92).
• Temporal Slicing: The data is filtered to a specific timeframe between November 2017 and November 2019.
• Variable Selection: The code selects six specific environmental variables: solar radiation (srad), vapor
pressure (vap), max temperature (tmax), min temperature (tmin), precipitation (ppt), and soil moisture (soil).
4. Computing Environmental Medians
Satellite data is typically recorded over time (monthly). To create a single “snapshot” for each coordinate:
• Temporal Reduction: The code calculates the median value for each selected variable over the two-year
timeframe.
• Data Computation: The .compute() command is triggered, which finally pulls the processed, condensed
climate map from the cloud into your computer’s local memory.
5. Point-to-Pixel Mapping (Extraction Function)
A custom function, extract_environmental_data, is defined to link the CSV coordinates to the climate map.
• Nearest Neighbor selection: For every Latitude/Longitude pair in your CSV, the function looks for the
“nearest” pixel in the satellite grid.
• Error Handling: It includes a try/except block to return NaN (Not a Number) if a coordinate falls outside
the mapped area, preventing the code from crashing.
1
6. Running Extraction and Saving
The final step executes the mapping and prepares the data for machine learning.
• Processing: The extraction function runs for both the Training and Test sets.
• Concatenation: The newly found climate features are joined (side-by-side) with the original ID and coordinate
columns.
• Final Export: The resulting datasets are saved as train_with_features.csv and test_with_features.csv.
These files now have 10 columns for training and 9 for testing, making them ready for the modeling phase.
2
Phase 2: Data Cleaning & Exploratory Analysis
This documentation provides a detailed, step-by-step technical explanation of the Phase 2: Data Cleaning & Exploratory
Analysis Jupyter Notebook. The objective of this phase is to refine the raw data extracted from satellite sources and
prepare it for machine learning algorithms.
1. Step 1: Load and Inspect Data
The first operation is to ingest the climate-enriched datasets generated in the previous phase.
• Data Ingestion: The code loads train_with_features.csv (6,312 records) and test_with_features.csv
into memory using the pandas library.
• Initial Inspection: A preview of the training data is displayed to verify the presence of the 10 core columns,
including geographic coordinates, occurrence status, and the six climate variables (srad, vap, tmax, tmin, ppt,
soil).
2. Step 2: Missing Value Imputation
Raw environmental data often contains gaps or null values (NaNs) due to satellite sensor errors or coordinates falling
outside defined climate grids.
• Diagnostics: The code first prints a count of missing values per column.
• Mean Imputation: To ensure models like Logistic Regression do not crash during training, any missing
numeric values are replaced with the mean of their respective columns.
3. Step 3: Class Distribution Analysis
Understanding the balance of the target variable is critical for training a reliable classifier.
• Statistical Check: The code calculates the ratio of “Presence” (1) to “Absence” (0). In this dataset, approximately
60% of records indicate presence, while 40% indicate absence.
• Visualization: A bar chart is generated using seaborn to visually contrast these counts.
• Exporting Visuals: The plot is programmatically saved as species_distribution.png for inclusion in the
final report.
4. Step 4: Feature Selection & Compliance
The final step prepares the data for the “Model Training” phase by stripping away metadata that could lead to “data
leakage.”
• Dropping Non-Predictors: The ID, Latitude, and Longitude columns are removed from the training set.
• Feature Isolation: The final training set (X) is reduced to strictly the six environmental features: srad, vap,
tmax, tmin, ppt, and soil.
5. Step 5: Final Export
The cleaned, specialized data is saved into three distinct CSV files to be used by the modeling modules:
• X_train_cleaned.csv: The finalized climate features for training.
• y_train.csv: The target labels (Occurrence Status).
• X_test_cleaned.csv: The features for the 2,000 test coordinates.
3
Phase 3: Model Training & Optimization
This technical report documents the implementation of the Phase 3: Model Training & Optimization Jupyter Notebook.
The objective of this phase is to evaluate three distinct machine learning architectures to determine the most effective
predictor for species occurrence.
1. Step 1: Dependencies & Data Loading
The process begins by establishing the computational environment and preparing the datasets for training.
• Library Integration: The notebook utilizes scikit-learn for traditional modeling, xgboost for advanced
gradient boosting, and joblib for model persistence.
• Data Ingestion: Cleaned feature sets (X_train_cleaned.csv) and target labels (y_train.csv) are loaded.
• Stratified Validation Split: The data is partitioned into training (80%) and validation (20%) sets. A
stratified split ensures the ratio of “Presence” to “Absence” remains consistent.
2. Step 2: Module 4.1 — Logistic Regression
This serves as the “Statistical Baseline” for the project.
• Mechanism: Logistic Regression estimates the probability of a binary outcome.
• Performance: This model achieved an F1-Score of 0.7678.
• Output: The model is serialized as a .pkl file and a submission CSV is generated.
3. Step 3: Module 4.2 — Random Forest
A more robust “Ensemble Learning” approach was implemented to handle complex data patterns.
• Mechanism: Random Forest is a Bagging technique that builds 100 independent decision trees and averages
their results to reduce error.
• Performance: This model significantly outperformed the baseline with an F1-Score of 0.8069.
4. Step 4: Module 4.3 — XGBoost (Optimized Gradient Boosting)
The most technologically advanced model in the pipeline.
• Mechanism: XGBoost combines a sequence of “weak” decision trees, where each new tree corrects the errors
of previous ones.
• Model Concept: XGBoost, short for Extreme Gradient Boosting, is a powerful machine learning algorithm
that builds a strong predictive model by combining a sequence of weak decision trees. Unlike standard Random
Forest where trees are built independently, XGBoost uses a technique called gradient boosting, where each
new tree is specifically designed to correct the errors made by the previous ones. It is highly favored in
data science challenges because it is mathematically optimized for speed and performance, effectively handling
complex patterns in data while preventing overfitting through built-in regularization.
• Optimization: Configured with hyperparameters including a learning_rate of 0.01 and max_depth of 7.
• Performance: XGBoost achieved the highest validation F1-Score of 0.8217.
5. Step 5: Final Model Evaluation & Selection
The Random Forest was selected as the final “Champion Model” based on its Public Score of 0.8765 on the Zindi
leaderboard.
• Confusion Matrix Analysis: Correctly identified 631 instances of presence and 330 instances of absence in
the validation set.
• Robustness: Random Forest showed a better balance in identifying absences compared to XGBoost for this
specific application.
• Persistence: Saved as best_frog_model.pkl for final deployment.
4
