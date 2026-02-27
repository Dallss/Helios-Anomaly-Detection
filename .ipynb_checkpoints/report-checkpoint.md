## Helios Anomaly Detection Project – Final Report

### 1. Introduction

- **Problem context**: Briefly describe the Helios photovoltaic panels, the available sensor readings (e.g., `Measurement_Gamma_0`, `Value_Alpha_1`, `Measurement_Beta_2`, `Reading_Theta_3`, `X_Coord`, `Y_Coord`, `Aux_Reading`), and the two data-collection teams (Team A – reliable; Team B – intermittent faults).
- **Objectives**:
  - Assess and document data quality issues in the Helios dataset.
  - Design and justify a robust data cleaning and preprocessing pipeline.
  - Build and evaluate a model to predict panel operational status (`Target_Category`).
  - Analyze energy output (`Target_Value`) and its key drivers.
  - Discover natural groupings of panels and relate them to status and data-collection issues.

Write 1–2 short paragraphs here in plain language for non-technical researchers.

---

### 2. Data Quality Audit

#### 2.1 Overview of the dataset

- **Dataset shape**: 13062 rows × 9 columns.
- **Targets**: `Target_Value` (energy output, continuous), `Target_Category` (3 operational status classes).
- **Headline quality stats**:
  - Approx. **2.05%** missing values overall.
  - **4499** cells flagged as potentially corrupted (non-numeric strings, unusual formats, etc.).

Summarize these numbers in 1 short paragraph.

#### 2.2 Missing values

- **What you did**:
  - Reported missing counts and percentages for each field.
  - Counted rows with at least one missing value.
- **Key findings** (fill in from notebooks):
  - `Aux_Reading` has the highest missing rate (~10.5%).  
  - Other sensors and coordinates have lower but non-zero missingness.  
  - Around ~10.7% of rows have at least one missing value.
- **Interpretation**: Explain whether missingness appears random or concentrated in specific variables/panels, and what that suggests about the logging process.

#### 2.3 Corrupted and unusual values

- **Corrupted values**:
  - Defined corruption as values that fail conversion to numeric (strings, garbage tokens, etc.).
  - Total corrupted cells: **4499** (fill in breakdown per column from your audit).
- **Unusual coordinate formats**:
  - Number of `X_Coord` entries with unusual format (e.g., random strings, possible hex-like codes).
  - Number of `Y_Coord` entries with unusual format.
  - Show 1–2 example values and explain why they cannot be real coordinates.
- **Interpretation**:
  - Distinguish **random noise** (isolated corrupt values) from **systematic errors** (repeated non-numeric patterns, especially in coordinates and some sensors, likely due to logging software issues or faulty equipment).

#### 2.4 Outliers

- **Method**: Z-score based outlier detection for each numeric variable.
- **Key findings**:
  - Report approximate outlier counts per variable (from your notebook).
  - Note that outliers exist across sensors and coordinates, and also for `Target_Value`.
- **Interpretation**:
  - Explain that some outliers may reflect genuine extreme operating conditions, while others might be due to measurement issues.
  - Justify why you **did not simply drop** these rows.

#### 2.5 Summary of data quality

- **Random vs systematic issues**:
  - Random: scattered outliers, occasional single corrupted values.
  - Systematic: recurring garbage strings in coordinates and some sensors, higher missingness in `Aux_Reading`, patterns that may align with Team B.
- Write a short concluding paragraph summarizing the main data issues and why naive mean/median imputation alone would be problematic.

---

### 3. Data Cleaning & Preprocessing Strategy

#### 3.1 Coercion to numeric and diagnostic flags

- **Steps**:
  - Coerced all measurement and coordinate columns to numeric (`errors='coerce'`), turning corrupted entries into `NaN`.
  - Created diagnostic flags:
    - `*_missing_flag` – 1 if the original value was missing.
    - `*_corrupted_flag` – 1 if the original value was non-missing but became `NaN` after coercion.
- **Rationale**:
  - These flags let models learn from patterns of missingness/corruption (e.g., Team B panels), rather than hiding those issues.

#### 3.2 Outlier handling

- **Approach**:
  - Applied percentile clipping (e.g., 1st–99th percentiles) to numeric features (excluding the targets).
- **Justification**:
  - Reduces the impact of extreme values on scaling and model training.
  - Avoids dropping potentially informative extreme cases, which could be real rare events.

#### 3.3 Imputation method selection (masking experiment)

- **Experiment design** (from `Imputation.ipynb`):
  - Selected complete cases and created a validation subset.
  - Randomly masked 5% of values to simulate missingness.
  - Compared three methods on RMSE at the masked positions:
    - Median imputation.
    - KNN imputation.
    - Iterative imputation (MICE-style).
- **Results** (fill in exact numbers):
  - Median RMSE ≈ 1.83  
  - KNN RMSE ≈ 1.39  
  - Iterative RMSE ≈ 1.28 (best).
- **Decision**:
  - Chose **Iterative Imputer** for the main pipeline because it best reconstructs the underlying multivariate structure.

#### 3.4 Target and coordinate-specific handling

- **`Target_Value`**:
  - Imputed using **group-based medians by `Target_Category`**.
  - Rationale: preserves the relationship between operational status and energy output and avoids leaking information across very different status groups.
- **`X_Coord` and `Y_Coord`**:
  - Treated garbage strings as corruption and coerced to `NaN`.
  - Imputed using median values (and noted that spatial clustering helps make medians reasonable).
- **Auxiliary sensor (`Aux_Reading`)**:
  - Treated as more reliable; missing values imputed via the chosen multivariate strategy while respecting its reliability.

#### 3.5 Final feature set

Briefly list what goes into the final model inputs:

- Sensor readings (cleaned and imputed).
- Spatial coordinates.
- `Aux_Reading`.
- Missing and corrupted flags.
- Any additional engineered features you used.

---

### 4. Operational Status Prediction (`Target_Category`)

#### 4.1 Modeling approach

- **Model(s)**:
  - Primary: **Random Forest Classifier**.
  - Optionally compared with: **Logistic Regression**.
- **Pipeline**:
  - Clean → coerce numeric → flags → clip outliers → impute (Iterative) → scale features → train classifier.
- **Rationale for Random Forest**:
  - Handles non-linear relationships and interactions.
  - Robust to residual noise and mixed-scale inputs.
  - Provides feature importance for interpretability.

#### 4.2 Evaluation

- Describe your train/test split (e.g., 80/20, stratified by `Target_Category`).
- Report key metrics (from `ModelBuilderPipeline.ipynb`):
  - **Accuracy** on test set (≈ 0.97).
  - Macro-averaged precision, recall, F1-score.
  - Confusion matrix (briefly summarise which classes get confused).
- Short conclusion in plain language (e.g., “The model correctly predicts operational status for about 97% of panels on unseen data.”).

#### 4.3 Important predictors for status

- Present and interpret top features by importance:
  - `Target_Value` (dominant contributor).
  - Key sensors (`Measurement_Beta_2`, `Value_Alpha_1`, `Measurement_Gamma_0`, `Reading_Theta_3`).
  - Coordinates and `Aux_Reading`.
  - Selected missing/corrupted flags.
- Translate into domain language:
  - Explain how high/low energy output and particular sensor combinations signal a panel’s operational status.

---

### 5. Energy Output Analysis (`Target_Value`)

#### 5.1 Distribution and by-status patterns

- Report summary statistics:
  - Mean ≈ 5.96, standard deviation ≈ 10.75.
  - Mention skewness or heavy tails if visible from histograms.
- Compare `Target_Value` across `Target_Category`:
  - Boxplots and group-wise descriptive stats.
  - Describe which statuses correspond to higher or lower typical energy output.

#### 5.2 Regression modeling

- Describe your regression model choice (e.g., Random Forest Regressor or similar).
- Briefly report performance (e.g., R² and error metrics if computed).
- Explain that the goal is to understand drivers of energy output rather than perfect prediction.

#### 5.3 Key predictors and correlations

- Use correlation and/or model-based importance to identify top predictors of `Target_Value`:
  - E.g., `Aux_Reading`, core measurements, coordinates, and some flags.
- Highlight any **surprising** findings:
  - For example, strong dependence on the auxiliary sensor, or meaningful effects of corrupted/missing flags or coordinates.
- Comment on whether relationships change by `Target_Category` (if you observed that).

---

### 6. Panel Segmentation (Clustering)

#### 6.1 Clustering method

- **Features used**:
  - Cleaned and scaled sensors, coordinates, and flags.
  - Excluded `Target_Category` and `Target_Value` from clustering to avoid “cheating”.
- **Algorithm**:
  - **KMeans** with standardized features.
  - Elbow method suggested **3–4 clusters**; final choice: **4 clusters**.

#### 6.2 Cluster characteristics

- Summarize each cluster:
  - Typical sensor levels and energy output.
  - Coordinate patterns (if any).
  - Average missing/corruption patterns.
- Refer to cluster-wise means table from `Bin/Claude.ipynb`.

#### 6.3 Relationship to status and data collection

- Describe `Cluster × Target_Category` crosstab:
  - Which clusters are dominated by a particular status class?
  - Which clusters mix statuses but share data quality issues?
- Link clusters to potential **Team A vs Team B** or **equipment fault** patterns:
  - E.g., “Cluster 3 shows higher corruption rates and lower energy output, consistent with faulty Team B equipment.”
- Reference the key plots:
  - PCA cluster visualization (`8_cluster_visualization.png`).
  - Cluster vs status bar chart (`9_cluster_vs_status.png`).

---

### 7. Conclusions and Recommendations

#### 7.1 Key takeaways

In 3–5 bullets, summarize:

- The main data quality issues and how you addressed them (systematic logging faults, corrupted coordinates, missing patterns).
- The performance and reliability of the operational status model.
- The main drivers of energy output.
- The existence of distinct panel groups and what they reveal about the data collection process.

#### 7.2 Recommendations to the research team

- **Data collection improvements**:
  - Investigate and fix logging software issues that produce garbage strings in sensor and coordinate fields.
  - Recalibrate or monitor equipment associated with clusters that show high corruption and poor performance (likely Team B).
- **Operational monitoring**:
  - Use the classification model in a monitoring dashboard to flag panels likely to be in poor status.
  - Track clusters over time to identify emerging equipment problems.
- **Future analysis**:
  - Collect richer metadata on teams/equipment to confirm the cluster interpretations.
  - Periodically retrain models as new Helios data becomes available.

End with 1–2 short paragraphs in plain language summarizing the story of the data and what the researchers should do next.

