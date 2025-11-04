# 🐶 End-to-End Multi-Class Dog Breed Classification  
**Transfer Learning with TensorFlow 2.0 & TensorFlow Hub**

> *"Who's that doggy in the window?"*  
> Ever seen a dog at a café and wondered *what breed* it is?  
> This project uses **deep learning** to identify **120 dog breeds** from a single photo – just like Tesla’s vision or Airbnb’s auto-tagging!

---

## 🚀 Project Overview
End-to-end **multi-class image classification** built with **TensorFlow 2.x** and **transfer learning**.  
**Input:** Dog image → **Output:** Breed prediction (120 classes).

---

## 🛠 Tech Stack
- Python, TensorFlow 2.x, TensorFlow Hub  
- Transfer Learning (EfficientNet / MobileNetV2)  
- Kaggle dataset, Jupyter Notebook, GPU-ready  

---

## 📊 Problem
> **Goal:** Given a dog photo, predict the correct breed out of **120 classes**.  

Real-world use: pet apps, vet tools, social-media tagging, autonomous vehicles.

---

## 🗂 Dataset
[Kaggle Dog Breed Identification](https://www.kaggle.com/c/dog-breed-identification)  
- **~10,000 labeled training images**  
- **~10,000 unlabeled test images**  
- **120 breeds** (multi-class)

---

## ⚡ Transfer Learning
- **Pretrained backbone** from TF Hub (e.g., `efficientnet_b0`)  
- Freeze base layers → add custom head for 120 breeds  
- **Fine-tune** → **~90%+ accuracy** in <1 hour on Colab

---

## 📈 Evaluation
- **Metric:** Multi-class logarithmic loss  
- Submission: CSV with probability per breed  


---

## ⚡ Transfer Learning
- **Pretrained backbone** from TF Hub (e.g., `efficientnet_b0`)  
- Freeze base layers → add custom head for 120 breeds  
- **Fine-tune** → **~90%+ accuracy** in <1 hour on Colab

---

## 📈 Evaluation
- **Metric:** Multi-class logarithmic loss  
- Submission: CSV with probability per breed  

```python
["affenpinscher", ..., "yorkshire_terrier"]
[0.98,          ..., 0.00]   # High confidence

---

## 🔄 Deep Learning Workflow
