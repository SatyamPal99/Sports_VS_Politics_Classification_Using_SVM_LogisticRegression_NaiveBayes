
# Sports vs Politics Text Classification

## Problem 4 – Machine Learning Assignment

This project implements a binary text classification system that reads a document 
and predicts whether it belongs to the Sports category or the Politics category.

The objective of this assignment is to compare multiple machine learning techniques 
using different feature representation methods.

---

## Dataset Used

This project uses the 20 Newsgroups Dataset, available through the Scikit-learn library.

### Selected Categories

Sports Categories:
- rec.sport.baseball  
- rec.sport.hockey  

Politics Categories:
- talk.politics.misc  
- talk.politics.guns  
- talk.politics.mideast  

Headers, footers, and quoted replies were removed to ensure classification 
is based only on meaningful content.

---

## Feature Representation Methods

1. Bag of Words (BoW)  
2. TF-IDF  
3. N-grams (Unigram + Bigram)  

---

## Machine Learning Models Compared

1. Multinomial Naive Bayes  
2. Logistic Regression  
3. Support Vector Machine (SVM)  

Total Experiments Conducted:
3 Feature Methods × 3 ML Models = 9 Experiments

---

## Quantitative Results

### Table 1: Performance Comparison of Models

| Feature Method | Model | Accuracy |
|---------------|--------|----------|
| Bag of Words | Naive Bayes | 94.41% |
| Bag of Words | Logistic Regression | 92.79% |
| Bag of Words | SVM | 90.27% |
| TF-IDF | Naive Bayes | 93.69% |
| TF-IDF | Logistic Regression | 93.33% |
| TF-IDF | SVM | 93.51% |
| N-grams | Naive Bayes | 91.71% |
| N-grams | Logistic Regression | 93.33% |
| N-grams | SVM | 93.33% |

---

## How to Run

Install dependencies:

pip install scikit-learn nltk matplotlib

Run the program:

python problem4_sports_politics_classifier.py

---

## Conclusion

This project compares three feature extraction techniques and three machine learning models 
for Sports vs Politics text classification.

