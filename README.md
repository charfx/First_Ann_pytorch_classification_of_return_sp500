# ANN Binary Classification with PyTorch

## Project Overview

This project implements an Artificial Neural Network (ANN) using PyTorch for binary classification on a time-series dataset.

The objective of the project is primarily educational:

* Understand the structure of an Artificial Neural Network (ANN)
* Learn how forward propagation works
* Understand loss calculation
* Explore backpropagation and gradient descent
* Train a neural network using PyTorch
* Evaluate model performance on unseen data

## Technologies Used

* Python
* PyTorch
* Pandas
* NumPy
* Scikit-Learn

## Model Architecture

The neural network consists of:

* Input Layer: 5 features
* Hidden Layer 1: 16 neurons + ReLU activation
* Hidden Layer 2: 8 neurons + ReLU activation
* Output Layer: 1 neuron + Sigmoid activation

Architecture:

Input → Linear(5,16) → ReLU → Linear(16,8) → ReLU → Linear(8,1) → Sigmoid

## Training Process

The dataset was split using a chronological (time-series) split to avoid data leakage.

Training steps:

1. Forward propagation
2. Loss computation using Binary Cross Entropy (BCELoss)
3. Backpropagation using `loss.backward()`
4. Weight updates using the Adam optimizer

## Evaluation Metrics

The model was evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

## Results

Initial evaluation showed a strong bias toward predicting the positive class.

After adjusting the classification threshold from 0.50 to 0.55, predictions became more balanced:

Confusion Matrix:

```text
[[101 152]
 [137 187]]
```

Metrics:

```text
Accuracy  : 50%
Macro F1  : 0.49
```

## Conclusion

The ANN architecture and training pipeline were successfully implemented and validated.

However, the final performance remained close to random guessing, indicating that the current input features contain little predictive information for the target variable.

This project demonstrates an important machine learning principle:

> A neural network can learn patterns present in the data, but it cannot create predictive information that is not contained in the features.

Future improvements could focus on feature engineering, additional market indicators, and alternative model architectures.
