
# Multilevel Classification Model

A Deep Learning-based Image Classification System using Convolutional Neural Networks (CNN), TensorFlow, and Keras.

## Overview

The **Multilevel Classification Model** is a deep learning project designed to classify animal images into multiple categories using a Convolutional Neural Network (CNN).

The project implements a complete image classification pipeline, including image preprocessing, data augmentation, dataset preparation, CNN model development, model training, and prediction on unseen images.

The main objective is to build an automated image classification system that can recognize different animal categories from input images.

## Features

- Image preprocessing and resizing (128 × 128 pixels).
- Image normalization for efficient model training.
- Data augmentation using Keras ImageDataGenerator.
- Automated feature extraction using CNN layers.
- Multiclass classification using Softmax activation.
- Model training and validation using TensorFlow/Keras.
- Image prediction with class probabilities.
- Visualization of prediction results.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| TensorFlow | Deep learning framework |
| Keras | CNN model development |
| OpenCV | Image processing |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Scikit-learn | Dataset splitting |
| Jupyter Notebook | Development environment |
| Git & GitHub | Version control |

## Project Structure

```text
Multilevel-Classification-Model/
│
├── origin/                     # Original image dataset
│   ├── 0/
│   ├── 1/
│   └── 2/
│
├── aug/                        # Augmented image dataset
│   ├── 0/
│   ├── 1/
│   └── 2/
│
├── predict/                    # Images for prediction
│
├── model_trained_data.h5       # Trained CNN model
│
├── image_augmentation.ipynb    # Image augmentation
├── data_preprocessing.ipynb    # Data preprocessing
├── model_training.ipynb        # CNN model training
├── prediction.ipynb            # Image prediction
│
├── requirements.txt
├── .gitignore
└── README.md
```

*Note: Update the filenames and folder structure according to the actual repository contents.*

## Dataset Preparation

The dataset is organized into separate directories according to their class labels.

The preprocessing pipeline consists of:

1. Loading images from the original dataset.
2. Organizing images into their respective class folders.
3. Converting image formats when necessary.
4. Resizing images to 128 × 128 pixels.
5. Normalizing pixel values between 0 and 1.
6. Applying data augmentation to increase training data diversity.

### Data Augmentation

Keras ImageDataGenerator is used to generate additional training images.

The augmentation techniques include:

- Height shifting.
- Width shifting.
- Image rescaling.
- Nearest-neighbor filling.

These transformations help increase the diversity of the training dataset.

## CNN Architecture

The project uses a Sequential Convolutional Neural Network.

### Model Architecture

| Layer | Configuration |
|---|---|
| Conv2D | 32 filters, 3 × 3, ReLU |
| MaxPooling2D | 2 × 2 |
| Conv2D | 64 filters, 3 × 3, ReLU |
| MaxPooling2D | 2 × 2 |
| Dropout | 0.25 |
| Flatten | Feature vector conversion |
| Dense | 128 neurons, ReLU |
| Dropout | 0.5 |
| Output Layer | Softmax activation |

### Model Configuration

- **Optimizer:** Adam
- **Loss Function:** Sparse Categorical Crossentropy
- **Evaluation Metric:** Accuracy
- **Epochs:** 20
- **Batch Size:** 32
- **Input Image Size:** 128 × 128 × 3
- **Output:** Multiclass classification

## Model Training

The dataset is divided into three subsets:

| Dataset | Percentage |
|---|---:|
| Training | 64% |
| Validation | 16% |
| Testing | 20% |

The training dataset is used to train the CNN model.

The validation dataset is used to monitor model performance during training.

The testing dataset is reserved for evaluating the final model on unseen images.

**Note:** For reliable evaluation, split the original images before augmentation and apply augmentation only to the training set. This prevents data leakage between training and testing datasets.

## Image Prediction

The trained CNN model is used to classify new images.

The prediction pipeline includes:

1. Loading the saved CNN model.
2. Reading an input image using OpenCV.
3. Resizing the image to 128 × 128 pixels.
4. Normalizing pixel values.
5. Passing the processed image into the CNN.
6. Identifying the class with the highest probability.
7. Displaying the predicted category and probability.

The Softmax activation function generates class probabilities for multiclass classification.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/rahat-codes/Multilevel-Classification-Model.git
```

### 2. Navigate to the Project Directory

```bash
cd Multilevel-Classification-Model
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Run the notebooks in the following order:

1. Image Augmentation
2. Data Preprocessing
3. CNN Model Training
4. Image Prediction

## Requirements

The project uses the following Python libraries:

```text
tensorflow
numpy
opencv-python
matplotlib
scikit-learn
pillow
pillow-avif-plugin
jupyter
```

## Future Improvements

- Increase the size and diversity of the dataset.
- Experiment with deeper CNN architectures.
- Implement transfer learning using MobileNetV2, ResNet50, or EfficientNet.
- Apply advanced data augmentation techniques.
- Implement early stopping and learning rate scheduling.
- Evaluate performance using confusion matrices, precision, recall, and F1-score.
- Develop a web-based interface for image classification.
- Explore real-time image classification.

## Author

**Rahat Codes**

GitHub: https://github.com/rahat-codes

## License

This project is developed for educational and research purposes.

An appropriate open-source license can be added for public distribution and reuse.

---

If you find this project useful, consider giving the repository a star!
