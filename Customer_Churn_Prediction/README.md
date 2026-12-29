# Customer Churn Prediction

## Project Description

Customer Churn Prediction is a Machine Learning project that predicts whether a customer is likely to leave a telecommunications company.

The project analyzes customer information, services, contract details, and payment methods to identify patterns related to customer churn.

A Logistic Regression model was trained and optimized using GridSearchCV to improve prediction performance.

The project also includes an interactive Streamlit web application that allows users to enter customer information and receive churn predictions.

## Dataset

- **Dataset:** Telco Customer Churn
- **File:** `Telco-Customer-Churn.csv`
- **Rows:** 7,043
- **Original Columns:** 21
- **Target Column:** Churn

The dataset contains customer demographic information, subscribed services, contract types, payment methods, and billing information.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Streamlit
- Joblib
- Jupyter Notebook

## Project Workflow

1. Data loading and inspection.
2. Exploratory Data Analysis (EDA).
3. Data cleaning and preprocessing.
4. Handling missing values.
5. Categorical feature encoding.
6. Splitting data into training and testing sets.
7. Feature scaling.
8. Logistic Regression model training.
9. Hyperparameter tuning using GridSearchCV.
10. Model evaluation.
11. Saving the trained model.
12. Building an interactive Streamlit application.

## Live Demo

The deployed application will be available here:

[Streamlit App](https://2-customer-churn-prediction-akpaatze7txmabw7l5yxg5.streamlit.app/)

## Run the Project Locally

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd Customer_Churn_Prediction
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
streamlit run app.py
```

## Project Structure

```text
Customer_Churn_Prediction/
├── data/
├── model/
├── customer_churn.ipynb
├── app.py
├── requirements.txt
├── README.md
└── CONTRIBUTIONS.md
```

## Team Members

- Ahmed Atef Elgendy
- Zakaria Yehia Zekry

For more details, see [CONTRIBUTIONS.md](CONTRIBUTIONS.md).
## GitHub Repository

[View Project on GitHub](https://github.com/Ahmedelgendyatef/2.-Customer-Churn-Prediction)
