# 📊 Hero FinCorp Loan Analysis

## 📌 Project Overview
This project analyzes Hero FinCorp's loan portfolio to identify default risks, understand customer behavior, and improve profitability using data analysis techniques.

---

## 🎯 Objective
- Identify factors contributing to loan defaults  
- Analyze customer demographics and loan attributes  
- Evaluate risk distribution across customer segments  
- Provide actionable recommendations  

---

## 📂 Dataset Description
The project uses multiple datasets:

- **Customers Data** → Customer details (income, credit score, employment, etc.)
- **Loans Data** → Loan details (amount, interest rate, EMI, etc.)
- **Defaults Data** → Default and recovery information
- **Transactions Data** → Payment and transaction records
- **Branch Data** → Branch performance metrics  

---

## ⚙️ Tools & Technologies
- Python 🐍
- Pandas (Data Analysis)
- Matplotlib & Seaborn (Visualization)
- Google Colab / Jupyter Notebook

---

## 🔍 Analysis Performed

### ✔ Data Cleaning
- Checked for missing values  
- Verified data consistency  
- Created `Default_Flag` column  

### ✔ Data Merging
- Combined customer and loan datasets using `Customer_ID`

### ✔ Exploratory Data Analysis (EDA)
- Distribution of income, credit score, EMI  
- Default vs non-default comparison  

### ✔ Customer Segmentation
- Grouped customers by income and credit score  
- Analyzed default rates across segments  

---

## 📊 Key Insights
- Default and non-default customers are almost equally distributed  
- No strong relationship between:
  - Credit Score and Default  
  - Income and Default  
  - Loan Amount and Default  
- EMI distribution is similar across both groups  
- Default risk appears uniformly distributed  

---

## 📈 Visualizations
- Credit Score vs Default  
- Income vs Default  
- EMI vs Default (Boxplot)  
- Correlation Heatmap  

---

## 🧠 Conclusion
The dataset does not show strong patterns for default prediction using individual variables. Default behavior appears uniformly distributed across customer segments.

---

## 💡 Recommendations
- Use machine learning models for better prediction  
- Collect more realistic and diverse data  
- Include behavioral metrics (payment history, spending habits)  
- Monitor all customer segments equally  

---

## 📁 Project Structure
