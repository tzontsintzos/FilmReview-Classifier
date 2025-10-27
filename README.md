# FilmReview-Classifier

A machine learning project for classifying movie reviews from the IMDB dataset using multiple classification algorithms. This project implements both custom versions and scikit-learn implementations of Naive Bayes, Random Forest, and Logistic Regression classifiers.

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Algorithms](#algorithms)
- [Results](#results)
- [Requirements](#requirements)
- [Documentation](#documentation)

## Overview

This project aims to classify movie reviews as positive or negative using the IMDB dataset. It includes:
- **Custom implementations** of three machine learning algorithms from scratch
- **Scikit-learn implementations** for performance comparison
- **Comprehensive evaluation metrics** including accuracy, precision, recall, and F1-score
- **Learning curves visualization** to analyze model performance

## Features

- Binary text classification on IMDB movie reviews
- Feature extraction using CountVectorizer with customizable parameters
- Custom implementations of ML algorithms for educational purposes
- Performance comparison between custom and library implementations
- Detailed classification reports and learning curves
- Hyperparameter tuning capabilities

## Project Structure

```
FilmReview-Classifier-main/
├── 3200025-3200090-3200211/
│   └── 3200025-3200090-3200211/
│       ├── NaiveBayes .py          # Custom Naive Bayes implementation
│       ├── NaiveBayesSK.py         # Scikit-learn Naive Bayes
│       ├── RandomForest.py          # Custom Random Forest implementation
│       ├── RandomForestSK.py        # Scikit-learn Random Forest
│       ├── LogisticRegression.py    # Custom Logistic Regression
│       ├── LogisticRegressionSK.py  # Scikit-learn Logistic Regression
│       └── MLP.py                   # Multi-Layer Perceptron
├── Analytical Review.pdf            # Detailed project analysis
└── README.md                        # This file
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/FilmReview-Classifier.git
cd FilmReview-Classifier
```

2. Install required dependencies:
```bash
pip install numpy scikit-learn matplotlib keras tensorflow
```

## Usage

Run any of the classifier scripts:

```bash
# Custom Naive Bayes
python "3200025-3200090-3200211/3200025-3200090-3200211/NaiveBayes .py"

# Scikit-learn Naive Bayes
python 3200025-3200090-3200211/3200025-3200090-3200211/NaiveBayesSK.py

# Custom Random Forest
python 3200025-3200090-3200211/3200025-3200090-3200211/RandomForest.py

# Custom Logistic Regression
python 3200025-3200090-3200211/3200025-3200090-3200211/LogisticRegression.py
```

## Algorithms

### Part A: Custom Implementations

#### 1. Naive Bayes
- Loads IMDB dataset using Keras's `imdb.load_data`
- Hyperparameters: `m=1000`, `n=0.9`, `k=50`
- Custom `CustomNaiveBayes` class implementing:
  - Class probability computation
  - Feature probability computation
  - Log-likelihood prediction
- Generates learning curves for different training sizes
- Evaluates on both training and test sets

#### 2. Random Forest
- Hyperparameters: `m=1000`, `n=0.9`, `k=50`, `n_estimators=10`, `max_depth=3`
- Custom implementations:
  - `myRandomForestClassifier`: Ensemble of decision trees
  - `ID3DecisionTree`: Decision tree with Information Gain splitting
- Bootstrap sampling for tree diversity
- Performance metrics and learning curve visualization

#### 3. Logistic Regression
- Hyperparameters: `m=1000`, `n=0.9`, `k=50`, `lambda_param=0.01`
- Custom `LogisticRegression` class implementing:
  - Stochastic gradient descent optimization
  - L2 regularization
  - Sigmoid activation function
- Detailed performance evaluation

### Part B: Scikit-Learn Comparisons

#### Naive Bayes (Scikit-Learn)
- Uses `BernoulliNB()` for binary features
- **Result**: Custom implementation showed slightly higher accuracy

#### Random Forest (Scikit-Learn)
- Uses `RandomForestClassifier()` with optimized parameters
- **Result**: Better performance with higher accuracy and faster execution

#### Logistic Regression (Scikit-Learn)
- Uses `LogisticRegression()` with SAGA solver
- **Result**: Similar accuracy but significantly faster execution time

## Results

### Performance Summary

| Algorithm | Custom Implementation | Scikit-Learn | Training Speed |
|-----------|----------------------|--------------|----------------|
| Naive Bayes | Higher accuracy | Good | Fast |
| Random Forest | Good baseline | Better | Much faster |
| Logistic Regression | Comparable | Comparable | Much faster |

### Key Findings
- Custom implementations provide educational insight into algorithm mechanics
- Scikit-learn implementations offer optimized performance for production use
- All models achieve reasonable classification accuracy on IMDB dataset
- Learning curves indicate proper model convergence

## Requirements

- Python 3.7+
- numpy
- scikit-learn
- matplotlib
- keras
- tensorflow

## Documentation

For detailed analysis, methodology, and results, please refer to [Analytical Review.pdf](Analytical Review.pdf).

## Hyperparameters Explained

- **m**: Number of most frequent words to include in vocabulary
- **n**: Maximum document frequency (words appearing in >90% of documents are excluded)
- **k**: Minimum document frequency (words appearing in <k documents are excluded)
- **n_estimators**: Number of trees in Random Forest
- **max_depth**: Maximum depth of each decision tree
- **lambda_param**: Regularization parameter for Logistic Regression

## Authors

Student IDs: 3200025, 3200090, 3200211

## License

This project is part of an academic assignment at Athens University of Economics and Business (AUEB).
