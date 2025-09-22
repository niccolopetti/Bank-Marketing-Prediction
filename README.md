# Predicting Telemarketing outcome on Bank Marketing Dataset
[![nbviewer](https://img.shields.io/badge/nbviewer-view-orange)](https://nbviewer.org/github/niccolopetti/Bank-Marketing-Prediction/tree/executed-notebooks/notebooks/)
## Overview
This project focuses on machine learning techniques applied to a dataset related to banking. The goal is to explore the dataset, train various models, and evaluate their performance. This project was developed for the Machine Learning exam of the Master's Degree in Computer Science (AI path) at University of Bari Aldo Moro.

## Directory Structure
```bash
.
├── data
│   ├── bank.csv
│   ├── bank-full.csv
│   └── bank-names.txt
├── docs
│   ├── ML_Petti_paper.pdf
│   └── ML_Petti_presentation.pdf
├── notebooks
│   ├── 1_Dataset_exploration.ipynb
│   ├── 2_Train.ipynb
│   ├── 3_charts.ipynb
│   └── 4_hyperparam_tuning.ipynb
├── outputs
│   ├── charts_data
│   ├── images
│   └── trained_models
├── pyproject.toml
├── README.md
└── uv.lock
```

## Environment Setup

This project uses `uv` for dependency management. All required packages are installed in the virtual environment.

To run this notebook:
1. **Install uv if not already installed**: 
    ```bash 
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ```
2. Navigate to the project directory
3. **Sync dependencies** (installs all required packages):
   ```bash
   uv sync
   ```

4. **Run Jupyter Lab:**
   ```bash
   uv run jupyter lab
   ```

Dependencies are managed in `pyproject.toml`
## Usage
1. Explore the dataset using `1_Dataset_exploration.ipynb`.
2. Train models using `2_Train.ipynb`.
3. Evaluate models and visualize results in `3_charts.ipynb`.
4. Perform hyperparameter tuning in `4_hyperparam_tuning.ipynb`.

## CI: Execute notebooks on push
A GitHub Actions workflow runs when files under `notebooks/` change. It:
- sets up Python and `uv`, installs deps
- executes all notebooks in-place
- pushes the executed notebooks to a separate branch `executed-notebooks`

You can check results by switching to the `executed-notebooks` branch on GitHub. To customize the target branch, edit `EXECUTED_BRANCH` in `.github/workflows/execute-notebooks.yml`.

## View the notebooks
Static render (read-only): [View on nbviewer](https://nbviewer.org/github/niccolopetti/Bank-Marketing-Prediction/tree/executed-notebooks/notebooks/)

## License
This project is licensed under the MIT License.
