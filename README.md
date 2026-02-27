## Helios Anomaly Detection – Repository Guide

This repository contains all the work and final deliverables for the **Helios Anomaly Detection** project (CMSC 173 Midterm).

### Where to start

- **`report.md`**  
  - This is the **final written report** for the project, structured exactly around the exam brief:
    - Data Quality Audit
    - Data Cleaning & Preprocessing Strategy
    - Operational Status Prediction (`Target_Category`)
    - Energy Output Analysis (`Target_Value`)
    - Panel Segmentation (clustering)  
  - Intended for non-technical readers (lead researchers).

- **`Main.ipynb`**  
  - The **main working notebook / work table**.  
  - Contains exploratory data analysis, visualizations, data quality checks, and intermediate experiments used to develop the final approach.

### Core analysis notebooks

- **`Imputation.ipynb`**  
  - Focused on **selecting an imputation strategy**.  
  - Implements the controlled masking experiment comparing Median, KNN, and Iterative (MICE-style) imputation and justifies the final choice.

- **`ModelBuilderPipeline.ipynb`**  
  - Implements the **end-to-end modeling pipeline** for predicting `Target_Category`:
    - Cleaning, outlier handling, imputation, scaling, model training, and evaluation.
    - Reports classification metrics and feature importances.

### Supporting files

- **`data.csv`**  
  - The main Helios dataset used throughout the notebooks.

- **`notes.md`**  
  - Short personal notes and design thoughts (e.g., on missing vs corrupted values and their modeling implications).

- **`.ipynb_checkpoints/` and `Bin/.ipynb_checkpoints/`**  
  - Auto-generated Jupyter checkpoint files (safe to ignore).

### How to run

1. Ensure you have Python and the required libraries installed (e.g. `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`).
2. Open the repository in your IDE or Jupyter environment.
3. Run `Main.ipynb` or `Bin/Claude.ipynb` to reproduce the analysis; use `ModelBuilderPipeline.ipynb` for a focused look at the modeling pipeline.
4. Read `report.md` for the narrative summary tailored to the project brief.

