# Fashion Image Classification Using Feedforward Neural Networks (FNN)

This project demonstrates the application of Deep Learning to automate product categorization for retail. Using the Fashion-MNIST dataset, I built and trained a Feedforward Neural Network to recognize 10 different categories of clothing and accessories.

## Overview

A **Feedforward Neural Network (FNN)** is the simplest type of artificial neural network where connections between the nodes do not form a cycle. The information moves in only one direction—forward—from the input nodes, through the hidden layers, to the output nodes.



## Dataset

- **Source:** Fashion-MNIST (via Keras datasets).
- **Data Structure:** 70,000 grayscale images of 28x28 pixels.
- **Classes:**
  - 0: T-shirt/top
  - 1: Trouser
  - 2: Pullover
  - 3: Dress
  - 4: Coat
  - 5: Sandals
  - 6: Shirt
  - 7: Sneaker
  - 8: Bag
  - 9: Ankle boot

## Project Objectives

- **Preprocessing:** Normalize pixel values (0-255) to a scale of 0 to 1 to help the model converge faster.
- **Flattening:** Convert 2D image matrices (28x28) into 1D vectors (784 features).
- **Architecture Design:** Implement a multi-layer perceptron with `ReLU` activation for hidden layers and `Softmax` for multi-class output.
- **Optimization:** Use the `Adam` optimizer and `Sparse Categorical Crossentropy` loss function.

## Model Architecture

The model is built using the Keras Sequential API:
1. **Flatten Layer:** Transforms the input data.
2. **Dense Hidden Layer:** 128 neurons with ReLU activation.
3. **Output Layer:** 10 neurons (one per class) with Softmax activation to produce probabilities.



## Methods and Analysis

- **Training:** The model was trained over multiple epochs, observing the decrease in loss and increase in accuracy.
- **Evaluation:** Testing the model on unseen data to ensure it generalizes well to new fashion items.
- **Visualization:** Plotting sample images alongside their predicted labels to verify model performance qualitatively.



## Tech Stack

- **Language:** Python 3
- **Framework:** TensorFlow / Keras
- **Libraries:** - `numpy`: Numerical operations.
  - `matplotlib`: Data visualization.
- **Environment:** Jupyter / Google Colab

## How to Run

1. **Clone this repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/fashion-fnn-classifier.git
   cd fashion-fnn-classifier

2. *Install dependencies:*
   pip install tensorflow numpy matplotlib

3. *Open the notebook:*
   jupyter notebook 34_homwwork_simple_FNN_ai.ipynb
