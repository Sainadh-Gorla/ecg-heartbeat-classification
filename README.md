# ECG Heartbeat Classification using 1D CNN

## Overview
A deep learning model to classify ECG heartbeat signals into 5 categories using a 1D Convolutional Neural Network built in Python and TensorFlow/Keras.

## Results
| Metric | Score |
|--------|-------|
| Test Accuracy | 98.70% |
| Normal Precision | 99% |
| Ventricular Precision | 97% |
| Total Test Samples | 21,892 |
| Total Train Samples | 87,554 |

## Classes
- Class 0: Normal heartbeat
- Class 1: Supraventricular ectopy
- Class 2: Ventricular ectopy
- Class 3: Fusion beat
- Class 4: Unknown/Paced beat

## Model Architecture
- 3 x Conv1D layers (32, 64, 128 filters)
- BatchNormalization after each Conv layer
- MaxPooling and Dropout for regularization
- Dense layers for final classification

## Tech Stack
- Python
- TensorFlow / Keras
- Scikit-learn
- NumPy / Pandas
- Matplotlib / Seaborn

## Dataset
MIT-BIH Arrhythmia Database
- 87,554 training samples
- 21,892 test samples
- 187 time steps per signal

## Author
Sainadh Gorla
- Email: sainadhgorla06@gmail.com
- MS Information Systems, University of Memphis
