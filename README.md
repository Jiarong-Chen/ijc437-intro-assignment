# IJC437 Introduction to Data Science — Coding Report

**Jiarong Chen** — Data Science, University of Sheffield


## Skills

- Python (pandas, NumPy, scikit-learn, NLTK, matplotlib)
- Data cleaning and exploratory data analysis
- Text mining: TF-IDF feature engineering
- Machine learning: logistic regression, model evaluation (ROC-AUC, confusion matrix)
- Jupyter / Google Colab, Git and GitHub

## Project description

Based on the MIND-small dataset, this project explores the value of predicting user clicks from news headlines alone and whether adding abstracts improves performance. Experiments show that headlines carry a weak click signal, while simply appending abstracts introduces noise and slightly lowers performance. The project implements a leak-free evaluation workflow under class imbalance; future work could incorporate pretrained language models and user behavior features to overcome the limitations of linear models.

## Code

- `Intro_Assignment.ipynb` — the full analysis notebook (data loading, cleaning, TF-IDF features, model training, and evaluation), developed in Google Colab.

## Data

The project uses the MINDsmall_train dataset (news.tsv and behaviors.tsv) from the Microsoft News Dataset: https://msnews.github.io/

The data files are not stored in this repository because of their size. The notebook reads them from Google Drive (`Sheffield/Intro/Dataset`), so download the dataset from the link above and adjust the file paths to run the notebook.

## Video walkthrough

A 3-minute video walkthrough of the report and code will be added here.
