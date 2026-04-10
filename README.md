# Rice Species Classification — Lecturer Solution

Binary classifier distinguishing **Arborio** vs **Jasmine** rice varieties using morphological and shape features.

This is the reference solution for the Machine Learning Assignment. Use it as a guide after you've attempted the problem yourself.

---

## Dataset

Download the Rice Image Dataset from either source below and place the CSV in the same directory as the notebook:

- [UCI ML Repository](https://archive.ics.uci.edu/dataset/545/rice+cammeo+and+osmancik)  
- [Kaggle](https://www.kaggle.com/datasets/muratkokludataset/rice-image-dataset)

Expected filename: `riceClassification.csv`  
Filter to keep only `Arborio` and `Jasmine` rows — the notebook handles this automatically.

---

## Setup

### 1. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn ipywidgets
```

Or with conda:

```bash
conda install numpy pandas matplotlib seaborn scikit-learn ipywidgets
```

### 2. Enable the interactive widget (important!)

```bash
jupyter nbextension enable --py widgetsnbextension
```

If you're using JupyterLab:

```bash
pip install jupyterlab-widgets
```

### 3. Run the notebook

```bash
jupyter notebook rice_classification_solution.ipynb
```

Run all cells top-to-bottom: **Kernel → Restart & Run All**

---

## What's Inside

| Section | What it covers |
|---|---|
| 1. Imports & Setup | Libraries, random seed |
| 2. Data Loading & Analysis | Class distribution, missing values, outlier check |
| 3. EDA | Distribution plots, correlation matrix, box plots, pairplot |
| 4. Preprocessing | Train/val/test split (70/15/15), StandardScaler |
| 5. Model Training | Logistic Regression, Random Forest, SVM, KNN, Naive Bayes + GridSearchCV |
| 6. Evaluation | Accuracy, Precision, Recall, Confusion Matrices |
| 7. Test Set Evaluation | Final evaluation + generalisation check |
| 8. Critical Analysis | Misclassification analysis, model comparison discussion |
| 9. Prediction Widget | Interactive form — enter features, get a prediction |

---

## Notes for Students

- The test set is evaluated **once**, at the end. Evaluating on the test set during tuning is data leakage.
- The scaler is fitted only on training data. Fitting on the full dataset is a common mistake.
- Accuracy is a reasonable metric here because classes are balanced — but always report precision and recall too.
- The interactive widget uses the best-performing model automatically.

---

## Environment

Tested with Python 3.10+, scikit-learn 1.3+, and Jupyter Notebook 6.x / JupyterLab 4.x.
