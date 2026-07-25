# Experiment 2 - Multi-Layer Perceptron for Multi-Class Image Classification

## Objective

Implement a Multi-Layer Perceptron (MLP) using TensorFlow/Keras for multi-class image classification on the Fashion-MNIST dataset. The experiment also explores automated hyperparameter optimization using RandomizedSearchCV.

---

## Dataset

**Dataset:** Fashion-MNIST

- Training Images: 60,000
- Testing Images: 10,000
- Classes: 10
- Image Size: 28 × 28

Dataset Source:
https://github.com/zalandoresearch/fashion-mnist

---

## Experiment Workflow

- Dataset Exploration
- Image Visualization
- Class Distribution Analysis
- Image Flattening
- Pixel Normalization
- One-Hot Encoding
- MLP Construction
- Model Training
- Model Evaluation
- Hyperparameter Optimization
- Baseline vs Optimized Model Comparison

---

## Network Architecture

```
Input Layer (784)

↓

Dense Layer (128, ReLU)

↓

Dense Layer (64, ReLU)

↓

Output Layer (10, Softmax)
```

---

## Hyperparameter Optimization

RandomizedSearchCV was performed using SciKeras to optimize:

- Hidden Layers
- Hidden Neurons
- Learning Rate
- Batch Size
- Epochs
- Optimizer
- Activation Function

---

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- Classification Report

---

## Generated Visualizations

- Sample Images
- Class Distribution
- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss
- Confusion Matrix
- Hyperparameter Search Results
- Baseline vs Optimized Comparison

---

## Additional Task

Implemented the XOR Gate using a Single Layer Perceptron from scratch.

Since XOR is not linearly separable, the perceptron does not converge. Representative decision boundary updates were saved as subplot images to visualize the continuous weight changes.

---

## Technologies Used

- Python
- NumPy
- Matplotlib
- TensorFlow
- Keras
- SciKeras
- Scikit-Learn
- Google Colab

---

## Repository Structure

```
Lab2/
│
├── Lab2.ipynb
├── Report.pdf
├── README.md
└── images/
    ├── sample_images.png
    ├── class_distribution.png
    ├── training_accuracy.png
    ├── validation_accuracy.png
    ├── training_loss.png
    ├── validation_loss.png
    ├── confusion_matrix.png
    ├── comparison_table.png
    └── XOR_Gate.png
```

---

## Learning Outcomes

- Understood the architecture of Multi-Layer Perceptrons.
- Learned image preprocessing techniques.
- Built an MLP using TensorFlow/Keras.
- Evaluated multi-class classification models.
- Performed automated hyperparameter optimization using RandomizedSearchCV.
- Compared baseline and optimized models.
- Demonstrated why a Single Layer Perceptron cannot solve the XOR problem.

---