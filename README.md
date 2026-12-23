# Task 5: Decision Trees and Random Forests

## Project Overview
This project focuses on implementing Decision Tree and Random Forest algorithms for Heart Disease Prediction using Machine Learning.

The objective is to understand tree-based classification models, analyze overfitting, compare model accuracy, identify important features, and evaluate performance using cross-validation.

## Objective
- Train a Decision Tree Classifier.
- Visualize the Decision Tree.
- Analyze overfitting and control tree depth.
- Train a Random Forest Classifier.
- Compare Decision Tree and Random Forest accuracy.
- Interpret feature importances.
- Evaluate the model using 5-Fold Cross-Validation.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Graphviz (optional)

## Dataset
**Dataset:** Heart Disease Dataset

The dataset contains health-related features used to predict the presence or absence of heart disease.

The target variable represents the heart disease classification.

## Project Workflow

### 1. Data Exploration
- Loaded the Heart Disease dataset.
- Checked dataset dimensions.
- Examined column names and data types.
- Checked missing values.

### 2. Feature Selection
Separated the dataset into:
- X: Independent input features.
- y: Dependent target variable.

### 3. Train-Test Split
Split the dataset into:
- 80% Training data.
- 20% Testing data.

Used `random_state=42` and `stratify=y`.

### 4. Decision Tree Classifier
- Created a Decision Tree Classifier.
- Trained the model.
- Predicted test data.
- Evaluated accuracy and classification performance.

### 5. Decision Tree Visualization
Visualized the trained Decision Tree using Scikit-learn's `plot_tree()` function.

### 6. Overfitting Analysis
Compared training and testing accuracy.

Controlled model complexity using:

`max_depth=3`

Compared the original Decision Tree with the depth-limited Decision Tree.

### 7. Random Forest Classifier
Trained a Random Forest Classifier using:

`n_estimators=100`

Evaluated its predictions and classification performance.

### 8. Model Comparison
Compared Decision Tree and Random Forest accuracy using a comparison table and bar chart.

### 9. Feature Importance
Extracted and visualized Random Forest feature importance scores to identify the most influential input features.

### 10. Cross-Validation
Applied 5-Fold Cross-Validation to evaluate the consistency of the Random Forest model.

Calculated:
- Individual fold accuracy.
- Average cross-validation accuracy.
- Standard deviation.

## Results

The following table summarizes the evaluation metrics. Fill in the exact values from your Google Colab output.

| Evaluation Metric | Result |
|---|---|
| Decision Tree Accuracy | [Enter value]% |
| Random Forest Accuracy | [Enter value]% |
| Limited Decision Tree Accuracy | [Enter value]% |
| 5-Fold CV Average Accuracy | [Enter value]% |

## Visualizations
The project includes:

1. Decision Tree visualization.
2. Limited-depth Decision Tree visualization.
3. Training vs Testing accuracy comparison.
4. Decision Tree vs Random Forest accuracy comparison.
5. Random Forest feature importance graph.
6. Random Forest 5-Fold Cross-Validation graph.

## Key Learnings
- Understood how Decision Tree algorithms work.
- Learned how to visualize decision trees.
- Understood overfitting and how to control tree depth.
- Learned how Random Forest combines multiple decision trees.
- Compared the performance of two classification algorithms.
- Identified important features using feature importance.
- Evaluated model consistency using cross-validation.

## Conclusion
In this project, Decision Tree and Random Forest algorithms were implemented for Heart Disease Prediction.

The models were evaluated using accuracy, classification reports, and cross-validation. Tree depth was controlled to analyze overfitting, and feature importance was used to identify influential input variables.

This project provided practical experience with tree-based machine learning algorithms and model evaluation techniques.

**Note:** This is an educational machine learning project, not a medical diagnostic system.
