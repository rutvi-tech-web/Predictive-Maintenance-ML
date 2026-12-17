# Predictive Maintenance using Machine Learning (NASA C-MAPSS FD001)

A machine learning project to predict the **Remaining Useful Life (RUL)** of aircraft engines using the **NASA C-MAPSS FD001** dataset. By analyzing operational settings and sensor degradation patterns over time, the model estimates how many operating cycles remain before an engine requires maintenance.

## Project Overview

- **Dataset:** NASA C-MAPSS FD001 (`train_FD001.txt`, `test_FD001.txt`, `RUL_FD001.txt`)
- **Problem Type:** Supervised Regression (Remaining Useful Life prediction)
- **Models Compared:** Random Forest Regressor vs. Extra Trees Regressor
- **Validation Strategy:** Engine-wise splitting using `GroupShuffleSplit` (80% train / 20% validation) to prevent data leakage
- **RUL Capping:** Target RUL capped at 125 cycles

## Repository Structure

```text
Predictive-Maintenance-ML/
├── Predictive_Maintenance.ipynb   # Complete end-to-end Jupyter Notebook
├── train_FD001.txt                # Training dataset
├── test_FD001.txt                 # Testing dataset
├── RUL_FD001.txt                  # Actual RUL values for test engines
├── models/
│   └── predictions.csv            # Final Actual vs Predicted RUL results
├── .gitignore                     # Ignores large model binary (>100 MB)
└── README.md
