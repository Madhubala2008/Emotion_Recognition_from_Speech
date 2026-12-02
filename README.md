# 🎙️ Emotion Recognition from Speech using MFCC and CNN

## 📌 Project Overview

Emotion Recognition from Speech is a Machine Learning project that identifies human emotions from speech audio recordings.

This project uses **MFCC (Mel-Frequency Cepstral Coefficients)** for audio feature extraction and a **1D CNN (Convolutional Neural Network)** model for emotion classification.

The model analyzes speech signals and predicts the emotional state expressed in the audio.

## 🎯 Objectives

- Identify human emotions from speech recordings.
- Extract meaningful audio features using MFCC.
- Train a CNN model for emotion classification.
- Evaluate model performance.
- Understand speech processing using Machine Learning.

## 🛠️ Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Librosa
- Matplotlib
- TensorFlow / Keras
- Scikit-learn

## 📂 Dataset

**RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song)**

The dataset contains audio recordings representing different emotional expressions.

Emotions include:
- Neutral
- Calm
- Happy
- Sad
- Angry
- Fearful
- Disgust
- Surprised

## ⚙️ Methodology

### 1. Data Collection
Collected speech audio recordings from the RAVDESS dataset.

### 2. Audio Preprocessing
Loaded audio files and prepared them for feature extraction.

### 3. MFCC Feature Extraction
Used Librosa to extract Mel-Frequency Cepstral Coefficients from speech recordings.

### 4. Model Building
Built a 1D Convolutional Neural Network (CNN) to learn patterns from extracted audio features.

### 5. Model Training
Trained the CNN model using the extracted MFCC features and emotion labels.

### 6. Model Evaluation
Evaluated the model using suitable classification performance metrics.

### 7. Emotion Prediction
Used the trained model to predict
