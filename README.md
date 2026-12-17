# Logistic-Regression-Breast-Cancer-Classification
Implementation of a binary classification model using Logistic Regression and the Breast Cancer Wisconsin dataset. Includes data exploration, train-test splitting, feature standardization, model training, evaluation using accuracy, confusion matrix, precision, recall, ROC-AUC, and threshold tuning using Python and Scikit-learn.
# Logistic Regression – Breast Cancer Classification

## Project Overview
This project implements a binary classification model using Logistic Regression to classify breast cancer cases as **Malignant** or **Benign**.

The project uses Python and Scikit-learn to train and evaluate the model using the Breast Cancer Wisconsin dataset.

## Objective
To build a binary classification model using Logistic Regression and understand how classification models make predictions and how their performance is evaluated.

## Dataset
- **Dataset:** Breast Cancer Wisconsin Dataset
- **Source:** Scikit-learn built-in dataset
- **Total Samples:** 569
- **Features:** 30 numerical features
- **Target Classes:** Malignant and Benign

The dataset is loaded directly using `load_breast_cancer()` from Scikit-learn.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Tasks Performed

### 1. Data Loading and Exploration
- Loaded the Breast Cancer Wisconsin dataset.
- Converted the dataset into a Pandas DataFrame.
- Checked dataset dimensions, columns, missing values, and target distribution.

### 2. Train-Test Split
- Separated the input features and target variable.
- Divided the dataset into training and testing sets.
- Used 80% data for training and 20% for testing.

### 3. Feature Standardization
- Applied StandardScaler to standardize the input features.
- Fitted the scaler on training data and transformed both training and testing data.

### 4. Logistic Regression Model
- Created a Logistic Regression model.
- Trained the model using the standardized training data.
- Generated predictions on the testing data.

### 5. Model Evaluation
Evaluated the model using:
- Accuracy
- Confusion Matrix
- Precision
- Recall
- Classification Report
- ROC-AUC Score

### 6. ROC Curve
- Calculated False Positive Rate and True Positive Rate.
- Plotted the ROC curve to evaluate the model's classification performance.

### 7. Threshold Tuning
- Used predicted probabilities to change the classification threshold to 0.3.
- Compared the confusion matrix and classification report after changing the threshold.

## Project Structure

```text
Logistic-Regression-Breast-Cancer-Classification/
│
├── LogisticRegression4.ipynb
└── README.md
```

## How to Run
1. Clone or download this repository.
2. Open `LogisticRegression4.ipynb` in Google Colab or Jupyter Notebook.
3. Run the notebook cells sequentially.
4. Review the model predictions, evaluation metrics, and visualizations.

## Learning Outcomes
- Understood binary classification.
- Learned how Logistic Regression works.
- Practiced train-test splitting and feature standardization.
- Learned how to evaluate a classification model.
- Understood confusion matrices and ROC-AUC.
- Practiced changing classification thresholds.

## Conclusion
Successfully implemented a Logistic Regression model using the Breast Cancer Wisconsin dataset. Evaluated its performance using multiple classification metrics and explored how threshold tuning affects predictions.

**Note:** This project is for educational purposes and is not intended for medical diagnosis.
