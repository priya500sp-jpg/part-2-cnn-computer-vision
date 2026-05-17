# Part 2 - CNN Computer Vision

## Problem Statement
This project is a multi-class image classification problem using CNN.

Classes:
- dent
- normal
- scratch
- stain

## Dataset Exploration
- Number of classes: 4
- Dataset contains categorized vehicle damage images.
- Images were resized to 128x128.

## Image Preprocessing
- Image resizing
- Normalization using rescale=1./255
- Train-validation split using ImageDataGenerator

## CNN Model
The CNN model contains:
- Conv2D layers
- MaxPooling layers
- Flatten layer
- Dense layers
- Softmax output layer

## Training Results
- Validation Accuracy: 66.67%

## Evaluation
Generated:
- Accuracy/Loss curve
- Confusion matrix
- Sample predictions

## CNN Concepts

### What is convolution?
Convolution extracts important features from images such as edges and textures.

### Why is pooling used?
Pooling reduces image size and helps reduce computation.

### Why is ReLU used?
ReLU helps the model learn non-linear patterns efficiently.

### Why are CNNs better for images?
CNNs automatically learn image features and spatial relationships.

## Business Use Case
This solution can be used in automobile inspection systems to detect vehicle damages automatically.