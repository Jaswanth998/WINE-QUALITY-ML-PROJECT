# Wine Quality Prediction – Machine Learning Project

A machine learning project that predicts wine quality using physicochemical properties. The project covers data exploration, preprocessing, model training, performance comparison, hyperparameter tuning, and feature importance analysis.

## Project Overview

The objective is to classify wine samples into two categories based on their quality:

- **High Quality (1):** Quality score ≥ 7
- **Lower Quality (0):** Quality score < 7

The project uses machine learning algorithms to identify patterns in wine characteristics and predict quality labels.

## Tech Stack

- **Programming:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Algorithms:** Logistic Regression, K-Nearest Neighbors (KNN), Decision Tree
- **Model Optimization:** GridSearchCV

## Dataset Description

The dataset contains 1,599 wine samples and 12 original columns.

Features include:

- Fixed Acidity
- Volatile Acidity
- Citric Acid
- Residual Sugar
- Chlorides
- Free Sulfur Dioxide
- Total Sulfur Dioxide
- Density
- pH
- Sulphates
- Alcohol
- Quality (target source)

A binary target variable, `quality_label`, was created from the original quality score.

## Project Workflow

1. Imported required Python libraries.
2. Loaded and inspected the wine quality dataset.
3. Performed exploratory data analysis (EDA).
4. Checked missing values and examined statistical summaries.
5. Conducted correlation analysis to understand feature relationships.
6. Created a binary target variable for wine quality classification.
7. Separated features and target variables.
8. Split the data into training and testing sets (80:20).
9. Applied StandardScaler for feature scaling.
10. Trained and compared multiple machine learning algorithms.
11. Applied GridSearchCV to optimize Decision Tree hyperparameters.
12. Analyzed feature importance to identify influential wine characteristics.

## Machine Learning Models

The following classification algorithms were implemented:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier

## Model Performance

The models were evaluated using test accuracy.

| Model | Test Accuracy |
|---|---:|
| Logistic Regression | 86.56% |
| K-Nearest Neighbors | 88.13% |
| Decision Tree | 87.19% |
| **Tuned Decision Tree** | **89.69%** |

The optimized Decision Tree achieved the highest test accuracy among the evaluated models.

## Hyperparameter Tuning

GridSearchCV with 5-fold cross-validation was used to optimize the Decision Tree model.

**Best Parameters:**

- Criterion: `entropy`
- Maximum Depth: `5`
- Minimum Samples Split: `5`

**Final Test Accuracy: 89.69%**

## Feature Importance

Feature importance from the optimized Decision Tree identified the following influential features:

1. Alcohol
2. Sulphates
3. Total Sulfur Dioxide
4. Volatile Acidity
5. Free Sulfur Dioxide

Alcohol and sulphates had the highest feature importance in the trained model.

## Key Learnings

- Data preprocessing and exploratory data analysis
- Binary classification using Scikit-learn
- Feature scaling and model comparison
- Hyperparameter tuning using GridSearchCV
- Model evaluation using accuracy and confusion matrices
- Feature importance analysis

## Repository Structure

```text
WINE-QUALITY-ML-PROJECT/
│
├── wine_quality_ML_Project.ipynb
├── winequality.csv
└── README.md
```

## Conclusion

This project demonstrates an end-to-end machine learning workflow for wine quality classification. Three classification algorithms were compared, and the Decision Tree model was further optimized using GridSearchCV. The tuned model achieved 89.69% accuracy on the test dataset. Feature importance analysis highlighted alcohol and sulphates as important predictors of the classification outcome.

## Author

**Thalla Jaswanth**

GitHub: https://github.com/Jaswanth998
