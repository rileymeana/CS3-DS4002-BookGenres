# CS3 DS 4002 - Beyond the Cover: Predicting Book Genres Using Machine Learning

## Overview
This repository contains materials for a DS 4002 case study on predicting book genres from titles and synopses. Students will explore genre distributions, prepare text data, train a multi-label classifier, and evaluate whether its recommendations can help an online bookstore organize its catalog. Adapted from [DS 4002 Project 1](https://github.com/oliviapang/DS4002_Project_1).

## Hook and Rubric Documents
- [CS3_Hook_Books.pdf](CS3_Hook_Books.pdf) introduces the scenario and mission.
- [CS3_Rubric_Books.pdf](CS3_Rubric_Books.pdf) describes the tasks, submission requirements and success criteria.

## Data & Coding References
The data contains book titles, synopses and genre labels. Books can have more than one genre. Follow the [DATA instructions](DATA/README.md) to obtain the original CSV and generate `cleaned_book_data.csv`.

The [SCRIPTS instructions](SCRIPTS/README.md) link to the original reference notebooks:
- `1_Data_Set_Cleaning_&_EDA_Script.ipynb`
- `2_Train_Model.ipynb`
- `3_Evaluate_&_Plot.ipynb`

Use Google Colab or Python with pandas, numpy, matplotlib, seaborn, scikit-learn and joblib. Compare a most-common-genre baseline against a TF-IDF and logistic regression classifier. Use seed 42, an 80/20 train/test split, five-fold cross-validation, a 0.50 probability threshold and a minimum genre frequency of 20. Evaluate exact match, hit rate, top-three hit rate and per-genre F1.

## Reference Materials
- [Classification — Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course/classification/): introductory reading.
- [Working With Text Data — scikit-learn](https://scikit-learn.org/1.4/tutorial/text_analytics/working_with_text_data.html): technical reading.
- [Full reading list and original project references](Reference%20Materials/README.md).

## Attribution
Original project: https://github.com/oliviapang/DS4002_Project_1. Repository organization inspired by https://github.com/vivianjjiang/CS3-DS4002-HateSpeech. Consult the original MIT license for code reuse and the dataset's separate terms before redistribution.
