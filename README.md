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

- **`Bin/bin.ipynb`**  
  - Scratch / sandbox notebook for intermediate experiments and quick tests.

### Supporting files

- **`data.csv`**  
  - The main Helios dataset used throughout the notebooks.

- **`notes.md`**  
  - Short personal notes and design thoughts (e.g., on missing vs corrupted values and their modeling implications).

### How to run

1. **Set up environment**
   - Install Python 3.9+.
   - Create and activate a virtual environment (optional but recommended).
   - Install dependencies (for example):
     - `pip install pandas numpy scikit-learn matplotlib seaborn`
2. **Get the data**
   - Ensure `data.csv` is present in the repository root (same folder as `Main.ipynb`).
3. **Open notebooks**
   - Start Jupyter (e.g. `jupyter lab` or `jupyter notebook`) or open the repo in an IDE that supports notebooks (e.g. Cursor, VS Code).
   - Navigate to the project root and open:
     - `Main.ipynb` for the main workflow and exploratory analysis, or
     - `Bin/Claude.ipynb` for the scripted end-to-end analysis.
4. **Run analyses**
   - Execute all cells in `Main.ipynb` to reproduce the data audit, cleaning explorations, and key plots.
   - Execute all cells in `Bin/Claude.ipynb` to run the full pipeline (audit → cleaning → modeling → clustering) in one place.
   - Open `ModelBuilderPipeline.ipynb` to inspect and re-run just the modeling pipeline for `Target_Category`.

