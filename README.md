
# Student Performance Analysis using Exploratory Data Analysis (EDA)

## 1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a self-created Student Performance Dataset using Python.

The experiment analyzes student academic performance through descriptive statistics, data visualization, correlation analysis, and outlier detection.

A Logistic Regression classification model is also implemented to predict whether a student passes or fails.

## 2. Objectives

- Calculate mean, median, mode, and standard deviation.
- Visualize student grades using histograms and box plots.
- Analyze relationships between variables using scatter plots.
- Perform correlation analysis.
- Detect outliers using the IQR method.
- Predict student Pass/Fail results using Logistic Regression.
- Evaluate the model using TP, TN, FP, FN, Accuracy, Precision, Recall, and F1-score.

## 3. Dataset Description

A synthetic dataset of 100 students is generated using Python and NumPy.

The dataset contains the following attributes:

| Attribute | Description |
|---|---|
| Student_ID | Unique student identification |
| Study_Hours | Daily study hours |
| Attendance | Attendance percentage |
| Assignment_Score | Assignment marks |
| Internal_Marks | Internal examination marks |
| Previous_Score | Previous examination marks |
| Absences | Number of absences |
| Final_Grade | Final academic grade |
| Result | Pass or Fail |

Pass criteria: Final Grade >= 40

Fail criteria: Final Grade < 40

## 4. Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Methodology

1. Import required Python libraries.
2. Generate a synthetic student performance dataset.
3. Perform data inspection and preprocessing.
4. Calculate descriptive statistics.
5. Visualize grade distributions.
6. Perform correlation analysis.
7. Detect outliers using the IQR method.
8. Create Pass/Fail classification labels.
9. Split the dataset into training and testing sets.
10. Train a Logistic Regression model.
11. Evaluate classification performance.

## 6. Evaluation Metrics

The classification model is evaluated using:

- True Positive (TP)
- True Negative (TN)
- False Positive (FP)
- False Negative (FN)
- Accuracy
- Precision
- Recall
- F1-score

## 7. Experimental Results

The current model execution produced the following results:

| Metric | Value |
|---|---:|
| True Positive | 18 |
| True Negative | 0 |
| False Positive | 2 |
| False Negative | 0 |
| Accuracy | 90.00% |
| Precision | 90.00% |
| Recall | 100.00% |
| F1-score | 94.74% |

Note: The model predicted all test samples as Pass. Therefore, it did not correctly identify any Fail cases.

## 8. Repository Structure

Student-Performance-EDA/
│
├── Student_Performance_EDA.ipynb
├── README.md
└── outputs/

## 9. Conclusion

Exploratory Data Analysis was successfully performed on the self-created student performance dataset.

Statistical measures, visualizations, correlation analysis, and outlier detection were used to understand student performance patterns.

A Logistic Regression model was implemented to classify students into Pass and Fail categories. Its performance was evaluated using a confusion matrix and classification metrics.

The experiment demonstrates the application of Python and machine learning techniques in educational data analysis.

## 10. Author

Student Shreya Gupta  
Registration number 25BET10052  

Course: Educational Data Mining and Learning Analytics
