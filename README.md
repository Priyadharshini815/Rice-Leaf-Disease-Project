# Rice Leaf Disease Classification Using Deep Learning

## Project Overview

The Rice Leaf Disease Classification project is an Artificial Intelligence and Deep Learning-based system developed to identify and classify different types of rice leaf diseases using digital images. Rice is one of the most important food crops worldwide, but its production and quality can be affected by various plant diseases. Early identification of these diseases is essential for reducing crop damage and improving agricultural productivity.

Traditional disease identification methods generally depend on manual observation and expert knowledge. These methods can be time-consuming and may sometimes result in incorrect identification. To address this challenge, this project uses Deep Learning and Convolutional Neural Networks (CNN) to automatically recognize rice leaf diseases from images.

The project focuses on three major rice leaf disease categories: Brown Spot, Leaf Smut, and Bacterial Leaf Blight. Multiple deep learning architectures are implemented, trained, and evaluated to identify the most suitable model for accurate classification.

## Project Objectives

The primary objective of this project is to develop an automated rice leaf disease classification system using deep learning techniques. The system aims to reduce manual effort in disease identification, improve classification efficiency, and demonstrate the practical application of Artificial Intelligence in agriculture.

The project also focuses on comparing different deep learning architectures, understanding their performance, and selecting the best-performing model based on evaluation metrics.

## Dataset Description

The dataset consists of rice leaf images belonging to three disease categories: Brown Spot, Leaf Smut, and Bacterial Leaf Blight. Each category contains images representing the visual characteristics of the respective disease.

These images are used to train, validate, and test the deep learning models. The dataset is organized according to disease categories, making it suitable for supervised multi-class image classification.

Brown Spot is characterized by brown lesions appearing on the rice leaves. Leaf Smut is associated with dark spots or streak-like symptoms on the leaf surface. Bacterial Leaf Blight causes yellowing, drying, and damage to rice leaves.

## Technologies and Tools Used

Python is used as the primary programming language for developing the classification system. TensorFlow and Keras are used to build, train, and evaluate the deep learning models. NumPy and Pandas support numerical operations and dataset handling, while Matplotlib and Seaborn are used for visualization. Scikit-learn is used for model evaluation and performance measurement. Jupyter Notebook provides the development environment for implementing the complete workflow.

## Data Preprocessing and Cleaning

Data preprocessing is an important stage in preparing rice leaf images for deep learning. The dataset is examined to identify corrupted, unreadable, or invalid image files. Disease labels and image categories are verified to ensure that the dataset is properly organized.

The images are resized to the required input dimensions of the models and converted into numerical arrays. Pixel values are normalized to improve the learning process. The dataset is then prepared for training, validation, and testing.

## Exploratory Data Analysis

Exploratory Data Analysis is performed to understand the structure and distribution of the dataset. The number of images available in each disease category is examined, and sample images are visualized to understand the visual differences between the disease classes.

Image distribution graphs and sample visualizations are used to identify the characteristics of the dataset and support the preprocessing process.

## Data Augmentation

Data augmentation is applied to introduce variations into the training images and help reduce overfitting. Techniques such as rotation, horizontal flipping, zooming, width shifting, height shifting, and shearing are used where configured in the training pipeline.

These transformations help the models learn different visual patterns and improve their ability to recognize disease symptoms under varying image conditions.

## Deep Learning Model Implementation

Five different deep learning architectures are implemented and evaluated in this project.

The first model is a Custom Convolutional Neural Network, which is developed as a baseline architecture. It uses convolutional layers, activation functions, pooling layers, and dense layers to extract important image features and classify rice leaf diseases.

The second model is VGG16, a pretrained convolutional neural network that uses a sequence of convolutional layers with small filters. Transfer learning is used to apply previously learned image features to the rice leaf classification task.

The third model is ResNet50, which uses residual connections to improve the training of deeper neural networks. Its architecture helps extract complex visual features and supports image classification.

The fourth model is MobileNetV2, a lightweight deep learning architecture designed to reduce computational requirements while maintaining useful classification performance. It uses depthwise separable convolutions and inverted residual blocks.

The fifth model is EfficientNetB0, which uses a compound scaling approach to balance network depth, width, and image resolution. It provides an efficient architecture for image classification tasks.

All five models are trained and evaluated separately to compare their classification performance.

## Model Evaluation

The implemented models are evaluated using different performance metrics, including accuracy, precision, recall, F1-score, and confusion matrices.

Accuracy measures the proportion of correctly classified images. Precision measures the correctness of positive predictions, while recall measures how effectively the model identifies actual samples of each class. The F1-score combines precision and recall into a single performance measure.

Confusion matrices are generated to understand the classification results for each disease category and identify incorrect predictions.

## Model Performance Comparison

The five models are compared using their recorded validation accuracy and macro F1-score.

VGG16 achieved a validation accuracy of 83.33% and a macro F1-score of 83.12%. EfficientNetB0 achieved a validation accuracy of 83.33% and a macro F1-score of 82.22%. ResNet50 achieved a validation accuracy of 77.78% and a macro F1-score of 78.25%. MobileNetV2 achieved a validation accuracy of 77.78% and a macro F1-score of 76.80%. The Custom CNN achieved a validation accuracy of 61.11% and a macro F1-score of 61.03%.

Based on these experimental results, VGG16 achieved the highest validation macro F1-score among the five models.

## Best Model Selection – VGG16

VGG16 is selected as the final model based on its recorded experimental performance. It achieved a final test accuracy of 88.89%, macro precision of 91.67%, macro recall of 88.89%, and macro F1-score of 89.18%.

The results indicate that VGG16 performed better than the other evaluated architectures in the recorded experiment. Therefore, it is selected for the final rice leaf disease prediction process.

However, the test dataset is relatively small, so additional testing with independent rice leaf images is necessary to establish the model's reliability under real-world conditions.

## Model Visualization

Different visualizations are used to understand the training process and evaluate model performance. Training and validation accuracy graphs show how the models learn throughout training, while loss graphs help identify changes in prediction errors.

Model comparison graphs are used to compare the performance of all five architectures. Confusion matrices and classification reports provide additional information about the classification performance of individual disease categories.

These visualizations make the experimental results easier to understand and support the selection of the final model.

## Disease Prediction System

After selecting VGG16, the trained model is used for predicting the disease category of new rice leaf images. The input image is resized and preprocessed according to the model's requirements before being passed to the trained network.

The model analyzes the image features and generates a prediction corresponding to one of the three disease categories: Brown Spot, Leaf Smut, or Bacterial Leaf Blight.

This prediction functionality demonstrates how the trained deep learning model can be applied to identify rice leaf diseases from image inputs.

## Applications

The proposed system demonstrates potential applications in agricultural disease monitoring, crop health assessment, smart farming, agricultural research, and educational projects. It can serve as a foundation for developing automated image-based plant disease identification tools.

The system can also support researchers and developers interested in applying computer vision and deep learning techniques to agricultural problems.

## Advantages

The project automates the classification of rice leaf diseases using image processing and deep learning. It implements multiple architectures and compares their performance through standard evaluation metrics. The use of transfer learning allows pretrained models to be applied to the agricultural image classification task.

The project also provides visualization of model performance and a prediction mechanism for classifying new rice leaf images.

## Limitations

The current project uses a relatively small dataset, which may limit the ability of the models to generalize to different rice varieties, lighting conditions, backgrounds, and environmental situations.

The system is restricted to three disease categories and may not correctly identify diseases that are not included in the training dataset. Additional independent testing is required to evaluate its reliability in real agricultural environments.

## Future Enhancements

The project can be improved by collecting a larger and more diverse dataset containing additional rice diseases and healthy leaf images. Explainable AI techniques such as Grad-CAM can be introduced to visualize the image regions influencing model predictions.

A web-based or mobile-based application can also be developed to make the classification system easier to access. Further improvements may include cloud deployment, model optimization, real-time image processing, and evaluation using images collected directly from agricultural fields.

## Conclusion

The Rice Leaf Disease Classification project demonstrates the application of Artificial Intelligence, Computer Vision, and Deep Learning in agricultural disease identification. Five deep learning architectures, namely Custom CNN, VGG16, ResNet50, MobileNetV2, and EfficientNetB0, are implemented and evaluated to compare their performance in classifying three rice leaf disease categories.

Based on the recorded experimental results, VGG16 achieved the highest validation macro F1-score and a final test accuracy of 88.89%. Therefore, VGG16 is selected as the best-performing model in this experiment.

The project successfully demonstrates how deep learning techniques can be used to classify rice leaf diseases from images. With a larger dataset, additional disease categories, and further validation, the system can be extended into a more practical AI-based agricultural disease identification solution.
