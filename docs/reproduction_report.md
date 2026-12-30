# Reproduction Report: Hat Yai PM2.5 Forecasting

## 1. Introduction

This project reproduces experiments from the research paper "Deep learning and statistical approaches for area-based PM2.5 forecasting in Hat Yai, Thailand" (2025).

The main objective is to investigate the performance of deep learning approaches for forecasting PM2.5 concentrations using historical air-quality observations.

## 2. Dataset

Two datasets from the original authors' public GitHub repository were used:

- `pm2013_2023.csv`: Main PM2.5 dataset.
- `PM2.5(2023)-selected-app.csv`: External validation dataset.

The main dataset contains PM2.5 observations from 2013 to 2023.

## 3. Methodology

The reproduction followed the authors' publicly available Kaggle notebook and implementation.

The ConvLSTM1D-BiLSTM model was used with the following configuration:

| Parameter | Value |
|---|---:|
| Input window | 7 |
| Output window | 1 |
| Stride | 6 |
| Batch size | 2 |
| Epochs | 50 |
| Learning rate | 0.001 |
| Training/test split | 80% / 20% |

The PM2.5 time series was normalized using MinMaxScaler before model training.

## 4. Training Results

| Metric | Result |
|---|---:|
| Training loss | 0.0070 |
| Training MAE | 0.0659 |
| Training MSE | 0.0070 |
| Validation loss | 0.0021 |
| Validation MAE | 0.0365 |
| Validation MSE | 0.0021 |

These training and validation metrics are calculated on scaled data.

## 5. External Validation Results

The trained-model evaluation notebook produced the following results for four monitoring stations:

| Station | MAE | RMSE | R² |
|---|---:|---:|---:|
| 80T | 1.9263 | 2.3157 | 0.8386 |
| 63T | 2.7492 | 4.3799 | 0.1031 |
| 78T | 1.6989 | 2.0772 | 0.6292 |
| 62T | 3.7433 | 4.8350 | 0.3759 |
| **Average** | **2.5294** | **3.4020** | **0.4867** |

## 6. Comparison with the Original Paper

The paper reports the following external validation averages:

- MAE: 1.38
- R²: 0.90

The reproduced results were:

- MAE: 2.5294
- R²: 0.4867

Therefore, the reproduced results do not exactly match the paper.

The differences may be related to model checkpoint selection, training configuration, preprocessing, or evaluation procedures. These possibilities require further verification.

## 7. Observations

- Station 80T achieved the highest R² value (0.8386).
- Station 78T achieved the lowest MAE (1.6989).
- Station 63T had a relatively low R² value (0.1031).
- Station 62T had the highest MAE (3.7433).

This indicates that the forecasting performance varied across monitoring stations.

## 8. Limitations

- The executed learning rate was 0.001, while the original repository documentation specifies 0.0001.
- The external validation checkpoint needs to be verified to determine whether it was generated during this reproduction or supplied by the original authors.
- The external validation procedure and preprocessing need further examination before claiming an exact reproduction.

## 9. Conclusion

The reproduction successfully executed the PM2.5 forecasting workflow using the publicly available datasets and implementation.

Although the reproduced external validation metrics differed from those reported in the paper, the experiments provide useful evidence about the model's performance and the challenges involved in reproducing published research.

## 10. Acknowledgement

The original research paper, implementation, and datasets are credited to their respective authors. This repository documents an academic reproduction and the modifications made during execution.
