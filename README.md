# Stroke Prediction Using Machine Learning Frameworks

An end-to-end Machine Learning pipeline designed to predict the likelihood of a patient suffering a stroke based on clinical and demographic features (such as age, heart disease, hypertension, BMI, and smoking status). 

## 📌 Project Overview
According to the World Health Organization (WHO), stroke is the 2nd leading cause of death globally. Early prediction using health metrics can significantly reduce risks. This project focuses on handling highly imbalanced medical data and benchmark multiple classification models to optimize for high **Recall** and **F1-Score** to ensure medical safety (minimizing False Negatives).

### 🛠️ Key Pipeline Features
* **Data Preprocessing & Cleaning:** Handled missing values (in BMI), encoded categorical variables (One-Hot & Label Encoding), and applied feature scaling.
* **Imbalance Resolution:** Implemented techniques like **SMOTE** (Synthetic Minority Over-sampling Technique) to address the severe class imbalance in stroke occurrences.
* **Model Benchmarking:** Evaluated several algorithms including **Logistic Regression**, **Decision Trees**, **Random Forest**, and **Gradient Boosting**.

---

## 📊 Evaluation & Results

### Model Comparison Summary
| Model | Accuracy | Precision | Recall (Sensitivity) | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Random Forest + SMOTE** | **XX.X%** | **XX.X%** | **XX.X%** | **XX.X%** |
| Gradient Boosting | XX.X% | XX.X% | XX.X% | XX.X% |
| Logistic Regression | XX.X% | XX.X% | XX.X% | XX.X% |

*(Note: Replace XX.X% with the exact performance metrics from your notebook's classification report).*

### 📈 Visualizations
![Feature Importance](results/feature_importance.png)
*Figure: Feature importance plot revealing that Age, Glucose Level, and Hypertension are the top predictors for stroke risks.*

---

## 📁 Repository Structure
* `notebooks/machine_project_complete_.ipynb`: Full interactive Jupyter Notebook containing data exploratory analysis (EDA), training loops, and evaluation.
* `results/`: Saved evaluation plots, ROC curves, and confusion matrices.

---

## 🚀 How to Run the Project

1. Clone the repository:
```bash
git clone [https://github.com/HananAwadh/stroke-prediction-ml.git](https://github.com/HananAwadh/stroke-prediction-ml.git)
cd stroke-prediction-ml