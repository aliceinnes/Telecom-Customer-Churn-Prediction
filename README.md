# 📞 Telecom Customer Churn Prediction

## 📌 Project Overview
Customer retention is a critical metric in the telecommunications sector. This project analyzes a dataset of 7,000+ customers to identify key drivers of attrition and builds a Machine Learning model to predict which customers are "At Risk" of leaving. 

The goal is to transition from reactive cancellations to proactive retention strategies.

## 📂 Deliverables
* **[Python Notebook](churn_analysis.ipynb):** Full code for data cleaning, EDA, and Model Building.
* **[Project Report](Telecom_Churn_Report.pdf):** Executive summary of findings and methodology.
* **[Presentation Deck](Telecom_Churn_Presentation.pptx):** Visual slides for stakeholder review.

## 🛠️ Tools & Technologies Used
* **Python** (Pandas, NumPy, Matplotlib, Seaborn)
* **Machine Learning** (Scikit-Learn: Random Forest Classifier)
* **Explainability** (ELI5, Feature Importance)
* **Development:** VS Code, Jupyter Notebooks

## 📊 Key Insights (EDA)
During the exploratory analysis, several red flags were identified:
1.  **Contract Sensitivity:** Customers on **Month-to-Month** contracts have a churn rate exceeding 40%.
2.  **Fiber Optic Issues:** Users with Fiber Optic internet are significantly more likely to cancel than DSL users.
3.  **Pricing Impact:** Higher monthly charges are directly correlated with increased churn probability.

## 🤖 Model Performance
We trained a **Random Forest Classifier** to predict churn.
* **Accuracy:** 78.5%
* **Precision/Recall:** Balanced performance for identifying Class 1 (Churners).

## 🧠 Explainability (Top Drivers)
Using Feature Importance analysis, the model identified the top 3 predictors of churn as:
1.  **Total/Monthly Charges**
2.  **Tenure**
3.  **Contract Type**

## 💡 Recommendations
Based on the data, the following strategies are recommended:
* **Migrate Monthly Users:** Offer a 5% discount for customers switching to 1-Year contracts.
* **Fiber Optic Audit:** Investigate technical support tickets for Fiber users to address service quality gaps.
* **Targeted Retention:** Deploy the model to flag "At Risk" customers (>60% probability) for immediate intervention.

---
*Created by Alice Patricia Innes*
