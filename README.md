# ♻️ Eco-Sorter AI  
### Deep Learning Image Classification with Transfer Learning

Author: **Alvito Haryanto**

---

## 🚀 Project Overview

Eco-Sorter AI is a deep learning–based image classification system designed to classify waste into six categories:

- 📦 Cardboard  
- 🧴 Plastic  
- 📰 Paper  
- 🧲 Metal  
- 🍾 Glass  
- 🗑 Trash  

This project demonstrates transfer learning using MobileNetV2 and deployment via Gradio for real-time predictions.

---

# 🧠 Problem Statement

Improper waste sorting contributes significantly to environmental pollution.  
The goal of this project is to build an AI model capable of automatically classifying waste images to support smart recycling systems.

---

# 📂 Dataset

- Garbage Classification Dataset (Kaggle)
- Total Images: 2,527
- Classes: 6 categories
- Image Size: 224x224
- Train-Validation Split: 80/20

---

# 🏗 Model Architecture

## 🔹 Base Model
- MobileNetV2 (Pretrained on ImageNet)
- include_top=False
- Transfer Learning Approach

## 🔹 Custom Layers
- GlobalAveragePooling2D
- Dropout (0.3)
- Dense (Softmax Activation)

---

# ⚙️ Training Strategy

## Phase 1 — Feature Extraction
- Base model frozen
- Optimizer: Adam
- Loss: Categorical Crossentropy
- EarlyStopping
- ReduceLROnPlateau
- ModelCheckpoint

## Phase 2 — Fine Tuning
- Last 30 layers unfrozen
- Learning rate reduced (1e-5)
- Continued training for better generalization

---

# 📊 Model Performance

Validation Accuracy: **~75%**

### Classification Report

| Class | Precision | Recall | F1-Score |
|-------|-----------|--------|----------|
| Cardboard | 0.92 | 0.75 | 0.83 |
| Glass | 0.67 | 0.70 | 0.68 |
| Metal | 0.67 | 0.79 | 0.73 |
| Paper | 0.86 | 0.91 | 0.88 |
| Plastic | 0.72 | 0.64 | 0.67 |
| Trash | 0.58 | 0.56 | 0.57 |

Overall Accuracy: **0.75**

---

# 📈 Techniques Used

✔ Data Augmentation  
✔ Transfer Learning  
✔ Fine Tuning  
✔ Learning Rate Scheduling  
✔ Early Stopping  
✔ Confusion Matrix Analysis  

---

# 🖥 Deployment

The trained model was deployed using Gradio for interactive web-based prediction.

## 🌐 Live Demo
Eco-Sorter AI Interface

Users can upload an image and receive classification probabilities in real time.

---

# 🛠 Tech Stack

- Python  
- TensorFlow / Keras  
- MobileNetV2  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-Learn  
- Gradio  

---

# 📊 Workflow Summary

1. Data Loading & Augmentation  
2. Transfer Learning with MobileNetV2  
3. Model Training & Validation  
4. Fine-Tuning for Performance Boost  
5. Evaluation using Classification Report  
6. Confusion Matrix Visualization  
7. Model Deployment with Gradio  

---

# 💡 Key Takeaways

- Transfer learning significantly reduces training time.
- Fine-tuning improves model generalization.
- Data augmentation helps mitigate overfitting.
- Lightweight architectures like MobileNetV2 are suitable for real-time deployment.

---

# 🔮 Future Improvements

- Increase dataset size
- Apply advanced augmentation techniques
- Implement class balancing
- Deploy on cloud with persistent hosting
- Convert model to TensorFlow Lite for mobile integration

---

# 📬 Contact

**Alvito Haryanto**  
Deep Learning Enthusiast | AI & Computer Vision

---

⭐ If you found this project interesting, feel free to give it a star!
