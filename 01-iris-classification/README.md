# 🌸 Project 01 — Iris Flower Classification

**Status:** Completed · **Task:** Multiclass classification · **Tools:** Python, Google Colab, pandas, matplotlib, scikit-learn

## Objective
Predict one of three Iris species (*setosa*, *versicolor*, *virginica*) from four measurements: sepal length, sepal width, petal length, and petal width.

## Notebooks
| Notebook | Purpose |
|---|---|
| [Learning notebook](./ML_01_Iris_Classification.ipynb) | Guided lessons from EDA through cross-validation, model selection, and prediction. Markdown explanations added for readability; original code preserved. |
| [Final assessment](./ML_01_Iris_Final_Assessment.ipynb) | Independent five-task assessment, organized with Markdown headings. |

## Methods
- **Data:** Built-in Iris dataset (150 flowers, four measurements, three balanced species).
- **Split:** 80% training / 20% testing, stratified; random seed 42.
- **Model:** K-Nearest Neighbors (KNN), with K = 3 and K = 5 experiments.
- **Evaluation:** Accuracy, confusion matrix, classification report.
- **Further learning:** StandardScaler, five-fold cross-validation, pipelines, and hyperparameter selection using training data.

## Results
During the guided exercise, the learner reported **100% accuracy (30/30)** on the held-out Iris test split for the initial KNN models. This is a result for that particular small test sample, **not a guarantee of generalization**. The final assessment also reported 100% test accuracy and predicted **virginica** for a flower with measurements `[6.4, 3.1, 5.5, 2.0]`.

## Run the project
1. Open either `.ipynb` notebook in [Google Colab](https://colab.research.google.com/).
2. Choose **Runtime → Run all**, or execute cells in order.
3. All data loads locally from `sklearn.datasets.load_iris`; no external dataset download is needed.

> **Portfolio note:** The assessment notebook retains the learner's original Python code. Notebook output cells were cleared for a lightweight, clean GitHub version; rerunning regenerates the outputs.
