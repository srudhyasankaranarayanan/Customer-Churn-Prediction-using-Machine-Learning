# Customer Churn Prediction using Machine Learning

## Project Overview

Customer Churn Prediction is a Machine Learning project that predicts whether a customer is likely to leave a company's services or continue using them.

This project uses customer information such as tenure, monthly charges, total charges, contract type, internet service, payment method, and other service-related details to predict customer churn.

The project uses **Logistic Regression**, a supervised machine learning classification algorithm, to identify potential customer churn.

## Objectives

- Analyze customer information to identify churn patterns.
- Preprocess numerical and categorical data.
- Handle missing values in the dataset.
- Convert categorical features into numerical representations.
- Train a Logistic Regression classification model.
- Predict customer churn using testing data.
- Evaluate model performance using classification metrics.

## Technologies and Libraries Used

- Python
- VS Code
- Pandas
- NumPy
- Scikit-learn
- Machine Learning
- Logistic Regression

## Dataset Description

The project uses the **Telco Customer Churn Dataset** stored in:

`Telco-Customer-Churn.csv`

The dataset contains customer-related information and a target column named `Churn`.

### Selected Features

The project uses 13 input features:

| Feature | Description |
|---|---|
| tenure | Number of months the customer has stayed |
| MonthlyCharges | Monthly service charges |
| TotalCharges | Total amount charged |
| SeniorCitizen | Senior citizen status |
| Contract | Customer contract type |
| InternetService | Type of internet service |
| TechSupport | Technical support availability |
| PaymentMethod | Customer payment method |
| Partner | Partner status |
| Dependents | Dependents status |
| PhoneService | Phone service availability |
| OnlineSecurity | Online security availability |
| PaperlessBilling | Paperless billing status |

**Target Variable:** `Churn`

- Yes – Customer leaves the service.
- No – Customer continues the service.

## Project Workflow

### 1. Importing Libraries
Import the required Python libraries and Scikit-learn modules for data processing, model building, and evaluation.

### 2. Loading the Dataset
Load the Telco Customer Churn CSV file using Pandas.

### 3. Data Exploration
- Display the first five records using `head()`.
- Examine column names, data types, and missing values using `info()`.
- Check dataset dimensions using `shape`.

### 4. Feature Selection
Select 13 relevant customer attributes as input features (`X`) and the `Churn` column as the target variable (`y`).

### 5. Data Preprocessing

**Numerical Features:**
- Convert `TotalCharges` into numeric format.
- Handle missing values using median imputation.
- Standardize numerical values using `StandardScaler`.

**Categorical Features:**
- Handle missing values using most frequent value imputation.
- Convert categorical values into numerical format using `OneHotEncoder`.

### 6. Column Transformation
Use `ColumnTransformer` to apply different preprocessing techniques to numerical and categorical features.

### 7. Train-Test Split
Divide the dataset into:
- 80% Training Data
- 20% Testing Data

Use `random_state=42` for reproducibility and `stratify=y` to maintain class proportions.

### 8. Model Building and Training
Build a machine learning pipeline combining preprocessing and Logistic Regression.

Train the model using the training dataset.

### 9. Prediction
Use the trained model to predict customer churn on the testing dataset.

### 10. Model Evaluation
Evaluate the model using:

- Accuracy Score
- Confusion Matrix
- Classification Report
  - Precision
  - Recall
  - F1-Score
  - Support

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for classification problems.

In this project, it predicts whether a customer will leave or continue using a company's services.

The algorithm learns patterns from historical customer information and uses them to classify unseen customer records.

## Model Evaluation

The model performance is evaluated using the following metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Measures the overall percentage of correct predictions |
| Precision | Measures the correctness of positive predictions |
| Recall | Measures how many actual positive cases are identified |
| F1-Score | Balances precision and recall |
| Confusion Matrix | Shows correct and incorrect classifications |

The actual evaluation results are generated when the notebook is executed.

## Project Structure

```text
Customer-Churn-Prediction/
│
├── Customer_churn.ipynb
├── Telco-Customer-Churn.csv
└── README.md
```

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/srudhyasankaranarayanan/Customer-Churn-Prediction-using-Machine-Learning
```

### Step 2: Navigate to the Project Folder

```bash
cd Customer-Churn-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy scikit-learn jupyter
```

### Step 4: Start Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Notebook

Open `Customer_churn.ipynb` and execute all cells sequentially.

**Note:** Keep `Telco-Customer-Churn.csv` in the same project directory as the notebook.

## Applications

- Customer retention strategies
- Identifying customers at risk of leaving
- Understanding customer behaviour
- Improving customer satisfaction
- Supporting business decision-making

## Future Enhancements

- Experiment with additional classification algorithms.
- Improve model performance through hyperparameter tuning.
- Include data visualizations for better understanding.
- Develop an interactive customer churn prediction dashboard.
- Allow users to enter customer details and receive predictions.

## Conclusion

This project demonstrates how Machine Learning can be applied to customer churn prediction using Logistic Regression.

It covers the complete machine learning workflow, including data exploration, feature selection, preprocessing, model training, prediction, and performance evaluation.

The model can help businesses identify customers who may discontinue their services and support better customer retention decisions.

---

**Project Category:** Machine Learning | Supervised Learning | Classification

**Algorithm:** Logistic Regression
