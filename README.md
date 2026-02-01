# 🛒 Cart Abandonment Analysis  
## *What Makes Shoppers Leave Without Buying?*

---

## 📌 Project Overview

Cart abandonment is one of the biggest challenges in e-commerce, leading to significant revenue loss despite high user engagement.  
This project focuses on analyzing real user session data to uncover **why shoppers abandon their carts** and how businesses can reduce drop-offs using **data-driven insights**.

The analysis combines **exploratory data analysis (EDA)**, **behavioral insights**, and **predictive modeling**, supported by an interactive **Tableau dashboard** for business decision-making.

---

## 🎯 Problem Statement

Despite strong website traffic and high product views, many users leave without completing purchases.  
The core challenge is to:

- Identify **behavioral patterns** leading to cart abandonment  
- Understand the impact of **device type, traffic source, and engagement metrics**  
- Predict **which sessions are most likely to abandon**

---

## 🧠 Objectives

- Analyze user behavior across sessions and devices  
- Identify key drivers of cart abandonment  
- Quantify potential revenue loss  
- Build a predictive model for abandonment probability  
- Design an interactive dashboard for actionable insights  

---

## 📊 Dataset Description

The dataset contains **21,377 user sessions** with behavioral, transactional, and traffic-related attributes.

### Key Features:
- User & session identifiers  
- Device type, browser, and geographic location  
- Pageviews and time spent on site  
- Traffic source and medium  
- Product details and categories  
- Transaction revenue  
- **Target variable:** `abandoned`  
  - `1` → Cart Abandoned  
  - `0` → Purchase Completed  

> ⚠️ **Note:**  
> The dataset is derived from realistic e-commerce analytics data and is suitable for behavioral and conversion analysis.

---

## 🔍 Methodology & Approach

### 1️⃣ Data Cleaning & Preparation
- Handled missing values and irrelevant columns  
- Standardized revenue and engagement metrics  
- Verified data consistency and anomalies  

### 2️⃣ Exploratory Data Analysis (EDA)
- Device-wise abandonment analysis  
- Traffic source and medium performance  
- Engagement metrics vs abandonment behavior  
- Geographic distribution of abandonment  

### 3️⃣ Feature Engineering
- Derived behavioral indicators from session metrics  
- Optimized categorical handling for modeling  
- Prepared target variable for classification  

### 4️⃣ Predictive Modeling
- Built a **CatBoost classification model**  
- Used native categorical handling (no manual encoding)  
- Tuned class weights and decision threshold  
- Evaluated using **Precision, Recall, F1-score, and Confusion Matrix**

### 5️⃣ Visualization & Dashboarding
Designed an **interactive Tableau dashboard** featuring:
- KPIs: Total Sessions, Abandonment Rate, Revenue Impact  
- Device & browser analysis  
- Traffic source performance  
- Behavioral trends and geographic insights  

---

## 📈 Key Insights

- Mobile users show a **higher abandonment rate** than desktop users  
- Certain traffic sources generate high engagement but low conversion  
- Short session duration and low pageviews strongly correlate with abandonment  
- A small percentage of users contribute to most of the revenue  
- Predictive modeling effectively identifies **high-risk abandonment sessions**

---

## 🛠️ Tools & Technologies

- **Python** (Pandas, NumPy, Matplotlib, Seaborn)  
- **SQL** (Data validation & anomaly checks)  
- **CatBoost** (Predictive modeling)  
- **Tableau** (Dashboard & visualization)  
- **VS Code / Jupyter Notebook**

---

## 🚀 Business Value

This project enables e-commerce teams to:
- Reduce cart abandonment through targeted interventions  
- Optimize checkout flow and mobile experience  
- Improve marketing ROI by focusing on high-intent users  
- Make **data-backed UX and strategy decisions**

---

## 📌 Conclusion

By combining **behavioral analytics**, **machine learning**, and **interactive visualization**, this project delivers a comprehensive view of cart abandonment.  
It demonstrates how raw user activity data can be transformed into **actionable business intelligence**.

---

## 👤 Author
**Vishal Rai**  
Data Analyst  
🔗 Portfolio: https://portfolio-2wff.onrender.com