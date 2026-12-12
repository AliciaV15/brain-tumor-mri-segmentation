# 🧠 Brain Tumor MRI Segmentation

<p align="center">
  <strong>Deep Learning | Medical Image Segmentation | Computer Vision</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras" />
  <img src="https://img.shields.io/badge/BraTS_2020-Dataset-blue?style=for-the-badge" alt="BraTS 2020" />
</p>

---

## 📌 About the Project

A deep learning project focused on **automated brain tumor segmentation from MRI scans** using convolutional neural networks.

The project explores U-Net-based architectures and implements a **Residual U-Net (ResU-Net)** model to identify and segment different tumor regions.

## 🔬 Methodology

- **Dataset:** BraTS 2020.
- **MRI Modalities:** FLAIR and T1ce.
- **Preprocessing:** Image normalization, resizing to `128 × 128` pixels, and mask encoding.
- **Architecture:** ResU-Net with residual connections, batch normalization, and dropout.
- **Segmentation:** Four classes — background, necrotic/non-enhancing tumor core, edema, and enhancing tumor.

## 📊 Evaluation Metrics

The model is evaluated using:

- Dice Coefficient
- Mean Intersection over Union (Mean IoU)
- Accuracy
- Precision
- Sensitivity
- Specificity

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Image Processing | OpenCV, NiBabel |
| Data & Visualization | NumPy, Matplotlib |
| Experiment Tracking | Weights & Biases |

---

## ⚠️ Disclaimer

This project was developed for academic and research purposes only. It is not intended for clinical diagnosis or medical decision-making.
