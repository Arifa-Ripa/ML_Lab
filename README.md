# Hat Yai PM2.5 Forecasting: Research Paper Reproduction

## 1. Project Overview

This repository contains an academic reproduction of the research paper:

**Deep learning and statistical approaches for area-based PM2.5 forecasting in Hat Yai, Thailand (2025).**

The project investigates the use of deep learning techniques to forecast PM2.5 concentrations using historical air-quality observations.

The reproduction follows the publicly available implementation and datasets provided by the original authors.

## 2. Research Paper

- **Title:** Deep learning and statistical approaches for area-based PM2.5 forecasting in Hat Yai, Thailand
- **Year:** 2025
- **Journal:** Journal of Big Data
- **DOI:** https://doi.org/10.1186/s40537-025-01079-9

## 3. Project Objectives

- Reproduce the publicly available forecasting implementation.
- Train the ConvLSTM1D-BiLSTM deep learning model.
- Evaluate model performance using PM2.5 observations.
- Compare reproduced results with the original paper.
- Document implementation differences and challenges.

## 4. Datasets

Two datasets from the original authors' public GitHub repository are used:

1. `pm2013_2023.csv` – Main historical PM2.5 dataset.
2. `PM2.5(2023)-selected-app.csv` – External validation dataset.

**Dataset source:** https://github.com/kasikrit/PM2.5-analysis

See [`data/README.md`](data/README.md) for dataset details.

## 5. Model and Methodology

The reproduction uses the ConvLSTM1D-BiLSTM forecasting architecture.

Main configuration:

| Parameter | Value |
|---|---:|
| Input window | 7 |
| Output window | 1 |
| Stride | 6 |
| Batch size | 2 |
| Epochs | 50 |
| Learning rate | 0.001 |

The PM2.5 time series is normalized using MinMaxScaler before training.

## 6. Repository Structure

```text
ML_Lab/
├── annotated_papers/
├── data/
│   └── README.md
├── docs/
│   ├── reproduction_report.md
│   └── experiment_notes.md
├── logs/
│   └── environment.txt
|   └── training_history.csv
|   └── training_log.txt
├── models/
├── notebooks/
│   ├── README.md
│   └── hat-yai-pm25-reproduction.ipynb
├── results/
├── .gitignore
├── README.md
└── requirements.txt
```

## 7. How to Run

1. Open the reproduction notebook in `notebooks/`.
2. Upload or open it in Kaggle or Google Colab.
3. Install the required libraries listed in `requirements.txt`, if necessary.
4. Run the notebook cells in order.
5. The notebook loads the datasets from the original authors' GitHub repository.
6. Review the training logs, evaluation metrics and prediction plots.

## 8. Results and Evaluation

Model performance is evaluated using:

- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)

See the `results/` folder for evaluation metrics and prediction visualizations.

See [`docs/reproduction_report.md`](docs/reproduction_report.md) for the comparison with the original paper.

## 9. Reproduction Documentation

- [`Experiment Notes`](docs/experiment_notes.md)
- [`Reproduction Report`](docs/reproduction_report.md)
- [`Dataset Documentation`](data/README.md)
- [`Notebook Guide`](notebooks/README.md)

## 10. Acknowledgement

This project is an academic reproduction based on the research paper, publicly available implementation and datasets provided by the original authors.

All original research and implementation contributions are credited to their respective authors.
