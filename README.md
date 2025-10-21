# Machine Learning Model Comparison

A simple machine learning project that compares different classification algorithms using the famous Iris dataset.

## Overview

This project implements and compares 6 different machine learning algorithms to classify iris flowers based on their physical characteristics (sepal and petal measurements). The goal is to determine which algorithm performs best for this classification task.

## Dataset

The project uses the **Iris Dataset**, which contains:
- 150 samples of iris flowers
- 4 features: sepal length, sepal width, petal length, petal width
- 3 classes: Iris-setosa, Iris-versicolor, Iris-virginica

The dataset is loaded directly from: `https://raw.githubusercontent.com/jbrownlee/Datasets/master/iris.csv`

## Algorithms Tested

The following machine learning algorithms are compared:

1. **Logistic Regression (LR)**
2. **Linear Discriminant Analysis (LDA)**
3. **K-Nearest Neighbors (KNN)**
4. **Decision Tree (CART)**
5. **Naive Bayes (NB)**
6. **Support Vector Machine (SVM)**

## Features

- Data exploration and visualization
- Box plots for feature distribution analysis
- 10-fold cross-validation for model evaluation
- Performance comparison across all algorithms
- Final model evaluation with confusion matrix and classification report

## Requirements

```bash
pandas
matplotlib
scikit-learn
```

## Installation

1. Clone this repository:
```bash
git clone <your-repo-url>
cd machine-learning
```

2. Install required packages:
```bash
pip install pandas matplotlib scikit-learn
```

## Usage

Simply run the Python script:

```bash
python machine-learning.py
```

The script will:
1. Load and display basic dataset information
2. Show box plots for data visualization
3. Train and evaluate all 6 algorithms
4. Display accuracy scores and standard deviations
5. Show algorithm comparison plots
6. Provide detailed classification report for the best model

## Results

The script outputs:
- Mean accuracy and standard deviation for each algorithm
- Visual comparison of algorithm performance
- Confusion matrix and classification report
- Final accuracy score

## What I Learned

- How to load and explore datasets with pandas
- Data visualization techniques using matplotlib
- Implementation of multiple ML algorithms with scikit-learn
- Cross-validation for reliable model evaluation
- Model comparison and selection techniques

## Future Improvements

- Add more visualization options
- Implement feature selection techniques
- Try hyperparameter tuning
- Add more performance metrics
- Create a simple web interface

---

*This is a beginner-friendly machine learning project perfect for understanding the basics of classification algorithms and model comparison.*