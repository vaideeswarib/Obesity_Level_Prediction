# Obesity Level Prediction Using Machine Learning

## Project Overview

Obesity is a major global public health concern associated with several chronic diseases, including diabetes, cardiovascular disorders, hypertension, and metabolic syndrome. Early identification of obesity levels can help healthcare professionals recommend appropriate lifestyle interventions and preventive measures.

This project develops a multiclass machine learning classification model that predicts an individual's obesity level based on demographic characteristics, eating habits, physical activity, and lifestyle factors.

The project follows a complete end-to-end machine learning pipeline, including data understanding, exploratory data analysis (EDA), data cleaning, preprocessing, feature engineering, feature selection, model training, hyperparameter tuning, evaluation, and prediction.

---

# Problem Statement

The objective of this project is to build a machine learning classification model capable of accurately predicting obesity levels using health-related and lifestyle features.

The project compares multiple machine learning algorithms and selects the best-performing model based on comprehensive evaluation metrics.

---

# Project Objectives

- Understand the obesity dataset
- Perform exploratory data analysis
- Clean and preprocess the dataset
- Encode categorical variables
- Detect and review outliers
- Standardize numerical features
- Perform feature selection
- Train multiple classification models
- Compare model performance
- Optimize the best model using hyperparameter tuning
- Analyze feature importance
- Save the trained model for future predictions

---

# Dataset Information

**Dataset:** Obesity Level Estimation Dataset

The dataset contains demographic, physical, and lifestyle information used to predict obesity levels.

### Target Variable

- NObeyesdad

This is a **multiclass classification problem**, where the model predicts the obesity category of an individual.

---

# Project Workflow

```
Data Understanding
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Data Cleaning
        │
        ▼
Data Preprocessing
        │
        ├── Ordinal Encoding
        ├── Outlier Review
        ├── Feature Scaling
        ├── Train-Test Split
        └── Feature Selection
        │
        ▼
Machine Learning
        │
        ├── Model Training
        ├── Model Evaluation
        ├── Cross Validation
        ├── Hyperparameter Tuning
        └── Feature Importance
        │
        ▼
Final Prediction
```

---

# Machine Learning Algorithms

The following classification algorithms were evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- Extra Trees Classifier
- Gradient Boosting
- AdaBoost
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

---

# Evaluation Metrics

Model performance was evaluated using multiple classification metrics:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC
- Matthews Correlation Coefficient (MCC)
- Cohen's Kappa
- Cross Validation Accuracy

---

# Feature Engineering & Preprocessing

The preprocessing pipeline includes:

- Missing value validation
- Duplicate removal
- Ordinal Encoding
- Outlier Detection (IQR Method)
- StandardScaler
- Stratified Train-Test Split
- SelectKBest Feature Selection using Mutual Information

All preprocessing objects are saved for future inference.

---

# Project Structure

```
Obesity_Level_Prediction/

│
├── 1.dataset/
│   ├── raw/
│   ├── cleaned/
│   └── processed/
│
├── models/
│   ├── ordinal_encoder.pkl
│   ├── standard_scaler.pkl
│   ├── feature_selector.pkl
│   └── Final_Best_Model.pkl
│
├── reports/
│
├── visualizations/
│
├── notebooks/
│   ├── 01_Data_Understanding.ipynb
│   ├── 02_EDA.ipynb
│   ├── 03_Data_Cleaning.ipynb
│   ├── 04_Data_Preprocessing.ipynb
│   ├── 05_Machine_Learning_Model_Building.ipynb
│   └── 06_Model_Prediction.ipynb
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# Installation

Clone the repository:

```bash
git clone https://github.com/vaideeswarib/Obesity_Level_Prediction.git
```

Navigate to the project directory:

```bash
cd Obesity-Level-Prediction
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

# Running the Project

Run the notebooks in the following order:

1. Data Understanding
2. Exploratory Data Analysis
3. Data Cleaning
4. Data Preprocessing
5. Machine Learning Model Building
6. Model Prediction

---

# Key Features

- Complete end-to-end ML pipeline
- Industry-standard preprocessing workflow
- Ordinal Encoding
- Feature Scaling
- Feature Selection
- Hyperparameter Tuning
- Cross Validation
- Feature Importance Analysis
- Model Comparison
- Saved ML Pipeline
- Prediction on New Data

---

# Business Insights

The analysis demonstrates that demographic characteristics, dietary habits, and physical activity play a significant role in obesity prediction.

The developed model can support:

- Early obesity risk detection
- Personalized health recommendations
- Clinical decision support
- Preventive healthcare planning
- Public health policy development

---

# Future Scope

Potential improvements include:

- Integration with wearable health devices
- Deployment as a Streamlit or Flask web application
- Real-time obesity prediction
- Deep learning model implementation
- Inclusion of additional clinical variables
- Mobile healthcare application development

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Joblib
- Jupyter Notebook

---

# Author

**Vaideeswari B**

Machine Learning & Data Science Project

---

# License

This project is developed for educational purposes.