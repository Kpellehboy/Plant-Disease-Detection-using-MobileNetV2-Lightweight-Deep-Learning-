# 🧪 Lightweight Transfer Learning for Plant Disease Classification

### Using MobileNetV2 and Image Processing

---

##  Overview

This project presents a **lightweight deep learning framework** for plant disease classification using transfer learning. The system is designed to accurately identify diseases in **tomato and potato leaves** using the PlantVillage dataset.

The approach integrates:

* Image preprocessing using **Tikhonov-based enhancement**
* Data augmentation for improved generalization
* Transfer learning with **MobileNetV2**
* Fine-tuning for optimized performance

---

##  Objective

To develop an **efficient, scalable, and lightweight classification model** capable of supporting **real-time agricultural disease detection**, particularly in resource-constrained environments.

---

##  Dataset

* **Source:** PlantVillage Dataset
* **Classes:** 13 (Tomato and Potato diseases)
* **Images per class:** 400
* **Total images:** 5,200

### Data Distribution

* Training: 4,160 images (80%)
* Validation: 520 images (10%)
* Testing: 520 images (10%)

---

##  Methodology

###  Processing Pipeline

1. Dataset selection and filtering (13 classes)
2. Dataset balancing (uniform distribution across classes)
3. Image enhancement using Tikhonov regularization
4. Data splitting (80/10/10)
5. Data augmentation (applied to training set)
6. Transfer learning using MobileNetV2 (ImageNet pre-trained)
7. Model training and fine-tuning
8. Performance evaluation (classification metrics and visual analysis)

---

##  Model Architecture

* **Base Model:** MobileNetV2 (pre-trained on ImageNet)
* **Input Size:** 224 × 224 × 3

### Classification Head:

* Global Average Pooling
* Batch Normalization
* Dense Layer (ReLU activation)
* Dropout (0.5)
* Softmax Output Layer (13 classes)

---

##  Training Configuration

* **Optimizer:** Adam (learning rate = 1e-4)
* **Loss Function:** Sparse Categorical Crossentropy
* **Epochs:** 20

### Callbacks:

* EarlyStopping (to prevent overfitting)
* ModelCheckpoint (best model saving)

---

##  Results

| Metric              | Value      |
| ------------------- | ---------- |
| Train Accuracy      | 92.02%     |
| Validation Accuracy | 88.08%     |
| Test Accuracy       | **90.77%** |
| Precision           | 0.92       |
| Recall              | 0.91       |
| F1-score            | 0.91       |

### Key Observations:

* ✔ Strong generalization across unseen data
* ✔ Minimal overfitting
* ✔ Consistent performance across multiple disease classes

---

##  Visualizations

### Balanced Dataset Distribution

*(<img width="986" height="843" alt="B_data" src="https://github.com/user-attachments/assets/31c1b242-0f2b-4d0b-947d-a2296c033053" />
)*

### Training vs Validation Accuracy

*(<img width="855" height="547" alt="fine tuned acc" src="https://github.com/user-attachments/assets/c2981d54-bcad-49bc-abfa-3a485347b57d" />
)*

### Training vs Validation Loss

*(<img width="846" height="547" alt="loss" src="https://github.com/user-attachments/assets/de4d0eb4-b937-481b-aa6d-7230d56c3dfb" />
)*

### Confusion Matrix

*(<img width="1234" height="1170" alt="CM" src="https://github.com/user-attachments/assets/922b3b8f-ee19-4182-832e-9f6c151df615" />
)*

### ROC Curve

*(<img width="857" height="701" alt="ROC" src="https://github.com/user-attachments/assets/81cd8101-8fbd-4fd9-9d1a-22e2c0bfc727" />
)*

---

##  Key Contributions

* Developed a **lightweight and efficient deep learning model** suitable for real-time deployment
* Applied **Tikhonov-based image enhancement** to improve feature quality
* Achieved **robust classification performance** across 13 plant disease classes
* Demonstrated applicability of AI in **agriculture and biological systems**

---

##  Future Work

* Integration of attention mechanisms (e.g., CBAM)
* Improved classification for visually similar disease categories
* Deployment on **mobile and edge devices** for real-time usage

---

##  Tech Stack

* Python
* TensorFlow / Keras
* OpenCV
* NumPy
* Matplotlib

---

##  Author

**Elijah M. Flomo**

---

##  Research Status

**Paper Accepted for presentation and Publication**
Code and experimental results are publicly available in this repository.

---

## ⭐ Acknowledgment

If you find this project useful, consider giving it a ⭐ to support the work.

---

