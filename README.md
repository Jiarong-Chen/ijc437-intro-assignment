# IJC437 Introduction to Data Science — Coding Report

**Jiarong Chen** — MSc Data Science, School of Information, Journalism and Communication, University of Sheffield

## Project description

Based on the MIND-small dataset, this project explores the value of predicting user clicks from news headlines alone and whether adding abstracts improves performance. Experiments show that headlines carry a weak click signal, while simply appending abstracts introduces noise and slightly lowers performance. The project implements a leak-free evaluation workflow under class imbalance; future work could incorporate pretrained language models and user behavior features to overcome the limitations of linear models.

## Code

- `Intro_Assignment.ipynb` — the full analysis notebook (data loading, cleaning, TF-IDF features, model training, and evaluation), developed in Google Colab.

## Data

The project uses the MINDsmall_train dataset (news.tsv and behaviors.tsv) from the Microsoft News Dataset: https://msnews.github.io/

The data files are not stored in this repository because of their size. The notebook reads them from Google Drive (`Sheffield/Intro/Dataset`), so download the dataset from the link above and adjust the file paths to run the notebook.

## Video walkthrough

[Video Walkthrough](https://github.com/Jiarong-Chen/ijc437-intro-assignment/releases/download/v1.0/Video.Walkthrough.3.mp4)


## Running the Code

The analysis is contained in a single Jupyter notebook, `Intro_Assignment.ipynb`, developed in Google Colab. It can be run either in Colab or in a local Jupyter environment with Python 3.10 or later.

### Installation and Execution

Install the required packages (already available in Colab):

```
pip install pandas numpy scikit-learn matplotlib seaborn
```

Download the MIND-small dataset as described in the Data section above and adjust the data file paths in the notebook to point to your copy of `news.tsv` and `behaviors.tsv`. Then open the notebook and run all cells from top to bottom:

```
jupyter notebook Intro_Assignment.ipynb
```

Running the notebook end to end reproduces the analysis in the report: data loading and cleaning, TF-IDF feature construction from titles (and abstracts), model training, and evaluation. The full notebook should complete in a few minutes on a typical laptop.
