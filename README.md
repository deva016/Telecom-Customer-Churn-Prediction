# 📊 Telecom Customer Churn Prediction

This project aims to analyze telecom customer data (demographics, services, billing, and tenure) to **predict customer churn** (whether a customer will leave the company or not). By leveraging **Exploratory Data Analysis (EDA)** and **Machine Learning models**, we identify key factors that influence churn and build predictive models to assist telecom providers in customer retention strategies.

---

## 📌 Project Overview
- **Objective:** Predict whether a customer will churn based on historical data.  
- **Dataset:** [Telco Customer Churn Dataset](https://www.kaggle.com/blastchar/telco-customer-churn)  
- **Approach:**  
  1. Data preprocessing & cleaning  
  2. Exploratory Data Analysis (EDA)  
  3. Feature encoding & scaling  
  4. Model building with ML algorithms  
  5. Model evaluation & comparison  
  6. Feature importance analysis  
- **Best Performing Model:** Random Forest Classifier (Accuracy ~82%)  

---

## 📂 Dataset Description

| Column             | Description |
|--------------------|-------------|
| `customerID`       | Unique customer ID |
| `gender`           | Male/Female |
| `SeniorCitizen`    | Whether customer is senior citizen (0,1) |
| `Partner`          | Has a partner (Yes/No) |
| `Dependents`       | Has dependents (Yes/No) |
| `tenure`           | Months with company |
| `PhoneService`     | Phone service (Yes/No) |
| `MultipleLines`    | Multiple lines (Yes/No/No phone service) |
| `InternetService`  | DSL/Fiber optic/No |
| `OnlineSecurity`   | Online security (Yes/No/No internet service) |
| `OnlineBackup`     | Online backup (Yes/No/No internet service) |
| `DeviceProtection` | Device protection (Yes/No/No internet service) |
| `TechSupport`      | Technical support (Yes/No/No internet service) |
| `StreamingTV`      | Streaming TV (Yes/No/No internet service) |
| `StreamingMovies`  | Streaming Movies (Yes/No/No internet service) |
| `Contract`         | Contract type (Month-to-month, One year, Two year) |
| `PaperlessBilling` | Paperless billing (Yes/No) |
| `PaymentMethod`    | Payment method (Electronic check, Bank transfer, etc.) |
| `MonthlyCharges`   | Monthly bill |
| `TotalCharges`     | Total charges |
| `Churn`            | Target variable (Yes/No) |

---

## 🛠️ Tech Stack

- **Languages:** Python (NumPy, Pandas)
- **Visualization:** Matplotlib, Seaborn
- **ML Models:**  
  - Decision Tree Classifier  
  - Random Forest Classifier  
  - K-Nearest Neighbors (KNN)  
- **Tools:** Jupyter Notebook, Scikit-learn  

---

## 🔎 Exploratory Data Analysis (EDA)

Key insights:  
- Senior citizens have **lower churn** rates.  
- Customers without partners or dependents are **more likely to churn**.  
- Customers with **short tenure (<5 months)** and **month-to-month contracts** show higher churn.  
- High **monthly charges** increase churn probability, while **higher total charges** are associated with lower churn (long-term loyal customers).  
- Streaming services reduce churn compared to customers without them.  

---

## ⚙️ Data Preprocessing

1. Dropped `customerID` column.  
2. Handled missing values in `TotalCharges`.  
3. Removed duplicates & outliers.  
4. Converted categorical features to numeric using **Label Encoding**.  
5. Standardized continuous variables (`tenure`, `MonthlyCharges`, `TotalCharges`).  

---

## 🤖 Model Building & Evaluation

### Models Implemented:
1. **Decision Tree Classifier**  
   - Training Accuracy: ~80%  
   - F1 Score: 0.70  

2. **Random Forest Classifier** ✅ (Best Model)  
   - Training Accuracy: ~83%  
   - Test Accuracy: **82%**  
   - F1 Score: 0.73  

3. **K-Nearest Neighbors (KNN)**  
   - Training Accuracy: ~82%  
   - F1 Score: 0.67  

### Metrics Used:
- Accuracy  
- Precision, Recall, F1-Score  
- Confusion Matrix  
- Mean Squared Error (MSE), Mean Absolute Error (MAE)  

---

## 📈 Results & Insights
- **Random Forest Classifier** outperformed other models with the highest accuracy and F1 score.  
- **Most Important Features for Churn Prediction:**  
  - Tenure  
  - Contract type  
  - Monthly charges  
  - Total charges  

---

## 🚀 How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/telecom-churn-prediction.git
   cd telecom-churn-prediction
