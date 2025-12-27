# Heart Disease Prediction Using Machine Learning

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange)](https://scikit-learn.org/)

## 📋 Project Overview

This project focuses on predicting cardiovascular disease (CVD) using machine learning classification models. CVD remains one of the leading causes of mortality worldwide, and early prediction using patient health data can significantly improve prevention and treatment outcomes.

## 🎯 Objectives

- Analyze real-world medical datasets and perform comprehensive exploratory data analysis
- Implement data preprocessing techniques including handling missing values, encoding, and scaling
- Build and evaluate multiple classification models (Logistic Regression, Decision Trees, Random Forest)
- Perform hyperparameter tuning using GridSearchCV
- Compare model performance using appropriate classification metrics
- Interpret results in the context of medical diagnosis

## 📊 Dataset

**Source:** [Mendeley Cardiovascular Disease Dataset](https://data.mendeley.com/datasets/dzz48mvjht/1)

**Features:**
- Age
- Gender
- Blood pressure
- Cholesterol levels
- Glucose levels
- Smoking status
- Physical activity
- Body Mass Index (BMI)

**Target Variable:** Binary classification indicating presence or absence of cardiovascular disease.

## 🛠️ Technologies & Libraries

```python
numpy          # Numerical computations
pandas         # Data manipulation and analysis
matplotlib     # Data visualization
seaborn        # Statistical data visualization
scikit-learn   # Machine learning algorithms and tools
```

## 📝 Assignment Tasks

### Task 1: Data Loading and Exploration
- Load and display dataset structure
- Identify missing values and duplicates
- Generate descriptive statistics
- Understand feature meanings and target variable

### Task 2: Data Preprocessing
- Handle missing values
- Encode categorical variables
- Separate features (X) and target (y)
- Apply StandardScaler for feature normalization
- Split data into training (70%) and testing (30%) sets

### Task 3: Logistic Regression
- Implement Logistic Regression classifier
- Hyperparameter tuning using GridSearchCV (C, penalty, solver)
- Evaluate using accuracy, precision, recall, F1-score, and confusion matrix

### Task 4: Decision Tree Classifier
- Train Decision Tree model
- Tune hyperparameters (max_depth, min_samples_split, criterion)
- Evaluate model performance
- Discuss advantages and disadvantages in medical diagnosis

### Task 5: Random Forest Classifier
- Train Random Forest ensemble model
- Tune hyperparameters (n_estimators, max_depth, min_samples_split)
- Evaluate performance
- Visualize feature importance

### Task 6: Model Comparison
- Create comprehensive comparison table
- Identify best-performing model
- Recommend optimal model for deployment
- Discuss risks of false negatives in healthcare context

## 📦 Deliverables

Submit a Jupyter Notebook (.ipynb) containing:
- Well-commented, clean code
- All outputs and visualizations
- Explanations for each step
- Analysis and interpretation of results
- Model comparison and recommendations

## 📊 Evaluation Metrics

The project uses the following metrics to evaluate model performance:
- **Accuracy:** Overall correctness of predictions
- **Precision:** Ability to avoid false positives
- **Recall:** Ability to identify all positive cases (critical in medical diagnosis)
- **F1-Score:** Harmonic mean of precision and recall
- **Confusion Matrix:** Detailed breakdown of prediction outcomes

## ⚠️ Important Considerations

- **False Negatives:** In medical diagnosis, failing to identify a disease (false negative) can have severe consequences
- **Feature Scaling:** Essential for distance-based algorithms like Logistic Regression
- **Hyperparameter Tuning:** Critical for optimizing model performance
- **Interpretability:** Important in healthcare applications for trust and transparency

## 👥 Course Information

**Course:** Artificial Intelligence / Data Science  
**Topic:** Classification Models for Cardiovascular Disease Prediction  
**Focus:** Supervised Learning, Binary Classification, Model Evaluation

## 📚 Learning Outcomes

Upon completion, you will be able to:
- Work with real-world healthcare datasets
- Implement end-to-end machine learning pipelines
- Compare traditional and ensemble learning techniques
- Make data-driven decisions for model selection
- Understand the ethical implications of ML in healthcare

## 🙏 Acknowledgments

- Dataset provided by [Mendeley Data](https://data.mendeley.com/datasets/dzz48mvjht/1)
- Built using [scikit-learn](https://scikit-learn.org/) machine learning library
- Educational material for AI/Data Science course

---

**Note:** This is an educational project. For actual medical diagnosis, consult healthcare professionals and follow regulatory guidelines for medical AI systems.
