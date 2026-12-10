# Credit Risk & Model Evaluation (XGBoost & ROC Analysis)

This repository contains Jupyter Notebooks, datasets, and reference materials focused on classification modeling, **XGBoost**, and **Model Evaluation** techniques (including ROC curves) using credit data.

---

## 📂 Repository Structure

| File | Description |
| :--- | :--- |
| **`XGBOOST.ipynb`** | Implementation and training of an eXtreme Gradient Boosting (XGBoost) classification model. |
| **`ROC.ipynb`** | Code and visualizations for evaluating classifier performance using Receiver Operating Characteristic (ROC) curves and AUC scores. |
| **`model.ipynb`** | Core machine learning workflow covering data preprocessing, model building, and baseline evaluation. |
| **`practice.ipynb`** | Experimental notebook for testing algorithms, tuning hyperparameters, and running practice exercises. |
| **`credit.csv`** | Dataset used for training and testing the credit classification models. |
| **`ModelEvaluation.pdf`** | Reference guide/notes covering key classification metrics (Confusion Matrix, Precision, Recall, F1-Score, ROC-AUC). |

---

## 🛠️ Technologies & Libraries Used

* **Language:** Python 3.x
* **Environment:** Jupyter Notebook
* **Core Libraries:**
  * `pandas` & `numpy` (Data manipulation and preprocessing)
  * `scikit-learn` (Train-test split, baseline models, ROC-AUC & evaluation metrics)
  * `xgboost` (Gradient boosting classifier)
  * `matplotlib` & `seaborn` (Plotting ROC curves and performance charts)

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone (https://github.com/adhil-pc/Model-Evaluation-Basics)
cd <repository-folder>
```

### 2. Set Up a Virtual Environment & Install Dependencies
```bash
python -m venv venv
# Activate on Windows (PowerShell):
.\venv\Scripts\Activate.ps1

pip install pandas numpy scikit-learn xgboost matplotlib seaborn jupyter
```

### 3. Launch Jupyter Notebook
```bash
jupyter notebook
```
Open **`model.ipynb`**, **`XGBOOST.ipynb`**, or **`ROC.ipynb`** to explore the code and outputs.

---

## 📊 Key Concepts Covered

* **Gradient Boosting (`XGBoost`):** Building boosted decision trees for tabular credit classification.
* **Threshold & Curve Analysis (`ROC-AUC`):** Evaluating the trade-off between True Positive Rate (Sensitivity) and False Positive Rate across classification thresholds.
* **Performance Metrics:** Reviewing precision, recall, F1-score, and confusion matrices as detailed in `ModelEvaluation.pdf`.
