#  Model Evaluation Dashboard

An interactive dashboard for evaluating and comparing machine learning models with comprehensive performance metrics and visualizations.

## Project Overview

This project implements a complete Model Evaluation Dashboard that trains multiple machine learning models on a sentiment analysis dataset and provides interactive visualization of their performance metrics. The dashboard is designed to be user-friendly and provides comprehensive insights into model performance.

### Key Features
- **Multiple Models**: Logistic Regression, SVM, and Naive Bayes
- **Comprehensive Metrics**: Accuracy, Precision, Recall, and F1-Score
- **Interactive Visualizations**: Bar charts, Radar charts, Confusion Matrix, ROC Curves
- **Data Flexibility**: Sample dataset included, supports custom CSV upload
- **Export Functionality**: Download results as CSV
- **Dark Mode Support**: Toggle between light and dark themes

---

##  Task Requirements Checklist

###  Core Requirements
- [x] **Dataset**: Sentiment Analysis dataset (positive/negative reviews)
- [x] **Models**: Logistic Regression, SVM, Naive Bayes (3 models)
- [x] **Metrics**: Accuracy, Precision, Recall, F1-Score
- [x] **Libraries**: sklearn.metrics (accuracy_score, precision_score, recall_score, f1_score)
- [x] **Structured Dataset**: Model | Accuracy | Precision | Recall | F1-Score format
- [x] **Dashboard Sections**: 
  - Model Comparison Table
  - Bar Chart
  - Model Selection Dropdown
  - Detailed Metrics Display
- [x] **Visualizations**: matplotlib, seaborn, plotly
- [x] **Clean Code**: Modular, well-commented

###  Bonus Features
- [x] Confusion Matrix visualization
- [x] Upload custom dataset feature
- [x] Side-by-side model comparison
- [x] ROC Curve (advanced)
- [x] Export results as CSV
- [x] Dark mode UI

---

##  Technology Stack

### Core Libraries
```python
- Python 3.7+
- pandas 2.0.3
- numpy 1.24.3
- scikit-learn 1.3.0
- matplotlib 3.7.2
- seaborn 0.12.2
- plotly 5.17.0
