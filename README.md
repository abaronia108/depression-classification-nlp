# Cross-Platform Depression Classification (X → Reddit)

MSDS 453 (NLP) final project, Northwestern University.

Can a depression classifier trained on X (Twitter) posts generalize to Reddit?

## Data

- **X:** 20,000 posts, balanced ([Kaggle](https://www.kaggle.com/datasets/infamouscoder/mental-health-social-media))
- **Reddit:** 1,841 posts, 70.2% depression ([Pirina & Çöltekin, 2018](https://github.com/Inusette/Identifying-depression))

## Methods

- **Features:** TF-IDF, Doc2Vec, VADER and DistilBERT sentiment
- **Classifiers:** Logistic Regression, Naive Bayes, Random Forest
- **Topic modeling:** BERTopic and LDA on depression-labeled posts

## Results

| Best model | Accuracy | F1 |
|---|---|---|
| X holdout: TF-IDF + Naive Bayes | 0.760 | 0.774 |
| Reddit: Doc2Vec + Naive Bayes | 0.703 | 0.824 |
| Reddit: majority-class baseline | 0.702 | 0.825 |

- No model meaningfully beat the Reddit baseline, so generalization was not demonstrated
- Sentiment alone was generally much weaker than text features on X
- Sleep, therapy and relationship themes appeared on both platforms

## Run

Open the notebook in Google Colab and upload the Kaggle CSV as `Mental-Health-Twitter 3.csv`.

*Coursework only. Not a diagnostic tool.*
