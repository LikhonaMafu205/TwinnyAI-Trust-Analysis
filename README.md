# TwinnyAI-Trust-Analysis
Predicting AI trust scores using Random Forest.

 Project Overview
This project explores the psychological and demographic factors that influence a person's trust in Artificial Intelligence. Using a dataset of 20,077 individuals, I built a Machine Learning model to predict a person's `ai_trust_score` based on their background, risk tolerance, and communication style. 

 Business Problem
As companies integrate AI tools into their workflows, understanding who will adopt the technology (and who will resist it) is critical. By predicting trust levels, businesses can tailor their AI training programs to specific employee demographics.

 Tools & Technologies Used
*   **Python** (Pandas, Numpy) for data cleaning and manipulation.
*   **Matplotlib & Seaborn** for Exploratory Data Analysis (EDA) and data visualization.
*   **Scikit-Learn** for building a Random Forest Regressor model.

Data Preparation
*   **Handled Missing Values:** Dropped the `selected_option` column due to 70% missing data.
*   **Dropped Unstructured Text:** Removed lengthy text prompts and responses to focus on tabular and categorical data.
*   **One-Hot Encoding:** Converted all categorical text variables (Age, Industry, Role Level, etc.) into numerical formats (1s and 0s) so the machine learning model could process them.

 Model Performance
I trained a **Random Forest Regressor** using 80% of the data and tested it on the remaining 20%.
*   **R-squared Score:** **0.82** (The model explains 82% of the variance in AI trust scores).
*   **Mean Squared Error (MSE):** **0.21** (The average prediction error is very low).

 Key Insights & Feature Importance
The model revealed that demographics like Age and Industry were *not* the strongest predictors of AI trust. Instead, a person's communication and decision-making style mattered most.

The top 3 features driving AI Trust were:
1.  **Formality Score:** How formal a person communicates.
2.  **Conciseness Score:** How direct and to-the-point a person is.
3.  **Decision Speed:** How quickly a person makes choices.

**Business Takeaway:** Fast, direct, and formal communicators are the most likely to trust and adopt AI tools quickly. 

 Future Improvements
*   Use Natural Language Processing (NLP) on the open-ended `response_text` to analyze sentiment.
*   Test other classification models like XGBoost or Support Vector Machines (SVM) to see if accuracy can be improved beyond 82%.

//  This project was built as part of my data science learning journey. As a first-year Computer & Information Science student, I am actively building my portfolio to transition into freelance data analysis. I built this end-to-end Machine Learning pipeline to practice data cleaning, exploratory data analysis, and predictive modeling.
