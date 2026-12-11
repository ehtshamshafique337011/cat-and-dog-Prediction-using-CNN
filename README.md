# CNN-Based Cat and Dog Image Classification

## Project Overview

This project implements a Convolutional Neural Network (CNN) using Deep Learning to classify images into two categories: Cats and Dogs.

The model learns image features such as shapes, patterns, textures, and other visual characteristics to distinguish between cat and dog images.

## Objectives

- Build a CNN model for image classification.
- Load and preprocess the image dataset.
- Train a deep learning model.
- Evaluate training and validation accuracy.
- Visualize model performance.
- Predict whether an uploaded image contains a Cat or a Dog.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Jupyter Notebook

## Deep Learning Architecture

The CNN model uses the following layers:

1. Convolutional Layer
2. ReLU Activation
3. Max Pooling Layer
4. Convolutional Layer
5. Max Pooling Layer
6. Flatten Layer
7. Dense Layer
8. Output Layer with Sigmoid Activation

## Dataset

The dataset contains two image categories:

- Cat Images
- Dog Images

Images are resized and normalized before being provided to the CNN model.

## Project Structure

```text
cnn-cat-dog-classification/
│
├── dataset/
│   ├── cats/
│   └── dogs/
│
├── notebooks/
│   └── cnn_cat_dog.ipynb
│
├── models/
│   └── cat_dog_model.keras
│
├── predictions/
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

## How to Run

1. Open the project folder.
2. Start Jupyter Notebook.
3. Open `cnn_cat_dog.ipynb`.
4. Run all cells.
5. Train the CNN model.
6. Test predictions using cat and dog images.

## Model Evaluation

The model performance can be evaluated using:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss
- Prediction Results

## Prediction

The trained CNN model predicts whether an input image belongs to:

- Cat
- Dog

## Future Improvements

- Improve model accuracy.
- Apply data augmentation.
- Use Transfer Learning (MobileNetV2).
- Develop a web-based prediction application.
- Deploy the model online.

## Author

Muhammad Ehtsham

## License

MIT License
