# Convolutional Denoising Autoencoder

A deep learning coursework project implementing a convolutional autoencoder
for image reconstruction and denoising using the CIFAR-10 dataset.

## Overview

The notebook explores convolutional autoencoders for:

- Image reconstruction
- Image denoising
- Feature encoding and decoding
- Visual comparison of noisy, reconstructed, and denoised images

Gaussian noise is added to CIFAR-10 images, and a convolutional autoencoder
is trained to reconstruct the original images.

## Model

The project uses convolutional encoder-decoder architectures built with
Keras/TensorFlow, including:

- Convolutional layers
- Max pooling
- Up-sampling
- ReLU activations
- Sigmoid output
- Binary cross-entropy loss

## Dataset

The project uses the **CIFAR-10** dataset, loaded directly through Keras.
The dataset is not included in the repository because it can be downloaded
automatically when the notebook is executed.

## Technologies

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Jupyter Notebook

## Results

The notebook compares original, reconstructed, noisy, and denoised CIFAR-10
images and tracks training and validation loss during autoencoder training.

## Repository Contents

- `*.ipynb` — notebook containing the complete implementation, training,
  evaluation, and visualizations

## Context

This project was completed as part of university deep learning coursework
and demonstrates fundamental convolutional autoencoder and image denoising
techniques.

## Author

Satar Shamsi — [LinkedIn](https://linkedin.com/in/satar-shamsi/) ·
[GitHub](https://github.com/satar-shams)
