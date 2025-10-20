# Credit Card Fraud Detection

## Project Overview

This project focuses on building a machine learning model to detect fraudulent credit card transactions. The primary challenge is the highly imbalanced nature of the dataset, where fraudulent transactions account for a very small fraction (0.172%) of the total. The goal is to train a reliable classification model, specifically using Logistic Regression, that can accurately identify these fraudulent activities.

---

## Dataset

The dataset contains credit card transactions made by European cardholders over two days in September 2013. It consists of 284,807 transactions, of which only 492 are fraudulent.

**Key Features:**
* **Time:** Number of seconds elapsed between a transaction and the first transaction in the dataset.
* **V1-V28:** 28 anonymized features, likely the result of a PCA (Principal Component Analysis) transformation to protect user privacy.
* **Amount:** The monetary value of the transaction.
* **Class:** The target variable, where **1** indicates a fraudulent transaction and **0** indicates a legitimate one.

---

## Project Workflow & Expected Output

1.  **Exploratory Data Analysis (EDA):**
    * Loaded the dataset and performed an initial analysis.
    * Used **histograms** to visualize the distribution of all features to understand the data's characteristics.

2.  **Data Preprocessing:**
    * Scaled numerical features like `Time` and `Amount` to ensure they have a similar range, which is important for many machine learning algorithms.

3.  **Model Building:**
    * Split the data into training and testing sets.
    * Trained a **Logistic Regression** model to classify transactions as either fraudulent or legitimate.

4.  **Model Evaluation:**
    * Assessed the model's performance on the test data.
    * Generated a **Classification Report** to get detailed metrics like Precision, Recall, and F1-score.
    * Plotted a **Confusion Matrix** to visualize the model's performance in terms of true positives, true negatives, false positives, and false negatives.

---

## Tools and Libraries

* **Python**
* **Pandas:** For data loading and manipulation.
* **NumPy:** For numerical operations.
* **Matplotlib & Seaborn:** For data visualization (histograms, confusion matrix).
* **Scikit-learn:** For model building (Logistic Regression) and evaluation (Classification Report, Confusion Matrix).
* **Jupyter Notebook:** For interactive development and analysis.