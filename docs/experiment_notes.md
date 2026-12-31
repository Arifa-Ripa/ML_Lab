# Experiment Notes: Hat Yai PM2.5 Forecasting Reproduction

## 1. Project Overview

This project reproduces the implementation and experiments from the research paper:

**Deep learning and statistical approaches for area-based PM2.5 forecasting in Hat Yai, Thailand (2025).**

The reproduction follows the publicly available implementation provided by the original authors.

**Original resources:**
- Research paper: https://doi.org/10.1186/s40537-025-01079-9
- GitHub repository: https://github.com/kasikrit/PM2.5-analysis
- Original Kaggle notebook: https://www.kaggle.com/code/kasikritdamkliang/pm-analysis-train-and-validate

The main objective is to reproduce the ConvLSTM1D-BiLSTM PM2.5 forecasting experiment, evaluate its predictions, and document differences between the reproduced implementation and the original research.

## 2. Implementation Environment

The experiment was executed using Kaggle Notebook.

| Component | Configuration |
|---|---|
| Platform | Kaggle Notebook |
| Programming language | Python |
| Notebook format | Jupyter Notebook |
| Deep learning framework | TensorFlow |
| Model API | Keras |
| Main dataset | Authors' public GitHub repository |

The following library versions were recorded from the execution environment:

| Package | Version |
|---|---|
| TensorFlow | 2.13.0 |
| NumPy | 1.24.3 |
| Pandas | 2.0.3 |
| Matplotlib | 3.7.4 |
| Scikit-learn | 1.2.2 |
| TensorFlow Addons | 0.23.0 |
| Livelossplot | 0.6.2 |
| Keras | 2.13.1 |
| h5py | 3.9.0 |

TensorFlow Addons displayed an end-of-life warning during execution. However, the library imported successfully, and the original progress callback was retained.

The complete environment information is maintained in `logs/environment.txt`.

## 3. Dataset Information

### 3.1 Main Dataset

The main dataset was accessed directly from the original authors' public GitHub repository.

Dataset URL:

https://raw.githubusercontent.com/kasikrit/PM2.5-analysis/master/pm2013_2023.csv

Dataset characteristics:

- Number of observations: 3,013
- Number of columns: 5
- Time period: 2013–2023
- Target variable: PM2.5 concentration (`PM`)
- Missing values: None

### 3.2 External Validation Dataset

A separate dataset containing measurements from multiple monitoring stations was used for the external evaluation experiment.

Dataset URL:

https://raw.githubusercontent.com/kasikrit/PM2.5-analysis/master/PM2.5%282023%29-selected-app.csv

Dataset characteristics:

- Number of observations: 146
- Number of columns: 6
- Monitoring stations: 44T, 62T, 63T, 78T and 80T
- Selected stations for evaluation: 80T, 63T, 78T and 62T
- Missing values in the selected station columns: None

## 4. Implementation Approach

The following steps were followed during the reproduction:

1. Accessed the datasets from the original authors' public GitHub repository.
2. Loaded and inspected the historical PM2.5 observations using Pandas.
3. Explored the PM2.5 distribution and visualized the historical time series.
4. Applied MinMaxScaler for data normalization.
5. Prepared time-series input and output sequences using a sliding-window approach.
6. Configured the ConvLSTM1D-BiLSTM forecasting model.
7. Trained the model using the configured training parameters.
8. Saved the trained model checkpoint using ModelCheckpoint.
9. Loaded the saved checkpoint for testing and external station evaluation.
10. Evaluated predictions using MSE, MAE, RMSE and R².
11. Converted continuous predictions into PM2.5 categories for additional classification evaluation.
12. Generated prediction graphs, training graphs and a confusion matrix.

## 5. Model Architecture and Configuration

The implemented model is named `Model-ConvLSTM1D-BiLSTM`.

Its architecture consists of:

- Input layer
- First ConvLSTM1D layer with 64 filters
- Batch Normalization
- Dropout
- Second ConvLSTM1D layer with 128 filters
- Batch Normalization
- Dropout
- Reshape layer
- Conv3D layer with 32 filters
- Dropout
- TimeDistributed Flatten
- Bidirectional LSTM with 64 units
- Dense output layer

The model contains 671,649 total parameters.

### Training Configuration

| Parameter | Configuration |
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
| Validation split | 0.30 |

### Model Checkpoint

The saved checkpoint was:

`Model-ConvLSTM1D-BiLSTM-pm-7-1-6-bs2-50ep.hdf5`

## 6. Experimental Results

### 6.1 Main Test Evaluation

After training, the saved model checkpoint was loaded and evaluated on the held-out test sequences.

| Evaluation Metric | Reproduced Result |
|---|---:|
| MSE | 7.199103 |
| MAE | 2.177056 |
| RMSE | 2.683114 |
| R² Score | 0.632607 |

The model achieved an MAE of approximately 2.18 PM2.5 units and an R² score of approximately 0.63 on the main test dataset.

### 6.2 Classification Evaluation

The continuous PM2.5 predictions were converted into pollution categories using the original `categorize()` function.

The test dataset contained the following actual category distribution:

| Category | Number of observations |
|---|---:|
| Level 1 | 52 |
| Level 2 | 47 |
| Level 3 | 2 |
| Total | 101 |

Classification results:

| Metric | Result |
|---|---:|
| Accuracy | 0.69 |
| Macro Precision | 0.80 |
| Macro Recall | 0.80 |
| Macro F1-score | 0.79 |
| Weighted F1-score | 0.69 |

Category-wise F1-scores:

| Category | F1-score |
|---|---:|
| Level 1 | 0.66 |
| Level 2 | 0.71 |
| Level 3 | 1.00 |

Only two observations belonged to Level 3. Therefore, its perfect classification result should be interpreted cautiously.

### 6.3 External Station Evaluation

The trained model checkpoint was also evaluated using four monitoring stations from the separate external dataset.

| Station | MSE | MAE | RMSE | R² |
|---|---:|---:|---:|---:|
| 80T | 6.586874 | 2.194987 | 2.566491 | 0.801777 |
| 63T | 14.072342 | 3.036906 | 3.751312 | 0.342037 |
| 78T | 3.699944 | 1.739162 | 1.923524 | 0.682074 |
| 62T | 19.462097 | 3.688927 | 4.411587 | 0.480374 |

Average results across the four stations:

| Metric | Average |
|---|---:|
| MSE | 10.955314 |
| MAE | 2.664996 |
| RMSE | 3.163228 |
| R² | 0.576566 |

Station 80T achieved the highest R² score, while station 78T achieved the lowest MAE and RMSE.

The model's prediction performance varied across monitoring stations.

**Important implementation observation:**

In the original external validation code, the following statement selects the next 14 observations:

`y_test = np.array(pm_rescaled_1[input_seqs: input_seqs+14])`

However, the subsequent statement:

`y_test = y.reshape(-1, 1)`

overwrites the previously selected observations when `W_out == 1`.

Consequently, the reported external station metrics are not a verified evaluation against the intended next 14 consecutive observations. They reflect the targets generated from the initial sequence data.

This behavior is documented as an issue in the original implementation. The results are retained to accurately report what the executed code produced. A corrected evaluation should be performed separately before making claims about genuine external forecasting performance.

## 7. Modifications and Differences

The following implementation details and differences were identified:

1. **Dataset loading:** The original notebook's dataset-loading process was adapted to access CSV files directly from the authors' public GitHub repository.

2. **Learning rate discrepancy:** The executed Kaggle notebook uses `10e-4`, which equals 0.001. However, the original GitHub repository documentation specifies `1e-4`, which equals 0.0001. The reproduced experiment retained the Kaggle notebook's executed value of 0.001.

3. **External evaluation issue:** The original external validation code overwrites the intended external test targets. This issue has been documented rather than silently modifying the original implementation.

These differences are retained in the experiment documentation to make the reproduction process transparent.

## 8. Challenges Encountered

The following challenges were encountered during implementation:

- Accessing the original datasets through the public repository.
- Adapting the original notebook's dataset-loading paths.
- Configuring and executing the deep learning model in the Kaggle environment.
- Managing the saved model checkpoint for evaluation.
- Understanding the difference between regression and classification evaluation.
- Comparing reproduced evaluation metrics with the results reported in the paper.
- Identifying an issue in the original external validation code.

## 9. Reproducibility and Project Organization

The repository maintains the implementation notebook, environment information, training logs, model checkpoint, evaluation results and experiment documentation.

The project is organized into the following directories:

- `annotated_papers/`: Annotated research paper.
- `data/`: Dataset source and access documentation.
- `docs/`: Reproduction report and experiment notes.
- `logs/`: Training history, environment information and experiment logs.
- `models/`: Saved model checkpoint.
- `notebooks/`: Implementation notebook.
- `results/`: Evaluation metrics and prediction visualizations.

The notebook and recorded results allow the experiment to be inspected and repeated.

## 10. Acknowledgement

The original research authors are acknowledged for providing the research paper, publicly available implementation and datasets that made this academic reproduction possible.

This project was conducted for academic learning and research reproduction purposes.
