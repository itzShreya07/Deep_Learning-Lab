# Experiment 1 - Single Layer Perceptron for Binary Classification

## Objective

Implement a Single Layer Perceptron (SLP) from scratch to understand the perceptron learning algorithm, activation functions, parameter updates, and binary classification. The experiment also compares the custom implementation with Scikit-Learn's Perceptron model using the Banknote Authentication dataset.

---

## Dataset

**Dataset:** Banknote Authentication Dataset

- Instances: 1372
- Features: 4
- Classes: 2
- Task: Binary Classification

Dataset Source:
https://archive.ics.uci.edu/dataset/267/banknote+authentication

---

## Experiment Workflow

- Dataset Loading
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Feature Normalization
- Train-Test Split
- Perceptron Implementation from Scratch
- Model Training
- Performance Evaluation
- Learning Rate Comparison
- Scikit-Learn Comparison

---

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

## Generated Visualizations

- Feature Histograms
- Correlation Heatmap
- Scatter Plot
- Box Plot
- Training Error vs Epoch
- Weight Evolution
- Bias Evolution
- Confusion Matrix
- Learning Rate Comparison

---

## Additional Task

Implemented the following logic gates using a Single Layer Perceptron:

- AND Gate
- OR Gate
- NOT Gate

The decision boundary was visualized after every weight update and saved as subplot images.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Google Colab

---

## Repository Structure

```
Lab1/
│
├── Lab1.ipynb
├── Report.pdf
├── README.md
├── dataset/
│   └── data_banknote_authentication.txt
└── images/
    ├── histogram.png
    ├── heatmap.png
    ├── scatter.png
    ├── boxplot.png
    ├── error_vs_epoch.png
    ├── confusion_matrix.png
    ├── learning_rate.png
    ├── AND_Gate.png
    ├── OR_Gate.png
    └── NOT_Gate.png
```

---

## Learning Outcomes

- Understood the working of an Artificial Neuron.
- Implemented the Perceptron Learning Algorithm from scratch.
- Learned feature normalization techniques.
- Evaluated binary classification models using standard metrics.
- Compared a custom implementation with Scikit-Learn.
- Visualized perceptron learning through decision boundary updates.

---