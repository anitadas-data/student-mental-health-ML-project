# student-mental-health-ML-project
# Student Depression Prediction | Machine Learning Project

## 1. Project Overview

Student mental health is an important concern in educational institutions. Academic pressure, personal relationships, financial difficulties, social environments, and lifestyle factors can influence students' mental well-being.

The objective of this project is to analyze student-related factors and develop a Machine Learning classification model that predicts whether a student belongs to the depression or non-depression category based on the available dataset.

Using Python, data analysis, visualization, and Logistic Regression, this project explores patterns in student data and demonstrates how Machine Learning can be applied to understand potential mental health risk indicators.

**Note:** This model is an educational project and is not intended to diagnose depression or replace professional mental health assessments.

## 2. Problem Statement

Students face different challenges during their academic journey. However, understanding how academic, social, personal, and financial factors relate to student mental health can be challenging.

The main problem addressed in this project is:

- How can we analyze different student-related factors to identify patterns associated with depression?
- What insights can we discover from students' academic, social, and personal backgrounds?
- Can a Machine Learning classification model predict depression categories using these features?

The project uses historical student data to explore these questions and build a predictive model.

## 3. Project Objectives

- Perform Exploratory Data Analysis (EDA) to understand the dataset.
- Identify patterns and distributions in student-related factors.
- Detect and handle outliers.
- Prepare categorical and numerical features for Machine Learning.
- Build a Logistic Regression classification model.
- Evaluate model performance using classification metrics.
- Understand the limitations of prediction in a mental health context.

## 4. Dataset Information

The dataset contains information about students' academic, social, personal, and financial backgrounds.

**Dataset dimensions:**
- Initial records: 4,464
- Total columns: 13
- Missing values: 0
- Target variable: Depression

**Features included:**

| Feature | Description |
|---|---|
| Gender | Student's gender |
| Age | Student's age |
| Family_background | Family background |
| Relationship_status | Relationship status |
| Marital_status | Marital status |
| Living_style | Living arrangement |
| Current_semester | Current academic semester |
| CGPA | Academic performance |
| friend_circle | Social circle |
| Health_condition | Health-related information |
| Cost_without_study | Financial expenses |
| Home_division | Home location category |
| Depression | Target variable |

## 5. Exploratory Data Analysis (EDA)

EDA was performed to understand the dataset before applying Machine Learning.

The analysis focused on:
- Understanding the distribution of numerical and categorical features.
- Examining the target variable distribution.
- Exploring student demographics and academic information.
- Understanding the distribution of social, personal, and financial factors.
- Identifying unusual values and potential outliers.
- Exploring relationships between features and the target variable.

### Key Dataset Insights

**1. Target Variable Distribution**

The dataset contains two categories:

- No Depression: 3,263 students
- Depression: 1,201 students

This shows that the dataset has more observations in the non-depression category than in the depression category.

**2. Data Quality**

- No missing values were found in the dataset.
- The dataset contained 4,464 records and 13 columns.
- Data quality checks were performed before model development.

**3. Outlier Detection**

Outlier detection was performed using statistical techniques.

CGPA was identified as having outliers, and these observations were handled during preprocessing.

After removing the identified CGPA outliers, the dataset contained 4,452 records.

**Important:** EDA helps identify patterns and associations in the dataset, but it does not establish that any particular factor causes depression.

## 6. Data Preprocessing

Before training the model, the dataset was prepared through the following steps:

1. Checked dataset dimensions and data types.
2. Checked for missing values and duplicates.
3. Detected and handled CGPA outliers.
4. Separated independent variables (X) and the target variable (y).
5. Applied One-Hot Encoding to categorical features.
6. Applied appropriate target encoding.
7. Scaled selected numerical features.
8. Split the dataset into training and testing sets.

**Train-Test Split:**
- Training data: 80%
- Testing data: 20%
- Random State: 34

## 7. Machine Learning Model

### Logistic Regression

Logistic Regression was selected for this project because it is a commonly used classification algorithm that predicts the probability of an observation belonging to a particular class.

The model was trained using the preprocessed student dataset to classify students into:

- 0 – No Depression
- 1 – Depression

## 8. Model Evaluation and Results

The model was evaluated using the following performance metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report

### Classification Results

| Metric | No Depression (0) | Depression (1) |
|---|---:|---:|
| Precision | 0.64 | 0.83 |
| Recall | 0.75 | 0.73 |
| F1-Score | 0.69 | 0.77 |
| Support | 102 | 162 |

**Overall Model Accuracy: 74%**

### Understanding the Results

- **Precision:** The model achieved 0.83 precision for the depression class, indicating that 83% of its positive predictions were correct in the test set.
- **Recall:** The model achieved 0.73 recall for the depression class, meaning it identified 73% of the actual positive cases in the test set.
- **F1-Score:** The depression category achieved an F1-score of 0.77, showing the balance between precision and recall.

The model demonstrates a useful baseline for exploring student depression classification, although further improvements and validation are needed.

## 9. Tools and Technologies

- **Programming Language:** Python
- **Libraries:**
  - NumPy
  - Pandas
  - Matplotlib
  - Seaborn
  - Scikit-learn
- **Environment:** Jupyter Notebook

## 10. Key Learnings

Through this project, I gained practical experience in:

- Performing Exploratory Data Analysis on a real-world problem.
- Understanding numerical and categorical variables.
- Detecting and handling outliers.
- Applying encoding and feature scaling techniques.
- Preparing training and testing datasets.
- Implementing Logistic Regression.
- Evaluating classification models using different metrics.
- Understanding the importance of model performance beyond accuracy.

## 11. Future Improvements

Some possible improvements for this project include:

- Experimenting with additional classification algorithms.
- Performing hyperparameter tuning.
- Exploring feature importance and model interpretability.
- Improving model performance through further experimentation.
- Developing a user-friendly prediction interface.

## 12. Conclusion

This project helped me understand how Machine Learning can be applied to a real-world social and educational problem.

Starting with data exploration and preprocessing, I developed a Logistic Regression model to classify student depression categories and achieved an overall accuracy of 74%.

More importantly, this project helped me understand the complete Machine Learning workflow, from understanding the problem and analyzing data to training a model and evaluating its performance.

**This project is part of my continuous learning journey in Data Science and Machine Learning.**

---

**Author:** Anita Das  
**Project:** Student Depression Prediction  
**Domain:** Machine Learning | Classification
