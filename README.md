## Dataset Description

The dataset contains medical attributes such as:

Age

Sex

Chest Pain Type

Resting Blood Pressure

Cholesterol Level

Fasting Blood Sugar

Resting ECG

Maximum Heart Rate

Exercise Induced Angina

ST Depression

Slope

Number of Major Vessels

Thalassemia

## Target Variable (Heart Disease: 0 = No, 1 = Yes)

These features are commonly used in clinical diagnosis of heart conditions.


exploratory Data Analysis (EDA)

## Key observations from data exploration:

Heart disease prevalence increases with age.

Certain chest pain types show stronger correlation with disease presence.

High cholesterol and abnormal ECG readings are associated with higher risk.

Male patients show relatively higher incidence compared to females.

Correlation heatmaps and distribution plots were used to identify influential features.



## Machine Learning Models Used

Multiple classification models were implemented:

Logistic Regression

Decision Tree

Random Forest

K-Nearest Neighbors

Data was split into training and testing sets to ensure proper model validation.


## Model Evaluation

Performance metrics used:

Accuracy

Precision

Recall

F1 Score

Confusion Matrix

The best-performing model achieved strong classification accuracy, demonstrating that structured health data can effectively predict heart disease risk.
