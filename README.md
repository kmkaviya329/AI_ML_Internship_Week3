# AI_ML_Internship_Week3
Decision Tree and Random Forest Model Comparison
# AI/ML Internship – Week 3
## Decision Tree vs Random Forest

### Objective
The objective of this task is to train Decision Tree and Random Forest classification models and compare their performance using different evaluation metrics.

### Dataset
- Dataset: Titanic Dataset
- Source: Cleaned Titanic dataset from Week 2
- Target Variable: Survived

### Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

### Tasks Completed
1. Loaded and explored the dataset.
2. Separated features and target variables.
3. Split the dataset into training and testing sets.
4. Built and trained a Decision Tree classifier.
5. Built and trained a Random Forest classifier.
6. Evaluated both models using Accuracy, Precision, Recall and F1-score.
7. Created confusion matrices and accuracy comparison graphs.
8. Analyzed feature importance.
9. Compared the performance of both models.

### Project Structure
```text
AI_ML_Internship_Week3/
│
├── dataset/
│   └── cleaned_train.csv
│
├── notebooks/
│   └── tree_models.ipynb
│
└── README.md
```

### Conclusion
Successfully implemented Decision Tree and Random Forest classification models using the Titanic dataset. Compared their performance using evaluation metrics and visualizations.

### Learning Outcomes
- Understood Decision Tree classification.
- Learned Random Forest ensemble learning.
- Practiced model training and prediction.
- Evaluated classification models using performance metrics.
- Learned to compare and visualize model performance.
:::
## Model Evaluation

### Evaluation Metrics
The Decision Tree and Random Forest models were evaluated using:

- **Precision:** Measures the correctness of positive predictions.
- **Recall:** Measures how many actual positive cases were identified.
- **F1 Score:** Balances precision and recall.
- **ROC-AUC:** Measures the ability to distinguish between classes.
- **Confusion Matrix:** Displays correct and incorrect predictions.

### Model Comparison
Both models were compared using the above evaluation metrics and visualizations to understand their performance on the Titanic dataset.

### Learning Outcomes
- Learned how to evaluate machine learning classification models.
- Understood Precision, Recall, F1 Score and ROC-AUC.
- Learned to visualize and interpret confusion matrices.
- Compared Decision Tree and Random Forest models.


## Week 3 - Linear and Logistic Regression

### Objective
To implement and evaluate Linear Regression and Logistic Regression models using the Titanic dataset.

### Dataset
- Dataset: Cleaned Titanic Dataset
- File: `dataset/cleaned_train.csv`
- Total Records: 891

### Linear Regression
- Target Variable: Fare
- Algorithm: Linear Regression
- Evaluation Metrics:
  - MAE: 7.9672
  - MSE: 124.9825
  - RMSE: 11.1796
  - R2 Score: 0.6982

### Logistic Regression
- Target Variable: Survived
- Algorithm: Logistic Regression
- Evaluation Metrics:
  - Accuracy: 79.33%
  - Precision: 76.67%
  - Recall: 66.67%
  - F1 Score: 71.32%

### Visualizations
- Actual vs Predicted Fare scatter plot
- Logistic Regression confusion matrix heatmap

### Notebook
`notebooks/linear_logistic_regression.ipynb`

### Conclusion
Both Linear Regression and Logistic Regression models were successfully implemented, trained, and evaluated. The task helped demonstrate regression and classification techniques using machine learning.
