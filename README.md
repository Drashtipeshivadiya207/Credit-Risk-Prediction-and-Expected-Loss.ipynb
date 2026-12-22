# German Credit Risk Assessment Using Machine Learning

## Project Overview
This project focuses on analyzing and predicting customer credit risk using Machine Learning algorithms.

The main objective is to identify customers who may have a higher probability of loan default and estimate the potential financial loss for lenders.

The project also compares different classification models to understand their performance in credit risk prediction.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook

## Dataset
**Dataset Name:** German Credit Dataset

**Dataset Size:** 5,000 customer records

The dataset contains customer and loan-related information, including:

- Customer ID
- Checking Status
- Loan Duration
- Credit History
- Loan Purpose
- Loan Amount
- Existing Savings
- Employment Duration
- Installment Percent
- Age
- Existing Credits Count
- Job
- Dependents
- Risk

## Machine Learning Algorithms

### 1. Logistic Regression
Used to predict customer credit risk and estimate the probability of default.

### 2. Random Forest Classifier
Uses multiple decision trees to predict credit risk and identify important customer patterns.

### 3. Decision Tree Classifier
Predicts customer credit risk using decision-based rules.

## Project Workflow

1. Import the required Python libraries.
2. Load the German Credit Dataset.
3. Explore the customer data.
4. Check and handle missing values.
5. Apply One-Hot Encoding to categorical features.
6. Split the dataset into training and testing sets.
7. Apply feature scaling.
8. Train Logistic Regression, Random Forest, and Decision Tree models.
9. Evaluate models using Accuracy, Precision, Recall, F1-Score, and ROC-AUC.
10. Compare the performance of all models.
11. Calculate Expected Loss using PD, LGD, and EAD.
12. Identify customers with the highest expected credit loss.

## Model Performance

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 75.50% | 0.8636 |
| Random Forest | 80.10% | 0.8510 |
| Decision Tree | 73.50% | 0.7033 |

### Model Interpretation
- Random Forest achieved the highest accuracy of 80.10%.
- Logistic Regression achieved the highest ROC-AUC of 0.8636.
- Logistic Regression also achieved the highest recall of 75.45%.

## Expected Loss Analysis

Expected Loss is calculated using the following formula:

**Expected Loss (EL) = PD × LGD × EAD**

Where:
- PD = Probability of Default
- LGD = Loss Given Default
- EAD = Exposure at Default

**Assumed LGD:** 40%

The analysis identifies customers with higher expected financial losses based on their loan amount and predicted default probability.

### Key Finding
The notebook identifies a high-risk customer with:
- Loan Amount: 10,920
- Probability of Default: 93%
- LGD: 40%
- Expected Loss: 4,062.24

## Conclusion
This project demonstrates how Machine Learning can support credit risk assessment and financial loss estimation.

Random Forest performed best in terms of accuracy, while Logistic Regression performed best in terms of recall and ROC-AUC.

Expected Loss analysis helps financial institutions identify high-risk loan accounts and improve credit risk management.

## Author
**Drashti Peshivadiya**

MBA (FinTech)
