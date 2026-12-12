# IJC437 Introduction to Data Science — Coding Report

**Jiarong Chen** — Data Science, University of Sheffield

Data Science student at the University of Sheffield, interested in data analysis, data visualisation and machine learning.

## Skills

- Python (pandas, NumPy, scikit-learn, NLTK, matplotlib)
- Data cleaning and exploratory data analysis
- Text mining: TF-IDF feature engineering
- Machine learning: logistic regression, model evaluation (ROC-AUC, confusion matrix)
- Jupyter / Google Colab, Git and GitHub

## Project description

This project predicts whether a user will click on a news article, using the MIND (Microsoft News Dataset) small training set. Candidate news items from user impression logs are expanded into labelled examples, merged with article titles and abstracts, cleaned, and converted into TF-IDF features. Two logistic regression models are trained and compared: one using titles only, and one using titles plus abstracts. The models are evaluated with accuracy, classification reports, confusion matrices, and ROC-AUC.

## Code

- `Intro_Assignment.ipynb` — the full analysis notebook (data loading, cleaning, TF-IDF features, model training, and evaluation), developed in Google Colab.

## Data

The project uses the MINDsmall_train dataset (news.tsv and behaviors.tsv) from the Microsoft News Dataset: https://msnews.github.io/

The data files are not stored in this repository because of their size. The notebook reads them from Google Drive (`Sheffield/Intro/Dataset`), so download the dataset from the link above and adjust the file paths to run the notebook.

## Video walkthrough

A 3-minute video walkthrough of the report and code will be added here.
