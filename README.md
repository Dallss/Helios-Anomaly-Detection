## Helios Anomaly Detection – Repository Guide

Data analytics and model-building repository for the Helios solar panel project: exploratory analysis, data quality audit, cleaning pipeline, and machine learning models for status prediction and energy-output analysis.

### Where to start

- **`Main.ipynb`**  
  - The **main working notebook / work table**.  
  - Contains exploratory data analysis, visualizations, data quality checks, and intermediate experiments used to develop the final approach and conclusions.

### Core analysis notebooks

- **`Imputation.ipynb`**  
  - Focused on **selecting an imputation strategy**.  
  - Implements the controlled masking experiment comparing Median, KNN, and Iterative (MICE-style) imputation and justifies the final choice.

- **`ModelBuilderPipeline.ipynb`**  
  - Implements the **end-to-end modeling pipeline** for predicting `Target_Category`:
    - Cleaning, outlier handling, imputation, scaling, model training, and evaluation.
    - Reports classification metrics and feature importances.

- **`Bin/Claude.ipynb`**  
  - A comprehensive, scripted **all-in-one analysis** notebook:
    - Full data quality audit.
    - Cleaning and preprocessing steps.
    - Energy output analysis (`Target_Value`).
    - Panel segmentation (KMeans clustering and visualizations).

### Supporting files

- **`data.csv`**  
  - The main Helios dataset used throughout the notebooks.

- **`notes.md`**  
  - Short personal notes and design thoughts (e.g., on missing vs corrupted values and their modeling implications).

### How to run

1. **Set up a Python environment**
   - Create and activate a virtual environment (optional but recommended), e.g. with `venv` or `conda`.
   - Install required packages (roughly): `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, and `jupyter` / `notebook` / `jupyterlab`.
2. **Launch Jupyter**
   - From the repository root, run `jupyter lab` or `jupyter notebook`, then open the notebooks listed above.
3. **Load and explore the data**
   - Open `Main.ipynb` and run the cells from top to bottom to load `data.csv`, inspect data quality, and reproduce exploratory plots.
4. **Reproduce modeling pipelines**
   - Open `Imputation.ipynb` to rerun the masking experiment and confirm the imputation choice.
   - Open `ModelBuilderPipeline.ipynb` to run the full classification pipeline for `Target_Category` (training, evaluation, feature importance).
   - Open `Bin/Claude.ipynb` for the scripted, end-to-end analysis including clustering and additional visualizations.

