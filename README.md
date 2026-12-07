# Cat vs Dog Image Classification using SVM

## Overview

This project explores image classification using a traditional Machine Learning algorithm, Support Vector Machine (SVM), to distinguish between images of cats and dogs.

The project focuses on understanding how image data can be loaded, preprocessed, converted into numerical features and used to train a classification model.

## Dataset

The Cat vs Dog image classification dataset is available on Google Drive.

**Dataset Link:**
https://drive.google.com/drive/folders/1JJakDQcfg149U8xabae4Ongl_vPP-TmH?usp=sharing

## Project Workflow

1. **Image Loading**
   - Loaded cat and dog images from separate folders.
   - Used `os` and `skimage` for image handling.

2. **Image Preprocessing**
   - Resized images to 150 × 150 pixels.
   - Flattened image arrays into one-dimensional feature vectors.
   - Converted the processed data into NumPy arrays and a Pandas DataFrame.

3. **Data Preparation**
   - Separated input features and target labels.
   - Split the dataset into training and testing sets using `train_test_split`.

4. **Model Development**
   - Implemented Support Vector Machine (SVM) using Scikit-learn.
   - Trained the model to classify cat and dog images.

5. **Model Evaluation**
   - Evaluated predictions using:
     - Accuracy Score
     - Confusion Matrix
     - Classification Report
   - Tested predictions on individual cat and dog images.

## Model Performance

- Algorithm: Support Vector Machine (SVM)
- Test Accuracy: 38.71%

The experiment demonstrates the challenges of applying traditional machine learning algorithms to image classification using flattened pixel values.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-image
- Scikit-learn

## Key Learning Outcomes

- Image loading and preprocessing
- Image resizing and flattening
- Converting image data into numerical features
- Applying SVM for image classification
- Evaluating classification models
