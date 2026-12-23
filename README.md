# AI-Based-Email-Phishing-Detection-Using-Machine-Learning-Overview
Overview

This project implements a machine learning-based email phishing detection system using Python and Logistic Regression.The objective is to identify potentially malicious phishing emails by analysing email text and classifying messages as either Phishing or Legitimate (Safe).The project follows a machine learning workflow, starting with Exploratory Data Analysis (EDA), followed by data preprocessing, feature extraction, model training, and evaluation.

# Objectives

1.Understand patterns and characteristics of phishing emails.
2.Perform Exploratory Data Analysis (EDA) to identify trends in the dataset.
3.Preprocess and clean email text data.
4.Extract meaningful features using TF-IDF vectorisation.
5.Train a Logistic Regression classification model.
6.Evaluate model performance using classification metrics.
7.Predict whether new email messages are phishing or legitimate.

# Technologies Used
1.Kali Linux: Development and testing environment.
2.Python: Main programming language.
3.Pandas: Data manipulation and analysis.
4.NumPy: Numerical operations.
5.Matplotlib: Data visualisation.
6.Seaborn: Statistical visualisation.
7.Scikit-learn: Machine learning and model evaluation.
8.TF-IDF: Text feature extraction.
9.Logistic Regression: Binary classification algorithm.

# Project Workflow

1. Data Collection-Loaded a labelled email dataset containing phishing and legitimate email samples.
2. Exploratory Data Analysis (EDA)-Analysed the dataset to understand its structure, identify patterns and examine the distribution of phishing and legitimate emails.
3. Data Preprocessing-Cleaned and prepared the email text for machine learning.
4. Feature Extraction-Used TF-IDF (Term Frequency-Inverse Document Frequency) to convert email text into numerical features.
5. Model Training-Implemented Logistic Regression to learn patterns from labelled email data.
6. Model Evaluation-Evaluated the model using accuracy, precision, recall, F1-score and a confusion matrix.
7. Email Classification-Used the trained model to predict whether an email message is phishing or legitimate.

# Machine Learning Approach

1.Logistic Regression-A supervised machine learning algorithm used to classify email messages into two categories:

a.Phishing

b.Legitimate

2.TF-IDF Vectorisation-Converts email text into numerical representations that allow the machine learning model to identify important words and patterns.

3.Development Environment-The project was developed and executed in a Kali Linux home lab using the Linux terminal and Python scripts.

4.Installation and Execution

# Steps

1.Clone the repository
git clone YOUR_GITHUB_REPOSITORY_URL
cd AI-Email-Phishing-Detection

2.Create a virtual environment
python3 -m venv venv
source venv/bin/activate

3.Install dependencies
pip install -r requirements.txt

4.Run the project
python3 eda.py
python3 phishing_detection.py

# Key Learning Outcomes
1.Understanding phishing email characteristics.

2.Applying EDA to cybersecurity datasets.

3.Learning text preprocessing and TF-IDF feature extraction.

4.Understanding supervised machine learning.

5.Implementing Logistic Regression for binary classification.

6.Evaluating machine learning models using classification metrics.

7.Working with Python and security-related data in Kali Linux.
