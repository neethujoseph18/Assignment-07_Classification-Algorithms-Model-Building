
# Assignment 07 - Classification Algorithms Model Building

## Project Overview

This project implements and compares five supervised machine learning classification algorithms using the Breast Cancer Wisconsin dataset available in Scikit-learn.

The objective is to classify tumours as malignant or benign, evaluate the performance of different classification algorithms, and identify the best and worst performing models.

## Dataset Description

- Dataset: Breast Cancer Wisconsin Dataset
- Source: sklearn.datasets.load_breast_cancer
- Total samples: 569
- Number of features: 30
- Target classes:
  - 0 - Malignant (212 samples)
  - 1 - Benign (357 samples)
- Missing values: 0
- Duplicate rows: 0

## Data Preprocessing

The following preprocessing steps were performed:

- Loaded the dataset into a Pandas DataFrame.
- Performed exploratory data analysis.
- Checked for missing values and duplicate records.
- Separated independent features and the target variable.
- Split the dataset into 80% training and 20% testing data.
- Used stratified sampling to maintain class proportions.
- Applied StandardScaler for feature standardization.
- Prevented data leakage by fitting the scaler only on training data.

## Classification Algorithms

The following five classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Support Vector Machine (SVM)
5. K-Nearest Neighbors (KNN)

## Model Evaluation Metrics

The performance of each classification model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

Malignant (0) was considered the positive class when calculating Precision, Recall and F1-Score.

## Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 98.25% | 0.9762 | 0.9762 | 0.9762 |
| Decision Tree | 91.23% | 0.8478 | 0.9286 | 0.8864 |
| Random Forest | 95.61% | 0.9512 | 0.9286 | 0.9398 |
| SVM | 98.25% | 0.9762 | 0.9762 | 0.9762 |
| KNN | 95.61% | 0.9512 | 0.9286 | 0.9398 |

## Data Visualization

The following visualizations were created using Matplotlib and Seaborn:

- Classification model accuracy comparison.
- Accuracy, Precision, Recall and F1-Score comparison.
- Confusion matrix heatmaps for all five models.

## Key Findings

- Logistic Regression and SVM achieved the highest accuracy of 98.25%.
- Decision Tree recorded the lowest accuracy of 91.23%.
- Random Forest performed better than the individual Decision Tree.
- Feature scaling was applied to Logistic Regression, SVM and KNN.
- Recall is particularly important in medical classification because incorrectly predicting a malignant tumour as benign can have serious consequences.

## Conclusion

Based on the evaluation results, Logistic Regression and Support Vector Machine (SVM) were identified as the best-performing classification models for this particular train-test split.

Decision Tree was identified as the lowest-performing model.

Further improvements could be achieved through cross-validation and hyperparameter tuning.

This project demonstrates the application of supervised machine learning techniques, data preprocessing, model building, performance evaluation and model comparison using a real-world dataset.

This project is intended for educational purposes and is not a clinically validated diagnostic tool.

## Technologies and Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## How to Run the Project

1. Download the Jupyter Notebook from this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Install the required Python libraries if necessary.
4. Run all cells sequentially to view the results.

The dataset is loaded directly from the Scikit-learn library. No external dataset download is required.

## Author

**Neethu Joseph**


Entri | Batch DS14
