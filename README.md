Multilevel Classification Model

A Deep Learning-based Image Classification System using Convolutional Neural Networks (CNN) and TensorFlow/Keras.

Overview

The Multilevel Classification Model is an image classification project that uses a Convolutional Neural Network (CNN) to identify and classify animal images into multiple categories.

The project implements an end-to-end deep learning workflow, including image preprocessing, data augmentation, dataset preparation, CNN model development, model training, and prediction on unseen images.

The primary objective is to develop an image classification model capable of automatically recognizing animal categories from input images.

Features
Image Preprocessing: Resizing images to 128 × 128 pixels and normalizing pixel values.
Data Augmentation: Generates additional training images using image transformations to increase dataset diversity.
Dataset Preparation: Organizes images into labeled categories and prepares data for model training.
CNN Architecture: Implements convolutional and pooling layers for automatic feature extraction.
Model Training: Trains the CNN using TensorFlow and Keras.
Model Evaluation: Uses training, validation, and testing datasets to assess model performance.
Image Prediction: Classifies new images and displays predicted categories with their corresponding probabilities.
Technologies Used
Technology	Purpose
Python	Core programming language
TensorFlow	Deep learning framework
Keras	CNN model development
OpenCV	Image loading and preprocessing
NumPy	Numerical computation
Matplotlib	Data visualization
Scikit-learn	Dataset splitting and preparation
Jupyter Notebook	Model development and experimentation
Git & GitHub	Version control and project management
Project Structure
text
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
├── model_trained_data.h5       # Saved trained CNN model
│
├── image_augmentation.ipynb    # Image augmentation
├── data_preprocessing.ipynb    # Image preprocessing
├── model_training.ipynb        # CNN model training
├── prediction.ipynb            # Image classification
│
├── requirements.txt            # Project dependencies
├── .gitignore
└── README.md


Note: The directory and notebook names above are illustrative. Adjust them to match the actual files in the repository.

Dataset Preparation

The dataset is organized into separate folders based on their corresponding class labels.

The preprocessing pipeline includes:

Loading images from the original dataset.
Organizing images into their respective class directories.
Converting unsupported image formats when necessary.
Resizing images to 128 × 128 pixels.
Applying pixel normalization.
Generating additional training images through data augmentation.
Data Augmentation

The ImageDataGenerator class from Keras is used to generate augmented images.

The augmentation techniques include:

Height shifting.
Width shifting.
Image rescaling.
Nearest-neighbor filling for newly exposed image regions.

These transformations help increase training data diversity.

CNN Architecture

The project uses a Sequential Convolutional Neural Network architecture.

Model Layers
Layer	Configuration	Purpose
Conv2D	32 filters, 3 × 3	Initial feature extraction
MaxPooling2D	2 × 2	Spatial dimension reduction
Conv2D	64 filters, 3 × 3	Deeper feature extraction
MaxPooling2D	2 × 2	Feature map reduction
Dropout	0.25	Regularization
Flatten	—	Feature vector conversion
Dense	128 neurons	Feature learning
Dropout	0.5	Reduce overfitting
Output Dense	Softmax	Multiclass classification
Model Configuration
Optimizer: Adam
Loss Function: Sparse Categorical Crossentropy
Evaluation Metric: Accuracy
Epochs: 20
Batch Size: 32
Input Image Size: 128 × 128 × 3

The Softmax activation function produces class probabilities for multiclass classification.

Model Training

The dataset is divided into three subsets:

Dataset	Percentage
Training	64%
Validation	16%
Testing	20%

The training dataset is used to optimize model weights, while the validation dataset monitors model performance during training.

The testing dataset is reserved for evaluating the trained model on unseen data.

Important: For reliable evaluation, the original images should be split before augmentation. Augmentation should be applied only to the training subset to prevent data leakage.

Image Prediction

The trained CNN model can classify new images using the prediction pipeline.

The prediction process includes:

Loading the saved CNN model.
Reading an input image.
Resizing the image to 128 × 128 pixels.
Normalizing pixel values.
Passing the image into the trained model.
Identifying the class with the highest predicted probability.
Displaying the predicted category and probability.

The model uses Softmax probabilities to determine the most likely class.

Installation and Setup
1. Clone the Repository
bash
git clone https://github.com/rahat-codes/Multilevel-Classification-Model.git

2. Navigate to the Project Directory
bash
cd Multilevel-Classification-Model

3. Create a Virtual Environment (Optional)
bash
python -m venv venv


Activate the environment on Windows:

bash
venv\Scripts\activate

4. Install Dependencies
bash
pip install -r requirements.txt

5. Run the Project

Open Jupyter Notebook:

bash
jupyter notebook


Run the notebooks in the following order:

Image augmentation
Data preprocessing
CNN model training
Image prediction

Note: The original dataset and trained model may need to be downloaded or prepared separately if they are not included in the repository.

Requirements

Example dependencies:

text
tensorflow
numpy
opencv-python
matplotlib
scikit-learn
pillow
pillow-avif-plugin
jupyter

Future Improvements

Potential improvements to the project include:

Increasing the size and diversity of the original dataset.
Experimenting with deeper CNN architectures.
Implementing transfer learning using pretrained models such as MobileNetV2, ResNet50, or EfficientNet.
Applying more advanced data augmentation techniques.
Implementing early stopping and learning rate scheduling.
Evaluating performance using confusion matrices, precision, recall, and F1-score.
Developing a web-based interface for real-time image classification.
Author

Rahat Codes

GitHub: @rahat-codes

License

This project is intended for educational and research purposes. Add an appropriate open-source license if you intend to distribute or reuse the project publicly.

If you find this project useful, consider giving the repository a star!
