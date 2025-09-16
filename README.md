
## **Basic Feedforward Neural Network** from Ncratch using **NumPy**

##  Objective

To implement a minimal neural network in Python (without deep learning libraries like TensorFlow or PyTorch) that can learn to recognize binary-encoded representations of characters A, B, and C.

##  Approach

1. **Data Representation**: Each letter (A, B, C) is manually represented as a 5x6 binary matrix (30 pixels), then flattened into a 1D vector.  
2. **Neural Network**: A simple feedforward neural network with:
   - 1 hidden layer (10 neurons, sigmoid activation)
   - 1 output layer (3 neurons, softmax activation)  
3. **Training**: The network is trained using cross-entropy loss and gradient descent.  
4. **Evaluation**: Accuracy and loss are tracked over 5000 epochs, and predictions are visualized.

##  Methodology

### 1. Input Encoding

- Binary matrices (5x6) are flattened to 30-length vectors.
- Three patterns are used as training data, each corresponding to a label (0 for A, 1 for B, 2 for C).

### 2. One-Hot Label Encoding

Labels are converted into one-hot encoded vectors:

### 3. Neural Network Architecture

 **Input layer**: 30 nodes (pixels)  
 **Hidden layer**: 10 neurons (sigmoid activation)  
 **Output layer**: 3 neurons (softmax for multi-class classification)

### 4. Forward Pass

 Hidden activation: `a1 = sigmoid(X·W1 + b1)`  
 Output: `a2 = softmax(a1·W2 + b2)`

### 5. Loss Function

 Cross-entropy loss is used to measure the difference between predictions and true labels.

### 6. Backpropagation

 Gradients are computed manually using the chain rule.  
 Weights (`W1`, `W2`) and biases (`b1`, `b2`) are updated using gradient descent.

### 7. Training Loop

- The model is trained for 5000 epochs.  
- At each epoch, loss and accuracy are recorded.

### 8. Visualization

- Training curves (loss and accuracy over epochs) are plotted.  
- Final predictions for each input are visualized along with the predicted class.

---

## 📊 Analysis

- The network is able to **perfectly classify** all three inputs by the end of training, achieving **100% accuracy**.
- Loss consistently decreases, showing effective learning.
- Training over just three samples is not realistic for generalization but is sufficient for this toy example.


## ✅ Key Findings

- Even with a very small neural network and dataset, it is possible to train a model to **perfectly memorize** binary patterns.
- This project demonstrates the **fundamental principles of neural networks**, including:
  - Data encoding
  - Weight initialization
  - Forward and backward propagation
  - Loss minimization
- This setup serves as a strong educational tool for understanding the **inner workings of neural networks**, without relying on high-level libraries.

## Requirements

- Python 3
- `numpy`
- `matplotlib`
