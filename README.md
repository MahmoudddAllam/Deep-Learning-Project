# Deep-Learning-Project
# Emotion Detection Project

## Project Overview
This project is a Deep Learning based Emotion Detection System that classifies human facial expressions into different emotions such as Angry, Happy, Neutral, and Sad.

The system uses a Convolutional Neural Network (CNN) trained on facial images. Face detection is applied before classification to ensure that the model focuses only on the facial region.

---
---

## Team Members and Responsibilities

This project was developed as a team project. Each member was responsible for specific tasks to ensure successful completion of the system.

- **Mahmoud Wael Allam**
  - Project concept and overall idea development
  - Project briefing and system overview
  - Design and implementation of the Graphical User Interface (GUI) using Streamlit
  - Integration of all system components
  - Running live demonstrations and explaining project workflow during presentation

- **Marwan Amin Awdallah**
  - Implementation of the core project code
  - Image handling and preprocessing pipeline
  - Face detection and face cropping using OpenCV and Haar Cascade
  - Preparing images for the deep learning pipeline

- **Zyad Waled Marzouk**
  - Dataset preparation and organization
  - Data preprocessing techniques
  - Data augmentation to improve model generalization
  - Ensuring dataset compatibility with the training pipeline

- **Mazen Hamed Elsayed**
  - Design and implementation of the CNN model architecture
  - Selection of layers, activations, and regularization techniques
  - Optimizing model structure for emotion classification

- **Hazem Wagdy Abdelhamed**
  - Model training process
  - Loss function selection and optimizer configuration
  - Handling class imbalance using class weights
  - Monitoring training performance

- **Mostafa Hossam Mounir**
  - Model loading and inference pipeline
  - Preparing the trained model for testing and deployment
  - Ensuring correct prediction flow during runtime

---


# Dataset
The dataset consists of facial images organized into folders, where each folder represents one emotion class.  
Images are processed after detecting the face using Haar Cascade.

---

# Feature Engineering
Instead of traditional manual feature extraction, this project relies on automatic feature learning using CNNs.

Key feature engineering steps:
- Face detection and cropping
- Converting images to grayscale
- Resizing images to a fixed size (96x96)
- Normalizing pixel values
- Data augmentation (rotation, flipping, brightness adjustment)

---

# Model Architecture
The model is a custom CNN consisting of:
- Convolutional layers for feature extraction
- ReLU activation functions
- MaxPooling layers
- Fully connected layers for classification
- Dropout for regularization

---

# Model Training
The model is trained using:
- CrossEntropyLoss with class weighting to handle class imbalance
- Adam optimizer
- Batch training using DataLoader

The trained model is saved for later inference.

---

# Model Testing
During testing:
- An uploaded image is processed
- The face is detected and cropped
- The image is transformed and passed to the trained model
- Softmax is used to calculate prediction probabilities

A confidence threshold is applied to determine prediction reliability.

---

# Graphical User Interface (GUI)
The project includes a user-friendly GUI built using Streamlit.

GUI Features:
- Upload facial images
- Automatic face detection
- Emotion prediction display
- Confidence score visualization
- Adjustable confidence threshold
- Option to show or hide confidence level

---

# Technologies Used
- Python
- PyTorch
- OpenCV
- Streamlit
- NumPy
- PIL

---

# How to Run the Project
2. Run the application:
   streamlit run M.py

---

# Conclusion
This project demonstrates how deep learning can be applied to real-world emotion recognition tasks.  
It integrates data preprocessing, feature learning, model training, testing, and a graphical interface in a complete end-to-end system.

---

## Limitations
- Performance depends on image quality and lighting conditions
- Face detection may fail for side faces or low-resolution images
- Emotion prediction confidence may decrease for unclear expressions

---

# Future Work
- Improve accuracy using larger and more balanced datasets
- Apply deep architectures such as ResNet or MobileNet
- Extend the system to real-time video emotion detection

- ---

## Application Screenshots

Below are some screenshots demonstrating the system during runtime:

- Main interface of the Emotion Detection system
- Uploaded image with detected face
- Emotion prediction result with confidence score

<img width="1835" height="776" alt="9" src="https://github.com/user-attachments/assets/5f413434-7565-4d86-b02c-95340f15cd07" />
<img width="1806" height="765" alt="8" src="https://github.com/user-attachments/assets/149f9017-c0b0-4838-9c47-931efc9bcb7e" />
<img width="1853" height="847" alt="7" src="https://github.com/user-attachments/assets/951efb71-e01b-4ff8-8c56-cff6899cb2e3" />
<img width="1825" height="851" alt="6" src="https://github.com/user-attachments/assets/4b53b3a3-b0d5-454a-b418-cef588672812" />
<img width="1837" height="817" alt="5" src="https://github.com/user-attachments/assets/72c61b20-7f36-49b2-8350-7001c2ab5581" />
<img width="1857" height="841" alt="4" src="https://github.com/user-attachments/assets/a8c51391-0b77-409e-aac3-e5347b25a926" />
<img width="1881" height="837" alt="3" src="https://github.com/user-attachments/assets/71e5e7f3-0f9c-42ba-a55c-f009c824fa08" />
<img width="1847" height="836" alt="2" src="https://github.com/user-attachments/assets/8d2e9632-09c4-4ef3-93e4-73b9073c094d" />
<img width="1912" height="853" alt="1" src="https://github.com/user-attachments/assets/006ebb2c-7af7-4228-a357-5bab8edd4af0" />

