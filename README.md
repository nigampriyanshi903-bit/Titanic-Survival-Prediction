# Titanic-Survival-Prediction Decision Tree Classification
Classification model using a Decision Tree to predict survival on the Titanic. Key findings confirmed that Gender, Age, and Ticket Fare were the strongest predictors of survival

This project utilizes supervised machine learning to predict passenger survival on the Titanic, identifying the historical and data-driven factors that were most critical to the outcome.

##  Project Goals
1.  Handle significant missing data (especially in the `Age` and `Cabin` columns).
2.  Clean and encode categorical features (`Sex`, `Embarked`) to prepare data for modeling.
3.  Develop a **Decision Tree Classifier** for its high interpretability.
4.  Determine the key features that drove survival outcomes using Feature Importance analysis.

---

##  Methodology and Data Pipeline

### 1. Data Preprocessing & Cleaning
* **Irrelevant Features** (`PassengerId`, `Name`, `Ticket`) were dropped.
* **Missing Values Handled:**
    * `Cabin` was dropped due to high percentage of missing values.
    * `Age` was imputed using the **Median**.
    * `Embarked` was imputed using the **Mode**.
* **Feature Encoding:** `Sex` was converted using Label Encoding (0/1), and `Embarked` was converted using **One-Hot Encoding**.

### 2. Model Training and Selection
* The data was split into an 80/20 Train-Test set.
* An **Unpruned Decision Tree Classifier** was trained as the baseline model.

### 3. Final Performance Summary

The Unpruned Decision Tree Model provided the best baseline performance, balancing overall accuracy with the critical need to correctly identify survivors.

| Metric | Score | Key Finding |
| :--- | :--- | :--- |
| **Overall Accuracy (Test)** | **$82.12\%$** | The model achieved a high correct prediction rate. |
| **Recall (Survived - Class 1)** | $0.72$ | $72\%$ of actual survivors were correctly identified by the model. |
| **F1-Score (Survived - Class 1)** | $0.76$ | A robust measure of the model's performance on the positive class. |

---

##  Key Findings: Factors Driving Survival

The **Feature Importance** analysis from the Decision Tree confirms the historical narrative and pinpoints the primary variables determining survival:

| Feature | Importance Score (Gini) | Historical/Business Insight |
| :--- | :--- | :--- |
| **Sex** | **$0.3166$** | **The Single Most Important Factor.** Confirmed the effectiveness of the "Women and Children First" protocol. |
| **Age** | $0.2668$ | The age of the passenger was the second most critical variable, closely related to the priority given to children. |
| **Fare** | $0.2281$ | **Economic Status.** Higher ticket fare (closely associated with First and Second Class) significantly increased survival chances. |
| **Pclass** | $0.1103$ | Passenger Class was a major predictor, demonstrating the strong impact of location on the ship. |

In summary, the model clearly indicates that an individual's **Gender** and **Socio-Economic Status (Fare/Pclass)** were the strongest predictors of survival, followed closely by **Age**.

---
