<div align="center">

# 📊 Superstore Sales Prediction

### Machine Learning · Linear Regression

Predicting sales using product quantity and discount information.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-Regression-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

</div>

---

## ✨ Project Overview

This project demonstrates a supervised machine learning workflow using the **Sample Superstore** dataset. A **Linear Regression** model uses `Quantity` and `Discount` as input features to predict `Sales`.

## 🎯 Objective

Build a regression model that estimates sales from:
- **Input features (X):** `Quantity`, `Discount`
- **Target variable (y):** `Sales`

## 🗃️ Dataset Snapshot

| Detail | Value |
|---|---:|
| Dataset | Sample - Superstore |
| File format | CSV |
| Records | 9,994 |
| Columns | 21 |
| Training split | 75% |
| Testing split | 25% |
| Random state | 42 |

## 🧰 Tools & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab / Jupyter Notebook | Notebook environment |
| Pandas | Data loading and handling |
| Scikit-learn | Model training and evaluation |
| Matplotlib | Visualisations |

## 🔄 Machine Learning Workflow

```text
          Sample Superstore CSV
                    │
                    ▼
              Load the data
                    │
                    ▼
          Select features: Quantity,
                  Discount
                    │
                    ▼
            Target variable: Sales
                    │
                    ▼
             Train / Test Split
                  75 / 25
                    │
                    ▼
          Train Linear Regression
                    │
                    ▼
              Predict Sales
                    │
                    ▼
            Evaluate: MAE + R²
```

## 📊 Data Visualisations

The charts below are generated from the supplied dataset and the same Linear Regression setup used in the notebook.

### 1. Actual vs Predicted Sales

Compares model predictions with actual sales. Points closer to the dashed diagonal line indicate more accurate predictions.

![Actual vs Predicted Sales](charts/actual-vs-predicted.png)

### 2. Sales Distribution

Shows the frequency distribution of sales values in the dataset.

![Distribution of Sales](charts/sales-distribution.png)

### 3. Quantity vs Sales

Explores quantity and sales values. Point colour represents the discount; up to 2,500 records are sampled for readability.

![Quantity vs Sales](charts/quantity-vs-sales.png)

## 🧪 Model Configuration

| Parameter | Configuration |
|---|---|
| Learning type | Supervised learning |
| Task | Regression |
| Algorithm | Linear Regression |
| Input features | `Quantity`, `Discount` |
| Target | `Sales` |
| Training data | 75% |
| Testing data | 25% |
| Random state | 42 |

## 📏 Evaluation Metrics

- **Mean Absolute Error (MAE):** Average absolute difference between actual and predicted sales. Lower values indicate smaller average prediction errors.
- **R² Score:** Measures the proportion of variation in sales explained by the model. A value closer to 1 generally indicates a stronger fit.

### Results using the notebook configuration

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 274.0092 |
| R² Score | 0.0349 |

## 📁 Repository Structure

```text
Superstore-Sales-Prediction/
│
├── Machine_Learning_Task1.ipynb
├── Sample - Superstore.csv
├── README.md
└── charts/
    ├── actual-vs-predicted.png
    ├── sales-distribution.png
    └── quantity-vs-sales.png
```

## ▶️ How to Run

### Google Colab
1. Open `Machine_Learning_Task1.ipynb` in Google Colab.
2. Upload `Sample - Superstore.csv` to the Colab session.
3. Ensure the notebook path is `/content/Sample - Superstore.csv`.
4. Run all cells in order.
5. Review the predictions and evaluation metrics.

### Local Jupyter Notebook
1. Clone or download this repository.
2. Install the required packages:

   ```bash
   pip install pandas scikit-learn jupyter
   ```

3. Keep the notebook and CSV file in the same folder.
4. Update the CSV path in the notebook if needed.
5. Open the notebook in Jupyter and run all cells.

## 💡 Learning Outcomes

- Loading and exploring CSV data with Pandas.
- Selecting input features and a target variable.
- Splitting data into training and testing sets.
- Training a Linear Regression model.
- Generating predictions with Scikit-learn.
- Evaluating regression using MAE and R².
- Interpreting basic data visualisations.

## 📝 Conclusion

This project applies Linear Regression to estimate Superstore sales using quantity and discount as input features. It demonstrates the core stages of a regression task, from preparing the data to evaluating and visualising model predictions.

---

<div align="center">

**Machine Learning Task 01 · Superstore Sales Prediction**

*Built with Python | Pandas | Scikit-learn | Matplotlib*

</div>
