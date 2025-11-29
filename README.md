# Neural Network from Scratch for Iris Classification

This project implements a **feedforward neural network from scratch** using **NumPy** for multiclass classification on the Iris dataset. It includes multiple activation functions, manual forward and backward propagation, gradient descent optimization, and loss visualization.

---

## Features

- Supports multiple activation functions:
  - Sigmoid
  - Tanh
  - ReLU
  - Leaky ReLU
  - Softmax (output layer for classification)
- One-hot encoding of labels for softmax
- Feature normalization with MinMaxScaler
- Manual implementation of forward pass, backpropagation, and weight updates
- Gradient descent optimization for minimizing cross-entropy loss
- Training and test accuracy evaluation
- Loss curve visualization
- Adjustable learning rate and epochs

---

## Dataset

- **Iris Dataset** from sklearn (`load_iris`)  
- Features used: Sepal length, Sepal width, Petal length
- Labels one-hot encoded for multiclass classification

---

## How to Run

1. Clone the repository:
```bash
git clone https://github.com/Muneeza4/Neural_Network_from_Scratch_for_Iris_Classification.git
