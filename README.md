This notebook has two main parts:

Part 1 — Network Log Data Cleaning (early cells, using demo_dataset.csv):

Loads a 100-row network log dataset with columns: source IP, destination port, protocol, bytes transferred, threat level
Validates and cleans dirty data (invalid IPs, non-numeric ports/bytes, unknown threat levels)
Imputes missing values using median (numeric) and KNN imputation
One-hot encodes protocols and log-transforms bytes_transferred
Splits into train/val/test sets — but no model is trained on this data
Part 2 — SMS Spam Detection (main focus):

Downloads the UCI SMS Spam Collection (5,572 messages)
Preprocesses text: lowercasing → punctuation removal (keeping $ and !) → tokenization → stopword removal → Porter stemming
Trains a Multinomial Naive Bayes classifier via a sklearn Pipeline with CountVectorizer (unigrams + bigrams)
Tunes the smoothing parameter alpha via 5-fold GridSearchCV (best: alpha=0.25)
Tests on 5 example messages — correctly classifies all spam/ham
Saves the final model to spam_detection_model.joblib
