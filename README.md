ASL Alphabet Recognition using CNN
📌 Project Overview

This project is a real-time American Sign Language (ASL) alphabet recognition system built using Convolutional Neural Networks (CNN) and OpenCV.

The model was trained on the ASL Alphabet Dataset to recognize hand signs representing letters in the American Sign Language alphabet.
The application can predict letters directly from a webcam in real time.

🚀 Features
Real-time ASL letter recognition
CNN-based deep learning model
Image preprocessing using OpenCV
Data augmentation for better generalization
Live webcam prediction
Accuracy and loss visualization
Precision, Recall, and F1-Score evaluation
🛠️ Technologies Used
Python
TensorFlow
OpenCV
NumPy
Matplotlib
Scikit-learn
Visual Studio Code
📂 Dataset

Dataset used: ASL Alphabet Dataset from Kaggle.

The dataset contains images representing ASL hand gestures for:

A-Z letters
Space
Delete
Nothing
🧠 Model Architecture

The CNN model consists of:

Conv2D Layer (32 filters)
MaxPooling2D
Conv2D Layer (64 filters)
MaxPooling2D
Conv2D Layer (128 filters)
MaxPooling2D
Flatten Layer
Dense Layer
Dropout Layer
Output Layer with Softmax Activation
⚙️ Data Preprocessing

The following preprocessing steps were applied:

Converting images to grayscale
Resizing images to 50×50
Normalization
Data augmentation:
Rotation
Zoom
Width & Height shifting
📊 Model Evaluation

The model was evaluated using:

Accuracy
Precision
Recall
F1-Score

Visualization included:

Training Accuracy
Validation Accuracy
Training Loss
Validation Loss
🎥 Real-Time Prediction

The trained model was integrated with OpenCV to:

Open webcam
Capture live frames
Predict ASL letters in real time
