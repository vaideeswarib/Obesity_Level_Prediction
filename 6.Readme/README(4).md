# Obesity Level Prediction Using Machine Learning

## Project Overview

This project develops a multiclass machine learning classification solution to predict obesity levels using demographic, physical, and lifestyle-related attributes.

The notebook follows a complete machine learning workflow including:

- Data loading and inspection
- Data cleaning
- Exploratory Data Analysis (EDA)
- Feature engineering
- Encoding categorical variables
- Outlier review
- Feature scaling
- Stratified train-test splitting
- Feature selection using SelectKBest
- Multiple machine learning model training
- Model comparison
- Hyperparameter tuning
- Final model evaluation
- Feature importance analysis
- Model interpretation
- Final reporting and conclusion

An additional feature-engineering and model-comparison section was added to address mentor feedback. The additional section is kept separate from the original workflow so the existing notebook logic is not disturbed.

---

## Problem Statement

Obesity is influenced by a combination of demographic, physical, eating, activity, and lifestyle factors.

The objective of this project is to build a machine learning classification model capable of predicting the obesity category of an individual from the available attributes.

The target variable is:

**`NObeyesdad`**

The project treats obesity prediction as a multiclass classification problem.

---

## Dataset

The notebook uses an obesity-level dataset containing demographic, physical, dietary, and lifestyle-related attributes.

Important variables include:

- Gender
- Age
- Height
- Weight
- Family history of overweight
- FAVC
- FCVC
- NCP
- CAEC
- CH2O
- SCC
- FAF
- TUE
- CALC
- MTRANS
- NObeyesdad

### Target Variable

`NObeyesdad` represents the obesity category.

The target categories include:

- Insufficient Weight
- Normal Weight
- Overweight Level I
- Overweight Level II
- Obesity Type I
- Obesity Type II
- Obesity Type III

---

## Project Workflow

The notebook follows this overall workflow:

```text
Dataset
   ↓
Data Loading
   ↓
Data Inspection
   ↓
Data Cleaning
   ↓
Exploratory Data Analysis
   ↓
Feature Engineering
   ↓
Categorical Encoding
   ↓
Outlier Review
   ↓
Feature Scaling
   ↓
Train-Test Split
   ↓
Feature Selection using SelectKBest
   ↓
Multiple Model Training
   ↓
Model Comparison
   ↓
Best Model Identification
   ↓
Hyperparameter Tuning
   ↓
Final Model Evaluation
   ↓
Feature Importance / Interpretation
   ↓
Conclusion
```

---

# Data Preprocessing

## Data Cleaning

The notebook performs data-quality checks and prepares the dataset for machine learning.

The preprocessing workflow includes:

- Checking dataset structure
- Checking missing values
- Checking duplicate records
- Reviewing data types
- Reviewing categorical and numerical variables
- Preparing the target variable
- Checking data consistency

---

## Exploratory Data Analysis

Exploratory analysis is used to understand:

- Distribution of the target classes
- Numerical feature distributions
- Relationships between important variables
- Lifestyle-related patterns
- Potential outliers
- Relationships between physical attributes and obesity levels

The notebook contains visualizations to support the analysis.

---

# Feature Engineering

To address the mentor requirement for feature engineering, additional meaningful features are derived from existing variables.

The additional engineered features are:

### 1. Weight-to-Height Ratio

```text
Weight_Height_Ratio = Weight / Height
```

This represents the relationship between an individual's weight and height.

### 2. Activity Score

```text
Activity_Score = FAF / (TUE + 1)
```

This combines physical activity frequency with technology usage.

### 3. Hydration Activity

```text
Hydration_Activity = CH2O × FAF
```

This captures an interaction between water consumption and physical activity.

### 4. Eating Behaviour Score

```text
Eating_Behaviour_Score = FCVC × NCP
```

This combines vegetable consumption frequency and the number of main meals.

### 5. Lifestyle Interaction

```text
Lifestyle_Interaction = (FAF + CH2O) / (TUE + 1)
```

This combines activity and hydration-related information relative to technology usage.

The feature-engineering section uses a separate dataframe copy so that the original notebook dataframe is not overwritten.

---

# Encoding and Scaling

Categorical variables are transformed into numerical representations so that they can be used by machine learning algorithms.

Numerical features are standardized using feature scaling.

The feature-engineered comparison section uses a preprocessing pipeline containing:

- `StandardScaler`
- `OneHotEncoder`
- `ColumnTransformer`
- `Pipeline`

The existing notebook preprocessing workflow is retained separately.

---

# Train-Test Split

The dataset is divided into training and testing subsets.

A stratified split is used so that the distribution of the target classes is maintained across the training and testing datasets.

The additional feature-engineered comparison uses:

```text
Test size = 20%
Random state = 42
Stratification = Target variable
```

---

# Feature Selection

The original notebook uses **SelectKBest** for feature selection.

The selected features are used consistently for the existing model-training workflow.

The notebook explicitly displays the selected features before model training.

---

# Machine Learning Models

The original notebook evaluates nine classification algorithms:

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Extra Trees
5. Gradient Boosting
6. AdaBoost
7. K-Nearest Neighbors
8. Support Vector Machine
9. Gaussian Naive Bayes

This provides comparison across:

- Linear models
- Distance-based models
- Tree-based models
- Ensemble models
- Kernel-based models
- Probabilistic models

---

# Additional Model Comparison

To directly address the mentor's feedback, an additional comparison section evaluates multiple models using the feature-engineered dataset.

The additional comparison evaluates:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- Support Vector Machine

The comparison table includes:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

The models are ranked primarily by F1 Score and then by Accuracy.

---

# Evaluation Metrics

## Accuracy

Accuracy measures the overall proportion of correctly classified observations.

```text
Accuracy = Correct Predictions / Total Predictions
```

## Precision

Precision measures how reliable the model's positive/class predictions are.

## Recall

Recall measures how effectively the model identifies observations belonging to the correct class.

## F1 Score

F1 Score provides a balance between Precision and Recall.

Because this is a multiclass classification problem, F1 Score is an important metric for evaluating balanced classification performance.

## Confusion Matrix

The confusion matrix shows the relationship between:

- Actual class
- Predicted class

It helps identify which obesity categories are correctly classified and which categories are confused with one another.

---

# Existing Model Comparison Results

The original notebook's model comparison reports the following results:

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Gradient Boosting | 0.973684 | 0.974590 | 0.973684 | 0.973784 |
| Random Forest | 0.959330 | 0.960982 | 0.959330 | 0.959693 |
| Extra Trees | 0.949761 | 0.951596 | 0.949761 | 0.949938 |
| Decision Tree | 0.925837 | 0.927108 | 0.925837 | 0.926075 |
| Support Vector Machine | 0.918660 | 0.918002 | 0.918660 | 0.917468 |
| Logistic Regression | 0.897129 | 0.898619 | 0.897129 | 0.896128 |
| K-Nearest Neighbors | 0.799043 | 0.794804 | 0.799043 | 0.784524 |
| Gaussian Naive Bayes | 0.607656 | 0.588745 | 0.607656 | 0.586338 |
| AdaBoost | 0.330144 | 0.356258 | 0.330144 | 0.231821 |

The original notebook identifies **Gradient Boosting** as the best-performing model based on the model comparison table.

---

# Final Model Selection

The final model is selected using objective evaluation results rather than choosing a model arbitrarily.

The selection considers:

1. F1 Score
2. Accuracy
3. Precision
4. Recall
5. Confusion Matrix performance

### Selected Model

**Gradient Boosting**

In the original notebook comparison, Gradient Boosting achieved:

- Accuracy: approximately **97.37%**
- Precision: approximately **97.46%**
- Recall: approximately **97.37%**
- F1 Score: approximately **97.38%**

It also achieved the strongest overall performance among the models in the existing comparison.

---

# Why Gradient Boosting Was Selected

Gradient Boosting was selected because it provides the strongest overall classification performance in the model comparison.

Its advantages in this project include:

- Highest Accuracy among the evaluated models
- Highest F1 Score
- Highest Precision
- Highest Recall
- Strong ROC-AUC performance
- Strong Matthews Correlation Coefficient
- Strong Cohen's Kappa
- Strong cross-validation performance

F1 Score is particularly important because the project is a multiclass classification problem and balanced performance across obesity categories is important.

The confusion matrix is also used to inspect class-level misclassification patterns before finalizing the model.

---

# Hyperparameter Tuning

After identifying the best-performing model, the notebook performs hyperparameter tuning.

The notebook automatically identifies the best model from the model comparison table and applies tuning to that model.

This avoids tuning every model unnecessarily and focuses computational effort on the strongest candidate.

The tuning process uses cross-validation and parameter grids.

---

# Cross Validation

The notebook uses:

```text
StratifiedKFold
Number of folds = 5
Shuffle = True
Random state = 42
```

This provides a consistent validation strategy while preserving class proportions.

---

# Feature Importance and Interpretation

The notebook also includes feature-importance analysis and model interpretation.

This helps identify which input variables contribute most to the prediction of obesity categories.

Feature importance analysis makes the model results easier to interpret and provides useful insights into the factors associated with obesity prediction.

---

# Confusion Matrix Analysis

The updated notebook contains confusion matrices for the additional model comparison.

Each confusion matrix displays:

```text
Rows    → Actual Classes
Columns → Predicted Classes
```

A strong classifier should have most observations concentrated along the main diagonal.

Off-diagonal values indicate misclassifications between obesity categories.

---

# Project Outputs

The notebook generates model evaluation results and reports.

The original notebook saves the model comparison results as:

```text
Final_Model_Comparison.csv
```

The notebook also saves the selected/best model as part of its model-output workflow.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# Key Python Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.model_selection import train_test_split
from sklearn.model_selection import StratifiedKFold
from sklearn.model_selection import GridSearchCV

from sklearn.preprocessing import StandardScaler
from sklearn.preprocessing import OneHotEncoder

from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline

from sklearn.feature_selection import SelectKBest

from sklearn.linear_model import LogisticRegression
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.ensemble import ExtraTreesClassifier
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.ensemble import AdaBoostClassifier

from sklearn.neighbors import KNeighborsClassifier
from sklearn.svm import SVC
from sklearn.naive_bayes import GaussianNB

from sklearn.metrics import (
    accuracy_score,
    precision_score,
    recall_score,
    f1_score,
    confusion_matrix
)
```

---

# Reproducibility

Random state values are used throughout the notebook where applicable.

The primary random state used is:

```text
random_state = 42
```

This helps produce reproducible results when the notebook is executed again under the same environment and dataset conditions.

---

# Mentor Feedback Addressed

The mentor requested:

> "Add feature engineering and Compare multiple models in a table with metrics such as Accuracy, Precision, Recall, F1-score, and Confusion Matrix and Explain why the final model was selected."

The updated notebook addresses these requirements as follows:

| Mentor Requirement | Implementation |
|---|---|
| Feature Engineering | Five additional engineered features |
| Multiple Models | Five models in the additional comparison |
| Accuracy | Included in comparison table |
| Precision | Included in comparison table |
| Recall | Included in comparison table |
| F1 Score | Included in comparison table |
| Confusion Matrix | Generated for each additional model |
| Final Model Selection | Objective metric-based selection |
| Explanation | Written explanation of why the final model was selected |

---

# Conclusion

This project developed a complete machine learning pipeline for multiclass obesity-level prediction.

The updated notebook includes an explicit feature-engineering stage and a dedicated multiple-model comparison using Accuracy, Precision, Recall, F1 Score, and Confusion Matrix.

The original model comparison showed that Gradient Boosting was the strongest-performing algorithm, with approximately 97.37% accuracy and 97.38% F1 Score.

The final model selection is supported by quantitative evaluation rather than arbitrary model choice.

The project demonstrates how demographic, physical, dietary, and lifestyle information can be processed and used to build a multiclass machine learning classification solution for obesity-level prediction.
