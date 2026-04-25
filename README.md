# Email Spam Classifier

A machine learning model that classifies emails as spam or not spam using Naive Bayes algorithm.

## Tech Stack
Python | Scikit-learn | Pandas | TF-IDF | Naive Bayes

## How It Works
- Loaded SMS Spam Collection dataset using Pandas
- Cleaned and preprocessed text data
- Converted text to numbers using TF-IDF Vectorizer
- Trained Naive Bayes classifier on the data
- Achieved 97.8% accuracy on test data

## Results
| Metric | Score |
|--------|-------|
| Accuracy | 97.8% |
| Spam Precision | 100% |
| Overall F1 Score | 0.98 |

## Dataset
SMS Spam Collection Dataset — UCI / Kaggle

## How to Run
1. Clone this repo
2. Upload spam.csv in your environment
3. Run spam_classifier.ipynb in Google Colab
