# Experiment Notes: Hat Yai PM2.5 Forecasting Reproduction

## 1. Project Overview

This project reproduces the implementation and experiments from the research paper:

**Deep learning and statistical approaches for area-based PM2.5 forecasting in Hat Yai, Thailand (2025).**

The reproduction follows the publicly available implementation provided by the original authors.

## 2. Implementation Environment

- Platform: Kaggle Notebook
- Programming language: Python
- Deep learning framework: TensorFlow
- Notebook format: Jupyter Notebook

The exact library versions are documented in the root-level `requirements.txt` file.

## 3. Implementation Approach

The following steps were followed:

1. Accessed the datasets from the original authors' public GitHub repository.
2. Loaded the historical PM2.5 observations using Pandas.
3. Applied MinMaxScaler for data normalization.
4. Prepared time-series input and output sequences using a sliding-window approach.
5. Configured the ConvLSTM1D-BiLSTM forecasting model.
6. Trained the model using the configured training parameters.
7. Loaded a model checkpoint for external validation.
8. Evaluated predictions using MSE, MAE, RMSE and R².
9. Generated plots to visualize the prediction performance.

## 4. Implementation Configuration

The main model configuration used in the notebook includes:

| Parameter | Configuration |
|---|---|
| Model | ConvLSTM1D-BiLSTM |
| Input window | 7 |
| Output window | 1 |
| Stride | 6 |
| Batch size | 2 |
| Epochs | 50 |
| Learning rate | 0.001 |

## 5. Modifications and Differences

During implementation, the original notebook's dataset-loading process was adapted to access the CSV files directly from the authors' public GitHub repository.

The learning rate used in the executed notebook was 0.001, whereas the original repository documentation specifies 0.0001.

This difference is documented as an implementation deviation.

## 6. Challenges Encountered

- Accessing the original datasets through the public repository.
- Adapting the original notebook's dataset-loading paths.
- Configuring and executing the deep learning model in the Kaggle environment.
- Managing the model checkpoint for external validation.
- Comparing reproduced evaluation metrics with the results reported in the paper.

## 7. Reproducibility Considerations

The notebook, dataset sources, training logs, evaluation results and reproduction report are maintained in this repository.

The model checkpoint and external-validation procedure should be documented clearly so that the experiment can be independently examined and repeated.

## 8. Project Organization

- `annotated_papers/`: Annotated research paper.
- `data/`: Dataset source and access documentation.
- `docs/`: Reproduction report and experiment notes.
- `logs/`: Training logs.
- `notebooks/`: Implementation notebook.
- `results/`: Evaluation metrics and prediction visualizations.

## 9. Acknowledgement

The original research authors are acknowledged for providing the research paper, implementation and datasets that made this academic reproduction possible.
