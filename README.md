# USD Bill Classification using Convolutional Neural Networks

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/usamabinqasimdata-ops/USD_Bill_calacification/blob/main/USD_Bill_calacification.ipynb)

## 📄 Table of Contents
1. [Project Overview](#1-project-overview)
2. [Features](#2-features)
3. [Installation and Setup](#3-installation-and-setup)
4. [Usage](#4-usage)
5. [Dataset](#5-dataset)
6. [Model Architecture](#6-model-architecture)
7. [License](#7-license)
8. [Contact](#8-contact)

---

## 1. Project Overview

The goal of this project is to create a deep learning model that can accurately identify the denomination of US dollar bills from images. This is achieved by training a Convolutional Neural Network (CNN) on a dataset of dollar bill images.

This repository contains a complete workflow, from data loading and preparation to model definition, training, and visualization of predictions, all implemented within a single Jupyter Notebook.

## 2. Features

*   **Image Classification:** Classifies images of US dollar bills into their respective denominations.
*   **CNN Implementation:** Utilizes a custom-built Convolutional Neural Network (CNN) with TensorFlow/Keras.
*   **Data Handling:** Includes code for downloading the dataset from KaggleHub and performing an 85/15 train-test split.
*   **Image Augmentation:** Employs Keras `ImageDataGenerator` for on-the-fly data augmentation to improve model robustness.

## 3. Installation and Setup

### Prerequisites
*   Python 3.x
*   A machine with a GPU is recommended for faster training.

### Local Setup
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/usamabinqasimdata-ops/USD_Bill_calacification.git
    cd USD_Bill_calacification
    ```
2.  **Install dependencies:**
    The required libraries are listed in `requirements.txt`.
    ```bash
    pip install -r requirements.txt
    ```

## 4. Usage

The entire project workflow is contained in the `USD_Bill_calacification.ipynb` Jupyter Notebook.

### Running the Notebook
1.  Start a Jupyter environment:
    ```bash
    jupyter notebook
    ```
2.  Open `USD_Bill_calacification.ipynb` and run the cells sequentially.

Alternatively, you can use the **"Open In Colab"** badge at the top of this README to run the notebook directly in Google Colab, which provides a free GPU environment.

## 5. Dataset

The project uses the **USD Bill Classification Dataset** available on KaggleHub. The notebook automatically handles the download and extraction of the data.

*   **Source:** `aishwaryatechie/usd-bill-classification-dataset`
*   **Data Split:** The notebook splits the data into 85% for training and 15% for testing.

## 6. Model Architecture

The model is a sequential Convolutional Neural Network (CNN) defined using the Keras API. It consists of several convolutional and pooling layers followed by dense layers for classification.

*   **Framework:** TensorFlow 2.x / Keras
*   **Input Shape:** Images are resized and processed to a consistent input shape.
*   **Output:** A dense layer with a softmax activation function for multi-class classification (one output for each bill denomination).

## 7. License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

## 8. Contact

For any questions or suggestions, please contact the repository owner.
