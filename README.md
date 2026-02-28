<div align="center">

# 🧠 Brain Tumor Image Classification

[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?logo=tensorflow)](https://www.tensorflow.org/)
[![Keras](https://img.shields.io/badge/Keras-API-D00000?logo=keras)](https://keras.io/)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**A high-performance Deep Learning computer vision pipeline using a custom Convolutional Neural Network (CNN) to achieve over 96% test accuracy in classifying brain MRI scans into four distinct categories.**

</div>

---

## 📑 Table of Contents
- [About the Project](#-about-the-project)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Deep Learning Architecture](#-deep-learning-architecture)
- [Results & Performance](#-results--performance)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [License](#-license)
- [Contact](#-contact)

---

## 📖 About the Project

This repository contains a robust Deep Learning workflow designed to perform multiclass image classification on brain MRI datasets. The model is engineered to accurately differentiate between four diagnostic categories:

1. `glioma`
2. `meningioma`
3. `notumor` (Healthy/Normal)
4. `pituitary`

By leveraging a custom Convolutional Neural Network architecture built with TensorFlow and Keras, alongside real-time data augmentation, the system is designed to provide highly reliable, automated diagnostic assistance. The entire experimentation, training, and evaluation lifecycle is encapsulated within the `brain_cancer.ipynb` notebook.

---

## ✨ Key Features

- **Automated Data Pipeline**: Seamlessly loads image data from structured directories, automatically resizing them to `150x150` specifications.
- **Strategic Preprocessing**: Employs grayscale conversion to strip irrelevant color anomalies and emphasizes crucial structural/textural features over raw RGB pixels. Reduces computational overhead significantly.
- **Robust Data Augmentation**: Integrates built-in Keras augmentation layers (RandomFlip, RandomRotation, RandomZoom, RandomContrast) directly into the model architecture to dynamically generate synthetic variations and heavily combat test-time overfitting.
- **Checkpoint Optimization**: Implements the `ModelCheckpoint` callback monitoring `val_accuracy`, ensuring the absolute best iteration of the model weights is preserved to disk as `best_model.h5`.

---

## 🛠️ Tech Stack

- **Deep Learning Framework**: `TensorFlow`, `tf.keras`
- **Data Manipulation & Processing**: `numpy`
- **Visualization**: `matplotlib`

---

## 🧠 Deep Learning Architecture

The custom CNN utilizes a modular feed-forward hierarchy optimized for spatial feature extraction:

1. **Input Generation**: `150x150x1` (Grayscale normalized representation).
2. **Augmentation Block**: Sequential random spatial transformations.
3. **Convolutional Extractors**: 
   - A `Conv2D(32)` layer utilizing `ReLU` activation.
   - Spatial down-sampling via `MaxPooling2D(2,2)`.
4. **Dense Classifiers**:
   - `Flatten` function to bridge spatial maps to vector arrays.
   - Fully connected `Dense` logic layers.
5. **Output Mechanism**: A 4-node dense head utilizing probabilistic activations scaled via Categorical Cross-Entropy, converting deep logits into definitive class predictions.

*(Note: The model is continuously trained over 40 distinct epochs utilizing a strict 80/20 train/validation split mechanism.)*

---

## 📈 Results & Performance

Following the 40-epoch training regimen, the optimal weights (`best_model.h5` & final `genia.h5`) yielded extraordinary generalization on a completely blind holdout test set containing 1,311 diverse scan images:

**Primary Evaluative Metrics:**
- **Test Accuracy**: `~96.41%`
- **Test Set Loss**: `0.4076`

**Per-Class Performance (F1-Score):**
- **Glioma**: `0.96` (Unprecedented sensitivity marking 0.95 recall)
- **Meningioma**: `0.93`
- **No Tumor**: `0.98` (Absolute 1.00 recall rate for healthy scans)
- **Pituitary**: `0.98` (Absolute 1.00 recall rate)

> **Conclusion**: The network exhibits phenomenal discriminatory power, achieving near-perfect isolation of non-tumor and pituitary scans while maintaining highly rigid classification capacities for notoriously challenging glioma variants.

---

## 🚀 Getting Started

### Prerequisites

We recommend utilizing an isolated virtual testing environment:
```bash
git clone https://github.com/omarAbdelaal1/Brain-Tumor-Classification-CNN
cd Brain-Tumor-Classification-CNN
pip install tensorflow numpy matplotlib
```

### Running the Pipeline

1. **Dataset Positioning**: Ensure the directories (`Training/` and `Testing/`) reside at the script-aligned path relative to the notebook (`C:\sharing1\ML4\edu\DL\Brain Cancer\...`).
2. **Boot Mechanism**: 
   ```bash
   jupyter notebook
   ```
3. **Execution Execution**: Navigate to `brain_cancer.ipynb` and execute sequential cells.
4. **Warning Check**: Model storage commands map directly to HDF5 representations (`.h5`); ensure write capabilities exist in the executing directory.

---

## 📂 Project Structure

```text
├── brain_cancer.ipynb    # Primary architectural & testing notebook 
├── README.md             # Ecosystem documentation logic
├── best_model.h5         # Checkpoint of maximum validation accuracy network state 
├── genia.h5              # Absolute final 40-epoch state export
└── Brain Cancer/         # Root local unversioned dataset container
    ├── Training/         # Multi-class subdirectories for fitting procedure
    └── Testing/          # Hold-out diagnostic arrays
```

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 📬 Contact

**Omar Abdelaal** - [oabdelall2004@gmail.com](mailto:oabdelall2004@gmail.com)

Project Link: [https://github.com/omarAbdelaal1/Brain-Tumor-Classification-CNN](https://github.com/omarAbdelaal1/Brain-Tumor-Classification-CNN)
