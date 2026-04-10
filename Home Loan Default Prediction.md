# &#x20;           Home Loan Default Prediction



**1. Overview**



This project aims to predict whether a loan applicant is likely to \*\*default on a home loan\*\* using historical financial and credit data.



The goal is to help financial institutions:



\- Identify high-risk customers  

\- Reduce loan default losses  

\- Improve credit decision-making  



\---



**2.Dataset**



The project uses \*\*multiple data sources\*\*:



\- application\_train.csv → customer application data  

\- bureau.csv → credit history  

\- bureau\_balance.csv → monthly credit records  



These datasets were \*\*merged and aggregated\*\* to create customer-level features.



\---



**3.Key Challenges \& Solutions**



1\. Missing Values

\- Dropped columns with >60% missing data  

\- Used \*\*median (numerical)\*\* and \*\*mode (categorical)\*\* imputation  



2\. Imbalanced Dataset

\- Few defaulters compared to non-defaulters  

\- Used:

&#x20; - `class\_weight='balanced'` (Random Forest)  

&#x20; - `scale\_pos\_weight` (XGBoost)  



3\. Multi-Table Data

\- Aggregated multiple records into single customer-level features  



4\. High Dimensionality

\- Removed low-importance features  

\- Focused on important variables (EXT\_SOURCE features)  



\---



**4. Models Used**



\- Logistic Regression  

\- Random Forest  

\- Gradient Boosting  

\- XGBoost (Final Model)



\---



**5.Model Performance**



| Metric | Value |

|--------|------|

| ROC-AUC | 0.812 |

| Recall | 0.657 |



✅ Final Model: **XGBoost**



\---



**6.Techniques Used**



\- Data Aggregation (multi-table joins)

\- Missing Value Handling

\- Feature Engineering

\- Imbalance Handling

\- RandomizedSearchCV (Hyperparameter tuning)

\- Model Evaluation (ROC-AUC, Recall, F1-score)



\---



**7.Key Insights**



\- Credit history strongly influences default risk  

\- EXT\_SOURCE features are highly predictive  

\- Imbalance handling significantly improves recall  

\- Ensemble models outperform linear models  



\---



**8.Conclusion**



XGBoost achieved the best performance with strong ROC-AUC and recall, making it suitable for \*\*loan risk prediction in real-world banking systems\*\*.



\---



**9.Future Improvements**



\- Feature importance analysis (SHAP)  

\- Model deployment (API / Web App)  

\- Advanced ensemble methods  



\---



**Author**



Rakesh Komma

