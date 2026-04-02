# Plant Disease Detection using MobileNetV2 (Lightweight Deep Learning)

## Overview
This project presents a lightweight deep learning approach for plant disease detection using transfer learning. The model classifies plant leaf diseases from tomato and potato crops using the PlantVillage dataset.

The system combines:
- Image preprocessing (Tikhonov-based enhancement)
- Data augmentation
- Transfer learning using MobileNetV2
- Fine-tuning for improved performance



##  Objective
To develop an efficient and lightweight model that can accurately detect plant diseases and support real-time agricultural applications.



##  Dataset
- Source: PlantVillage Dataset
- Classes: 13 (Tomato + Potato)
- Images per class: 400
- Total images: 5200

### Data Split:
- Training: 4160 images (80%)
- Validation: 520 images (10%)
- Testing: 520 images (10%)



##  Methodology

###  Pipeline
1. Dataset Selection (13 classes)
2. Dataset Balancing (400 images per class)
3. Tikhonov-based Image Enhancement
4. Data Splitting (80/10/10)
5. Data Augmentation (training only)
6. Transfer Learning (MobileNetV2)
7. Model Training and Fine-Tuning
8. Evaluation (Accuracy, Confusion Matrix, ROC Curve)



## Model Architecture
- Base Model: MobileNetV2 (ImageNet pre-trained)
- Input Size: 224x224x3
- Layers:
  - Global Average Pooling
  - Batch Normalization
  - Dense Layer (ReLU)
  - Dropout (0.5)
  - Softmax Output (13 classes)



##  Training Configuration
- Optimizer: Adam (learning rate = 0.0001)
- Loss Function: Sparse Categorical Crossentropy
- Epochs: 20
- Callbacks:
  - EarlyStopping
  - ModelCheckpoint



##  Results

| Metric | Value |
|------|------|
| Train Accuracy | 92.02% |
| Validation Accuracy | 88.08% |
| Test Accuracy | **90.77%** |
| Precision | 0.92 |
| Recall | 0.91 |
| F1-score | 0.91 |

✔ Strong generalization  
✔ Low overfitting  
✔ Efficient performance  



##  Visual Results

###  Balanced Dataset
<img width="986" height="843" alt="image" src="https://github.com/user-attachments/assets/258bced4-b7ad-445d-b385-a04be300dcdb" />


###  Training vs Validation Accuracy
<img width="846" height="547" alt="image" src="https://github.com/user-attachments/assets/6ca7e5ae-2dc1-4887-a729-83d6dcb03654" />


###  Training vs Validation Loss
<img width="846" height="547" alt="image" src="https://github.com/user-attachments/assets/7cb49019-6ae9-4926-8b82-c50baf8e7be4" />


###  Confusion Matrix
<img width="1234" height="1170" alt="image" src="https://github.com/user-attachments/assets/d3d0d784-761e-464d-adfb-48bfbf24b17c" />



###  ROC Curve
<img width="857" height="701" alt="image" src="https://github.com/user-attachments/assets/8cfd129e-96c7-4029-9e70-272e179693c3" />




##  Key Features
- Lightweight deep learning model (MobileNetV2)
- Image enhancement using Tikhonov-based preprocessing
- Balanced dataset for fair training
- Strong classification performance across 13 classes



##  Future Improvements
- Use attention mechanisms (e.g., CBAM)
- Improve classification of similar disease classes
- Deploy model on mobile or edge devices



## Tech Stack
- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib



##  Author
Elijah M. Flomo  



##  Support
If you find this project useful, give it a ⭐ on GitHub!
