# brain-tumor-classification-project
Brain Tumor Detection Using Deep Learning MRI Images Detection Using Computer Vision and VGG16

# 🧠 Brain Tumor Detection Using Deep Learning on MRI Images

A Deep Learning based Brain Tumor Detection system that analyzes MRI images and classifies brain tumors using Convolutional Neural Networks (CNN) and transfer learning techniques. This project aims to assist in early diagnosis and improve the efficiency of medical image analysis.

---

## 📌 Project Overview

Brain tumors can be life-threatening if not diagnosed at an early stage. Manual MRI analysis is time-consuming and may vary depending on expertise. This project uses Deep Learning techniques to automatically detect and classify tumors from MRI scans.

The model processes MRI images, extracts important features, and predicts tumor classes with high accuracy.

---

## 🚀 Features

- MRI image preprocessing and enhancement
- Data augmentation for improved model performance
- Deep Learning based tumor classification
- Transfer Learning using pre-trained architectures
- Training and testing on MRI datasets
- Visualization of results and predictions
- Performance evaluation using metrics

---

## 🛠 Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-Learn
- PIL (Python Imaging Library)
- Google Colab
- Jupyter Notebook

---

## 📂 Dataset Structure

Dataset folder structure:

```text
MRI Images/
│
├── Training/
│   ├── Glioma/
│   ├── Meningioma/
│   ├── Pituitary/
│   └── No Tumor/
│
└── Testing/
    ├── Glioma/
    ├── Meningioma/
    ├── Pituitary/
    └── No Tumor/
