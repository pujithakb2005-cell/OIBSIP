# Task 4 - Sentiment Analysis

## Objective
Twitter tweets ni Positive / Negative ani classify chese ML model build cheyadam.

## Dataset
Twitter Sentiment Analysis - 31,962 tweets (Negative: 29,720, Positive: 2,242)

## Steps
1. Text Preprocessing - URLs, @, #, stopwords remove chesam
2. TF-IDF Vectorization (5000 features)
3. Train 2 Models - Naive Bayes & Logistic Regression

## Results
- Naive Bayes Accuracy: 94.16%
- Logistic Regression Accuracy: 94.11%

## Key Learning
Dataset imbalance valla Positive tweets recall takkuva vachindi (0.20).
Error Analysis lo 363 Positive tweets ni model Negative ani wrong ga predict chesindi.

## Tools
Python, Pandas, Scikit-learn, NLTK, Seaborn, Jupyter Notebook
