# IaADS: Hybrid CNN-LSTM Intrusion Detection System for IoT

## 📌 Overview
This repository presents **IaADS**, a hybrid Artificial Intelligence-based Intrusion Detection System designed for IoT environments. The framework integrates:

- Conditional GAN (cGAN) for class imbalance handling  
- Slime Mould Algorithm (SMA) for feature selection  
- CNN + LSTM for spatiotemporal feature extraction  

The model is evaluated on the **NSL-KDD dataset** and demonstrates superior performance in detecting both frequent and rare attack classes.

---

## 📊 Dataset
NSL-KDD Dataset  
https://www.kaggle.com/datasets/hassan06/nslkdd  

⚠️ Note: Dataset is **not included in this repository** due to size constraints. Download manually using Kaggle API.

---

## ⚙️ Installation

pip install -r requirements.txt

---

## ▶️ Execution

python intrusions_and_anomalies_in_internet_of_things_applications.py

---

## 📈 Outputs
The script generates:

- Classification metrics (Accuracy, Precision, Recall, F1-score)
- Confusion matrix
- ROC curves
- Performance comparison plots
- Ablation study graphs

---

## 📁 Generated Figures
All figures will be saved automatically in the project directory:

- fig3_accuracy.png
- fig3_precision.png
- fig4_recall.png
- fig4_f1.png
- fig5_fpr.png
- fig6_loss.png
- fig7_roc.png
- fig8_cm.png
- fig9_ablation.png

---

## 🎯 Key Contributions
- Hybrid deep learning architecture (CNN + LSTM)
- Metaheuristic feature optimization (SMA)
- Robust handling of imbalanced IoT traffic data
- Reduced false positive rate for IDS systems

---

## 📚 Citation
If you use this work, please cite:
> Hybrid CNN-LSTM Intrusion Detection Framework for IoT Networks (IaADS)

---

## 🧑‍💻 Author
Sudhakar Sengan, Department of Computer Science and Engineering, PSN College of Engineering and Technology, Tirunelveli
---
