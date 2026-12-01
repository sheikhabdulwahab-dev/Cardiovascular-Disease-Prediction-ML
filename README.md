# Comparative Analysis of Machine Learning Models for Cardiovascular Disease Prediction

**Course:** Introduction to Machine Learning  
**Group Members:** Sheikh Abdul Wahab & Muneeb  
**Instructor:** Sir Muddassir Bajwa  

## Overview
This project compares 5 supervised Machine Learning models (Logistic Regression, Decision Tree, KNN, Random Forest, and Gradient Boosting) against a Baseline Dummy Classifier on 70,000 clinical patient records from Kaggle (`cardio_train.csv`).

## Key Results
- **Best Model:** Tuned Gradient Boosting (`learning_rate=0.05`, `max_depth=4`, `n_estimators=150`)
- **Test Performance:** Accuracy = 73.36% | Precision = 74.71% | Recall = 69.77% | F1-Score = 72.16% | ROC-AUC = 0.8009
- **Top Features:** Systolic Blood Pressure (`ap_hi`: 71.8%), Age (`age_years`: 12.9%), Cholesterol (7.3%), and Engineered BMI (2.1%).

## Folder Structure
- `Code/` – Jupyter Notebook (`ML_Project.ipynb`)
- `Dataset/` – `cardio_train.csv`
- `Report/` – Final Project Report PDF & Turnitin Reports (Similarity + AI)
- `Presentation/` – 15-Slide PowerPoint (`ML_Project_Presentation.pptx`)
- `Links.txt` – Dataset & Google Drive Video Presentation links
