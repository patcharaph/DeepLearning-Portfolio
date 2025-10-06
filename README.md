# 🧠 Deep Learning Model Comparison and Vision Transformer Integration

> **Author:** Patchara Phookheaw (Pae)
> AI Engineering Graduate Student,
> MBA in Finance | Transitioning to AI & Quantitative Finance
> 📢 [GitHub](https://github.com/) · [LinkedIn](https://linkedin.com/)

---

## 🌟 Overview

This repository showcases practical **deep learning model development** using **Keras**, **PyTorch**, and **Vision Transformers (ViT)** — culminating in a **hybrid CNN-ViT** architecture for image classification.

The project demonstrates not only how to implement and evaluate neural networks, but also how to reason about their trade-offs, scalability, and interpretability.

---

## 🗂️ Project Structure

```
DeepLearning-Portfolio/
│
├── 01_Data_Preparation/
│   ├── Compare_Memory-Based_Versus_Generator-Based_Data_Loading.ipynb
│   ├── Lab_M1L2_Data_Loading_and_Augmentation_Using_Keras.ipynb
│   ├── Lab_M1L3_Data_Loading_and_Augmentation_Using_PyTorch.ipynb
│
├── 02_Model_Implementation/
│   ├── Lab_M2L1_Train_and_Evaluate_a_Keras-Based_Classifier.ipynb
│   ├── Lab_M2L2_Implement_and_Test_a_PyTorch-Based_Classifier.ipynb
│   ├── Lab_M2L3_Comparative_Analysis_of_Keras_and_PyTorch_Models.ipynb
│
├── 03_Transformer_Integration/
│   ├── Lab_M3L1_Vision_Transformers_in_Keras.ipynb
│   ├── Lab_M3L2_Vision_Transformers_in_PyTorch.ipynb
│
├── 04_Project_CNN-ViT/
│   ├── lab_M4L1_Land_Classification_CNN-ViT_Integration_Evaluation.ipynb
│
├── README.md
└── requirements.txt
```

---

## 🎯 Objectives

* Implement end-to-end image classification pipelines.
* Compare Keras and PyTorch implementations.
* Understand Vision Transformer fundamentals.
* Build a CNN-ViT hybrid for land-cover image classification.
* Evaluate model performance with visual and quantitative metrics.

---

## 🧩 Part 1: Data Handling & Augmentation

* Explored **Memory-based** vs **Generator-based** loading.
* Implemented data augmentation with resizing, normalization, and flipping.
* Compared Keras `ImageDataGenerator` with PyTorch `DataLoader`.

🧠 **Key Insight:** Generator-based loading reduces memory consumption and improves training scalability for large datasets.

---

## ⚙️ Part 2: Model Implementation (Keras & PyTorch)

| Framework   | Model               | Accuracy | Highlight                |
| ----------- | ------------------- | -------- | ------------------------ |
| **Keras**   | Sequential CNN      | 93%      | Easy prototyping         |
| **PyTorch** | CNN via `nn.Module` | 94%      | Flexible and transparent |

🛡️ Both frameworks achieved high accuracy with different trade-offs:

* **Keras**: concise, beginner-friendly syntax
* **PyTorch**: full control of training loop and debugging

---

## 🤖 Part 3: Vision Transformer (ViT)

* Implemented ViT using both **TensorFlow/Keras** and **PyTorch**.
* Explored **tokenization**, **positional encoding**, and **self-attention**.
* Compared ViT vs CNN in terms of **feature extraction** and **global attention**.

📈 **Result:** ViT models captured long-range spatial dependencies, improving generalization on diverse datasets.

---

## 🔬 Part 4: CNN-ViT Hybrid Integration

Final project integrates **CNN feature extractors** with **Vision Transformer encoders**.

### Architecture Highlights:

* CNN backbone (for local features)
* Tokenization layer (flattening spatial maps)
* Positional encoding
* Transformer encoder stack
* Dense classification head

📊 **Performance Summary**

| Model              | Accuracy | Key Strength                                    |
| ------------------ | -------- | ----------------------------------------------- |
| CNN (Keras)        | 93%      | Baseline performance                            |
| CNN (PyTorch)      | 94%      | Strong recall                                   |
| ViT (Keras)        | 96%      | Global context learning                         |
| ViT (PyTorch)      | 97%      | Superior attention modeling                     |
| **CNN-ViT Hybrid** | **98%**  | Best overall — combines local + global insights |

---

## 📊 Visualizations

📌 *Add your screenshots or plots here:*

* Training accuracy vs epoch
* Confusion matrix visualization
* Attention map visualization
* Grad-CAM or ViT attention heads

```
![Training Curve](docs/training_curve.png)
![Attention Map](docs/vit_attention.png)
```

---

## 🧮 Technologies Used

* **Python 3.10+**
* **TensorFlow / Keras**
* **PyTorch / Torchvision**
* **NumPy, Pandas, Matplotlib**
* **Google Colab / Jupyter Notebook**

---

## 🔮 Future Work

* Integrate **transfer learning** with pre-trained ResNet & EfficientNet.
* Implement **Explainable AI (Grad-CAM)** visualization.
* Train on **CIFAR-10 / LandSat** for generalization.
* Deploy hybrid model as a **Streamlit web app** demo.

---

## 🏆 Key Takeaways

* Strong understanding of **end-to-end DL pipelines**.
* Hands-on skills in both **Keras** and **PyTorch ecosystems**.
* Ability to integrate **Transformer architectures** into vision tasks.
* Clear demonstration of **model evaluation, comparison, and reporting**.

---

## 🧾 Citation

If you use or reference this work, please cite:

> Phookheaw, Patchara (2025). *Deep Learning Model Comparison and Vision Transformer Integration*.
> AI Engineering Portfolio, Thammasat University.

---

### ⭐ Star this repo if you find it useful!
