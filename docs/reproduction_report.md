# Reproduction Report: Hat Yai PM2.5 Forecasting

## 1. Introduction

This project reproduces experiments from the research paper:

**Deep learning and statistical approaches for area-based PM2.5 forecasting in Hat Yai, Thailand (2025).**

The main objective is to investigate the performance of deep learning approaches for forecasting PM2.5 concentrations using historical air-quality observations.

The reproduction follows the publicly available implementation provided by the original authors, with experiments executed using Kaggle Notebook.

**Original resources:**
- Research paper: https://doi.org/10.1186/s40537-025-01079-9
- GitHub repository: https://github.com/kasikrit/PM2.5-analysis
- Original Kaggle notebook: https://www.kaggle.com/code/kasikritdamkliang/pm-analysis-train-and-validate

## 2. Dataset

Two datasets from the original authors' public GitHub repository were used.

### 2.1 Main Dataset

File: `pm2013_2023.csv`

- Number of observations: 3,013
- Number of columns: 5
- Time period: 2013–2023
- Target variable: PM2.5 concentration (`PM`)
- Missing values: None

### 2.2 External Validation Dataset

File: `PM2.5(2023)-selected-app.csv`

- Number of observations: 146
- Number of columns: 6
- Monitoring stations: 44T, 62T, 63T, 78T and 80T
- Selected stations for evaluation: 80T, 63T, 78T and 62T
- Missing values in the selected station columns: None

Dataset sources:

- Main dataset: https://raw.githubusercontent.com/kasikrit/PM2.5-analysis/master/pm2013_2023.csv
- External dataset: https://raw.githubusercontent.com/kasikrit/PM2.5-analysis/master/PM2.5%282023%29-selected-app.csv

## 3. Methodology

The reproduction followed the authors' publicly available Kaggle notebook and implementation.

The ConvLSTM1D-BiLSTM model was used for PM2.5 forecasting.

### 3.1 Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the historical PM2.5 observations using Pandas.
2. Applied MinMaxScaler to normalize the PM2.5 values.
3. Prepared time-series input and output sequences using a sliding-window approach.
4. Used an input window of seven observations and an output window of one observation.
5. Applied a stride of six when generating sequences.

### 3.2 Model Architecture

The implemented model consists of:

- ConvLSTM1D layers with 64 and 128 filters.
- Batch Normalization layers.
- Dropout layers.
- A Conv3D layer with 32 filters.
- TimeDistributed Flatten.
- Bidirectional LSTM with 64 units.
- Dense output layer.

The model contains 671,649 total parameters, including 671,265 trainable parameters.

### 3.3 Training Configuration

| Parameter | Value |
|---|---:|
| Model | ConvLSTM1D-BiLSTM |
| Input window | 7 |
| Output window | 1 |
| Stride | 6 |
| Batch size | 2 |
| Epochs | 50 |
| Learning rate | 0.001 |
| Optimizer | Adam |
| Loss function | Mean Squared Error |
| Training/test sequence split | 80% / 20% |
| Validation split | 30% of the training sequences |

The model was trained using TensorFlow and Keras in Kaggle Notebook.

## 4. Training Results

The model completed all 50 training epochs.

The final recorded training and validation metrics were:

| Metric | Training | Validation |
|---|---:|---:|
| Loss | 0.006986 | 0.003718 |
| MAE | 0.063896 | 0.049717 |
| MSE | 0.006986 | 0.003718 |

These metrics were calculated on normalized PM2.5 values.

The training history was saved to `logs/training_history.csv` for further inspection.

The best checkpoint was saved using the ModelCheckpoint callback, which monitors validation loss.

Checkpoint filename:

`Model-ConvLSTM1D-BiLSTM-pm-7-1-6-bs2-50ep.hdf5`

## 5. Main Test Evaluation

After training, the saved model checkpoint was loaded and evaluated using the held-out test sequences from the main dataset.

The predictions were transformed back to the original PM2.5 scale before calculating the evaluation metrics.

| Metric | Result |
|---|---:|
| MSE | 7.199103 |
| MAE | 2.177056 |
| RMSE | 2.683114 |
| R² | 0.632607 |

The model achieved an MAE of approximately 2.18 PM2.5 units and an R² score of approximately 0.63 on the main test sequences.

## 6. Additional Classification Evaluation

Although the forecasting model performs regression, an additional classification evaluation was conducted by converting continuous PM2.5 values into categories using the original `categorize()` function.

### 6.1 Classification Results

| Metric | Result |
|---|---:|
| Accuracy | 0.69 |
| Macro Precision | 0.80 |
| Macro Recall | 0.80 |
| Macro F1-score | 0.79 |
| Weighted F1-score | 0.69 |

### 6.2 Category-wise Performance

| Category | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Level 1 | 0.77 | 0.58 | 0.66 | 52 |
| Level 2 | 0.63 | 0.81 | 0.71 | 47 |
| Level 3 | 1.00 | 1.00 | 1.00 | 2 |

The test dataset contained 101 observations across three observed categories.

The model achieved 69% classification accuracy. However, the perfect score for Level 3 should be interpreted cautiously because that category contained only two observations.

This classification evaluation is an additional assessment of the regression predictions, not a separately trained classification model.

## 7. External Validation Results

The trained model checkpoint was evaluated using measurements from four external monitoring stations.

### 7.1 Results by Station

| Station | MSE | MAE | RMSE | R² |
|---|---:|---:|---:|---:|
| 80T | 6.586874 | 2.194987 | 2.566491 | 0.801777 |
| 63T | 14.072342 | 3.036906 | 3.751312 | 0.342037 |
| 78T | 3.699944 | 1.739162 | 1.923524 | 0.682074 |
| 62T | 19.462097 | 3.688927 | 4.411587 | 0.480374 |
| **Average** | **10.955314** | **2.664996** | **3.163228** | **0.576566** |

### 7.2 Observations

- Station 80T achieved the highest R² score of 0.801777.
- Station 78T achieved the lowest MAE of 1.739162 and RMSE of 1.923524.
- Station 63T achieved the lowest R² score of 0.342037.
- Station 62T had the highest MAE of 3.688927 and RMSE of 4.411587.

The results indicate that the model's evaluation performance varied across monitoring stations.

### 7.3 External Validation Implementation Issue

An issue was identified in the original external validation code.

The code initially selects the next 14 observations:

`y_test = np.array(pm_rescaled_1[input_seqs: input_seqs+14])`

However, when `W_out == 1`, the following statement overwrites the selected observations:

`y_test = y.reshape(-1, 1)`

Consequently, the intended next 14 observations are not used as the evaluation targets.

Instead, the model's predictions are compared against targets generated from the initial sequence data.

Furthermore, the input windows are generated using a stride of six, while the selected future observations are consecutive. Sequence alignment therefore also needs to be considered in a corrected evaluation.

The reported station metrics are retained as results from executing the original implementation. They should not be interpreted as verified forecasting performance on the intended next 14 consecutive external observations.

A corrected external evaluation should be performed separately before making claims about genuine external forecasting performance.

## 8. Comparison with the Original Paper

The paper reports the following external validation averages:

- MAE: 1.38
- R²: 0.90

The previously documented reproduction results were:

- MAE: 2.5294
- R²: 0.4867

The latest executed reproduction produced:

- MAE: 2.6650
- R²: 0.5766

These latest results are based on the current Run 01 execution and replace the previously recorded station metrics.

The reproduced results do not exactly match the values reported in the paper.

Potential factors requiring further investigation include:

- Learning-rate configuration.
- Model checkpoint selection.
- Data preprocessing.
- Sequence preparation and alignment.
- External evaluation procedure.

Because of the identified target-overwriting issue, the external station metrics should not be treated as a direct, verified comparison with the paper's external forecasting results.

## 9. Implementation Differences and Challenges

The following differences and challenges were identified during the reproduction.

### 9.1 Learning Rate Difference

The executed Kaggle notebook uses:

`10e-4 = 0.001`

However, the original repository documentation specifies:

`1e-4 = 0.0001`

The reproduced experiment retained the Kaggle notebook's executed learning rate of 0.001. This discrepancy is documented as an implementation difference.

### 9.2 Dataset Loading

The original notebook's dataset-loading process was adapted to access CSV files directly from the authors' public GitHub repository.

### 9.3 External Validation Issue

The original external validation code overwrites the intended external test targets. This issue was identified and documented without silently modifying the original implementation.

### 9.4 Environment Compatibility

TensorFlow Addons displayed an end-of-life warning during execution, but the import completed successfully and the original callback was retained.

### 9.5 Other Challenges

- Configuring and executing the deep learning model in Kaggle.
- Managing saved model checkpoints.
- Understanding regression and classification evaluation metrics.
- Comparing reproduced results with the paper.
- Identifying differences in the original implementation.

## 10. Limitations and Reproducibility Considerations

The reproduction has several limitations:

1. The executed learning rate differs from the value stated in the original repository documentation.
2. The external validation implementation contains a target-overwriting issue.
3. The reported external station metrics therefore require a corrected evaluation before being interpreted as genuine future forecasting results.
4. The reproduced metrics do not exactly match the paper's reported values.
5. The experiment was executed in a Kaggle environment, and differences in software versions or execution conditions may affect reproducibility.

The notebook, training history, environment information, model checkpoint, evaluation results and documentation are maintained in the GitHub repository.

## 11. Conclusion

The reproduction successfully executed the main PM2.5 forecasting workflow using the publicly available implementation and datasets provided by the original authors.

The ConvLSTM1D-BiLSTM model was trained for 50 epochs and evaluated using held-out test sequences. Additional classification evaluation and four-station evaluation were also performed.

The main test evaluation achieved an MAE of 2.177056 and an R² score of 0.632607.

Although the reproduced results differ from those reported in the original paper, the experiment demonstrates the implementation process and provides a documented record of the observed results and methodological issues.

The identified external validation issue highlights the importance of examining the original implementation carefully when reproducing published research.

## 12. Acknowledgement

The original research paper, implementation and datasets are credited to their respective authors.

This repository documents an academic reproduction conducted for learning and research purposes.
