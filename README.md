Financial Lending Outcome Prediction
Project Overview
This project predicts whether a financial loan application will be approved or rejected based on applicant data.
Machine Learning models are trained and evaluated to automate loan decision-making and reduce default risk.
Dataset: financial_lending.csv
Target Variable: approval_status (0 = Rejected, 1 = Approved)
Features Include: Applicant income, credit score, loan amount, employment length, etc.
Models Used:
* Logistic Regression
* Random Forest Classifier
* Support Vector Machine (SVM)

Steps to Run the Notebook
1. Clone the repository or download the notebook
git clone <your-repo-link>
2. Install required Python packages (if not already installed)
pip install pandas numpy scikit-learn matplotlib seaborn
3. Place the dataset (financial_lending.csv) in the same folder as the notebook.
4. Open the notebook in Jupyter, Colab, or VS Code and run the cells sequentially.
o Step 1: Data Preprocessing
o Step 2: Model Training (Logistic Regression, Random Forest, SVM)
o Step 3: Model Evaluation
o Step 4: Feature Importance Visualization
5. Hyperparameter Tuning (Optional)
o GridSearchCV is implemented for Random Forest and SVM for better model performance.
o You can modify param_grid in the notebook for custom tuning.

Results
Logistic Regression
* Accuracy: 0.7886
* Confusion Matrix:
[[18 25]
 [ 1 79]]
* Observations: High recall for approved loans, but low for rejected loans.
Random Forest
* Best Parameters: {'class_weight': 'balanced', 'max_depth': None, 'min_samples_leaf': 1, 'min_samples_split': 2, 'n_estimators': 100}
* Accuracy: 0.8211
* ROC-AUC: 0.8031
* Confusion Matrix:
[[21 17]
 [ 5 80]]
* Observations: Improved recall for both classes; handles non-linear relationships effectively.
SVM
* Best Parameters: {'C': 0.1, 'gamma': 'scale', 'kernel': 'linear'}
* Accuracy: 0.8537
* ROC-AUC: 0.8118
* Confusion Matrix:
[[21 17]
 [ 1 84]]
* Observations: Highest overall accuracy; strong performance on both classes; linear kernel allows some interpretability.

Insights
* Top Features Influencing Loan Approval:
o Applicant Income
o Credit Score
o Loan Amount
o Employment Length
* Model Comparison:
Model
Accuracy
ROC-AUC
Remarks
Logistic Regression
0.7886
-
Simple baseline, interpretable
Random Forest
0.8211
0.8031
Robust, handles non-linear data
SVM
0.8537
0.8118
Best performance overall
* Key Takeaways:
o Random Forest and SVM outperform Logistic Regression for this dataset.
o The models can help financial institutions reduce manual errors, speed up decisions, and mitigate default risk.

Future Work
* Apply ensemble methods like XGBoost or LightGBM for improved accuracy.
* Handle class imbalance using SMOTE or other oversampling techniques.
* Deploy the model as a web app with Flask or Streamlit for real-time predictions.
* Use Explainable AI (SHAP/LIME) for deeper insights into feature contributions.

