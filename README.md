Day 11: Logistic Regression – Binary Classification

This project demonstrates the implementation of Logistic Regression for binary classification using the PIMA Diabetes Dataset.

📌 Objective

To build a Logistic Regression model that predicts whether a patient has diabetes or not, based on diagnostic features.

📂 Project Structure
Day11_Logistic_Regression_Binary_Classification/
│
├── data/
│   └── diabetes.csv               # Dataset
│
├── results/
│   ├── confusion_matrix.png       # Confusion matrix visualization
│   ├── roc_curve.png              # ROC curve
│   └── classification_report.txt  # Model evaluation metrics
│
├── logistic_regression_diabetes.py  # Main implementation
└── README.md                       # Project documentation
⚙️ Steps Implemented

Load Dataset – Used pandas to read the diabetes dataset.

Data Preprocessing – Handled missing values & feature scaling.

Model Training – Implemented Logistic Regression using scikit-learn.

Evaluation –

Confusion Matrix

Accuracy, Precision, Recall, F1-score

ROC Curve & AUC Score

Results Saved – Graphs and reports are stored in the results/ folder.

📊 Results

Confusion Matrix shows classification performance.

ROC Curve demonstrates model’s discrimination power.

Evaluation metrics saved in classification_report.txt.