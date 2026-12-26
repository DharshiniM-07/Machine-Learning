::: {align="center"}
# 📊 Telecom Customer Churn Prediction

### Machine Learning Task 2 · Logistic Regression

```{=html}
<p>
```
`<img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python">`{=html}
`<img src="https://img.shields.io/badge/Scikit--learn-Logistic%20Regression-orange?logo=scikitlearn&logoColor=white" alt="Scikit-learn">`{=html}
`<img src="https://img.shields.io/badge/Model%20Accuracy-80.98%25-brightgreen" alt="Accuracy">`{=html}
`<img src="https://img.shields.io/badge/Project-Machine%20Learning-purple" alt="Machine Learning">`{=html}
```{=html}
</p>
```
**Predicting whether a telecommunications customer is likely to leave
the service.**
:::

------------------------------------------------------------------------

## 📌 Project Overview

Customer churn occurs when a customer stops using a company's service.
Predicting churn helps a telecom company identify customers who may
leave and take steps to improve customer retention.

This project builds a **Logistic Regression classification model** using
customer information such as tenure, monthly charges, total charges,
contract type, internet service and payment method.

## 🎯 Objectives

-   Explore the telecom customer churn dataset.
-   Prepare numerical and categorical features for machine learning.
-   Train a Logistic Regression model.
-   Predict whether a customer will churn.
-   Evaluate the model using accuracy and a confusion matrix.

## 🗂️ Project Files

  ----------------------------------------------------------------------------
  File                                     Description
  ---------------------------------------- -----------------------------------
  `Machine_Learning_Task_2.ipynb`          Google Colab/Jupyter Notebook
                                           containing the complete Python
                                           workflow.

  `WA_Fn-UseC_-Telco-Customer-Churn.csv`   Dataset used to train and evaluate
                                           the model.

  `README.md`                              Project documentation.
  ----------------------------------------------------------------------------

## 📁 Dataset Description

The supplied CSV contains **7,043 customer records and 21 columns**.

Some important columns used in this project:

  -----------------------------------------------------------------------
  Feature                             Description
  ----------------------------------- -----------------------------------
  `tenure`                            Number of months the customer has
                                      stayed with the company.

  `MonthlyCharges`                    Monthly amount charged to the
                                      customer.

  `TotalCharges`                      Total amount charged to the
                                      customer.

  `Contract`                          Customer's contract type.

  `InternetService`                   Type of internet service.

  `PaymentMethod`                     Customer's payment method.

  `Churn`                             Target variable indicating whether
                                      the customer left.
  -----------------------------------------------------------------------

**Target values:** `Yes` = 1 (churn), `No` = 0 (did not churn).

### Customer churn distribution

The dataset contains 5,174 customers who did not churn and 1,869
customers who churned.

``` mermaid
pie showData
    title Customer Churn Distribution (7,043 records)
    "No Churn — 5,174" : 5174
    "Churn — 1,869" : 1869
```

## 🛠️ Technologies and Libraries

-   **Python** -- Programming language.
-   **Pandas** -- Loading and handling the dataset.
-   **Scikit-learn** -- Splitting data, scaling features, training the
    model and evaluating predictions.

Libraries imported in the notebook:

``` python
import pandas as pd

from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, confusion_matrix
```

## ⚙️ Project Workflow

1.  **Import libraries** -- Load Pandas and the required Scikit-learn
    tools.
2.  **Load dataset** -- Read the CSV file into a Pandas DataFrame.
3.  **Select input features** -- Use `tenure`, `MonthlyCharges`,
    `TotalCharges`, `Contract`, `InternetService` and `PaymentMethod`.
4.  **Select target variable** -- Convert `Churn` values from Yes/No
    into 1/0.
5.  **Convert data types** -- Convert `TotalCharges` into numeric
    values; invalid entries become missing values.
6.  **Handle missing values** -- Fill missing numeric feature values
    with their median.
7.  **Encode categorical data** -- Apply one-hot encoding using
    `pd.get_dummies()`.
8.  **Split the dataset** -- Use an 80% training set and a 20% testing
    set with `random_state=42`.
9.  **Scale features** -- Apply `StandardScaler`, fitting it on the
    training data.
10. **Train the model** -- Fit a Logistic Regression classifier.
11. **Make predictions** -- Predict churn labels for the test data.
12. **Evaluate the model** -- Calculate accuracy and display the
    confusion matrix.

## 📈 Model Performance

The notebook produced the following test results:

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Accuracy`</strong>`{=html}
```{=html}
</summary>
```
**80.98%**

```{=html}
</details>
```
### Confusion Matrix

The confusion matrix is arranged as `[[TN, FP], [FN, TP]]`.

  Actual / Predicted       Predicted: No Churn   Predicted: Churn
  ---------------------- --------------------- ------------------
  **Actual: No Churn**                     937                 99
  **Actual: Churn**                        169                204

-   **937** -- Correctly predicted customers who did not churn.
-   **99** -- Customers predicted to churn but who did not.
-   **169** -- Customers who churned but were predicted not to.
-   **204** -- Correctly predicted customers who churned.

``` mermaid
xychart-beta
    title "Confusion Matrix Counts"
    x-axis ["True Negative", "False Positive", "False Negative", "True Positive"]
    y-axis "Number of customers" 0 --> 1000
    bar [937, 99, 169, 204]
```

## 🚀 How to Run the Project

### Option 1: Google Colab

1.  Download `Machine_Learning_Task_2.ipynb` and
    `WA_Fn-UseC_-Telco-Customer-Churn.csv` from this repository.
2.  Open [Google Colab](https://colab.research.google.com/).
3.  Upload and open the notebook.
4.  Upload the CSV dataset to the Colab session.
5.  Run the notebook cells in order.

The notebook currently reads the dataset using:

``` python
df = pd.read_csv("/content/WA_Fn-UseC_-Telco-Customer-Churn.csv")
```

Make sure the CSV is uploaded to the Colab session with this exact
filename, or update the path if you save it elsewhere.

### Option 2: Run locally

Install the required libraries:

``` bash
pip install pandas scikit-learn jupyter
```

Keep the notebook and CSV in the same folder. If running locally, change
the dataset path to:

``` python
df = pd.read_csv("WA_Fn-UseC_-Telco-Customer-Churn.csv")
```

Then open the notebook using Jupyter:

``` bash
jupyter notebook
```

## 💡 Key Learning Outcomes

-   Understanding a binary classification problem.
-   Selecting input features and a target variable.
-   Converting categorical data into numerical form.
-   Handling missing values.
-   Splitting data into training and testing sets.
-   Applying feature scaling.
-   Training a Logistic Regression model.
-   Evaluating predictions using accuracy and a confusion matrix.

## 🔮 Future Improvements

-   Compare Logistic Regression with Decision Tree, Random Forest and
    other classification algorithms.
-   Evaluate precision, recall, F1-score and ROC-AUC.
-   Use cross-validation and tune model hyperparameters.
-   Investigate class imbalance and ways to improve churn detection.
-   Build a simple interface to enter customer details and display a
    prediction.

## 👩‍💻 Author

**Priya Dharshini M.**

Machine Learning Task 2

------------------------------------------------------------------------

::: {align="center"}
**Thank you for visiting this project!** ⭐

*Learning Machine Learning, one project at a time.*
:::
