# Image Classification with MNIST

This repository contains a Jupyter Notebook that demonstrates how to build and train a neural network for image classification on the famous **MNIST dataset** (handwritten digit recognition). The project serves as a beginner-friendly introduction to deep learning using Python and PyTorch.

---

## 📁 Project Structure

```
Image-Classification-with-MNIST/
├── image-classification.ipynb   # Main Jupyter Notebook with all code and explanations
└── README.md                    # This file
```

---

## 🧠 Overview

The notebook walks you through the complete machine learning pipeline:

1. **Data Loading** --> Import the MNIST dataset directly from `tensorflow.keras.datasets`.
2. **Data Preprocessing** --> Normalize pixel values, reshape images, and one-hot encode labels.
3. **Model Architecture** --> Build a simple feedforward neural network (or optionally a CNN) using PyTorch.
4. **Training** --> Train the model on the training set with a chosen optimizer and loss function.
5. **Evaluation** --> Evaluate performance on the test set, visualize loss/accuracy curves, and display predictions on sample images.
6. **Saving & Loading** --> (Optional) Save the trained model for later use.

The notebook is fully commented and can be easily adapted for other image classification tasks.

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Python 3.11+
- Jupyter Notebook / JupyterLab
- TensorFlow 2.x
- NumPy
- Matplotlib

You can install the required packages using pip:

```bash
pip install torch torchvision numpy matplotlib jupyter
```

### Running the Notebook

1. Clone this repository:

   ```bash
   git clone https://github.com/TensorEx/Image-Classification-with-MNIST.git
   cd Image-Classification-with-MNIST
   ```

2. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

3. Open `image-classification.ipynb` and run the cells sequentially.

Alternatively, you can run the notebook directly in **Google Colab** by clicking the badge below:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TensorEx/Image-Classification-with-MNIST/blob/main/image-classification.ipynb)

---

## 📊 Results

The model typically achieves **>98% accuracy** on the MNIST test set with a simple neural network architecture. A convolutional neural network (CNN) variant can push this to **>99%**. The notebook includes visualizations of training progress and sample predictions.
