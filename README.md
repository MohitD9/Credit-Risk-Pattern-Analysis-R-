📌 Credit Risk Pattern Analysis (R)
🧠 Overview

# Credit-Risk-Pattern-Analysis-R-
This project builds an end-to-end credit risk scoring system using logistic regression to predict the probability of customer default. The objective is to identify high-risk customer segments and convert statistical outputs into actionable credit decision rules.

The project replicates a real-world banking workflow: from raw financial data → predictive modeling → risk segmentation → decision system.

📂 Dataset
Source: UCI Machine Learning Repository
Dataset: Default of Credit Card Clients
Size: ~30,000 customer records
Target Variable: Credit default (binary classification)
⚙️ Tech Stack
R (Data Analysis & Modeling)
dplyr (Data manipulation)
ggplot2 (Visualization)
caret (Model evaluation)
pROC (ROC analysis)
🔍 Workflow
1. Data Preprocessing
Cleaned and structured repayment, credit, and demographic variables
Handled categorical encoding and variable formatting
2. Exploratory Data Analysis
Analyzed default distribution across customer segments
Identified repayment behavior patterns linked to risk
3. Predictive Modeling
Built logistic regression model for default prediction
Evaluated statistical significance of features
4. Model Evaluation
ROC Curve analysis for classification performance
Confusion matrix for accuracy, sensitivity, and specificity
5. Risk Segmentation
Converted probability of default into risk bands:
Low Risk
Medium Risk
High Risk
6. Decision System
Designed rule-based credit decision engine:
ACCEPTABLE
REVIEW REQUIRED
📊 Key Insights
Repayment behavior (PAY_0, PAY_2, PAY_3) is the strongest predictor of default risk.
Credit limit is inversely related to default probability.
Demographic variables (e.g., age) have weaker predictive power compared to behavioral features.
Model achieves a strong balance between sensitivity and specificity after threshold tuning.
📈 Model Performance
Accuracy: ~77%
Improved balance between:
Sensitivity: 0.84
Specificity: 0.52
ROC analysis confirms strong discriminatory ability between defaulters and non-defaulters.
🧾 Business Impact

This model can be used in credit underwriting systems to:

Automate loan approval decisions
Flag high-risk customers for manual review
Improve early warning systems for credit default
Optimize risk-based lending strategies
🧠 Key Takeaway

Behavioral repayment history is significantly more predictive of credit default than static demographic attributes, highlighting the importance of dynamic financial behavior in credit risk modeling.

🚀 How to Run
# Install required packages
install.packages(c("dplyr", "ggplot2", "caret", "pROC"))

# Load dataset
data <- read.csv("credit_card_default.csv")

# Run modeling script
source("credit_risk_model.R")
