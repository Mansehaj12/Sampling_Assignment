# Sampling Assignment – Credit Card Dataset

## Objective
The objective of this assignment is to study the effect of different sampling techniques on the performance of multiple machine learning models when applied to a highly imbalanced dataset. The goal is to understand how data balancing influences classification accuracy.

---

## Dataset
The dataset used in this assignment contains credit card transaction records.  
The target variable `Class` represents:
- `0` → Non-fraudulent transaction  
- `1` → Fraudulent transaction  

The dataset is highly imbalanced, with the majority of transactions belonging to the non-fraud class.

---

## Methodology
To handle the imbalance problem, the following steps were performed:

1. The original dataset was kept imbalanced to reflect real-world conditions.
2. Five different samples were created using stratified sampling to preserve the original class distribution.
3. Each sample was divided into training and testing sets.
4. Sampling techniques were applied only to the training data to avoid data leakage.
5. Multiple machine learning models were trained and evaluated using accuracy as the performance metric.

---

## Sampling Techniques Used
- Random Undersampling  
- Random Oversampling  
- SMOTE (Synthetic Minority Over-sampling Technique)  
- SMOTE with Tomek Links  
- No Sampling (Baseline case)

---

## Machine Learning Models
The following five models were used to analyze the impact of sampling techniques:

- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  
- Support Vector Machine (SVM)  
- Gaussian Naive Bayes  

These models were chosen to cover linear, tree-based, ensemble, margin-based, and probabilistic learning approaches.

---

## Evaluation Metric
Accuracy was used as the evaluation metric to compare the performance of different sampling techniques across various models. The final accuracy values were computed by averaging results across five samples.

---

## Results and Discussion
The results show that no single sampling technique performs best for all models. Some models achieve higher accuracy with undersampling, while others benefit more from synthetic oversampling methods like SMOTE. This indicates that the effectiveness of a sampling technique is highly dependent on the type of classifier used.

---

## Conclusion
This assignment demonstrates that handling class imbalance is a crucial step in building reliable machine learning models. Sampling techniques significantly influence model performance, and their impact varies across different algorithms. Therefore, sampling strategy selection should be done carefully based on the chosen model and problem requirements.

---

## Repository Structure
