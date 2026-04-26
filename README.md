# Federated Learning Simulation (FedAvg from Scratch)

## 📌 Project Overview
This project implements a **Federated Learning** simulation using the **FedAvg** algorithm completely from scratch using PyTorch. The model is trained on the MNIST dataset across 5 clients without sharing raw data, simulating a privacy-preserving environment.

## 📊 Results

| Model | Accuracy |
|-------|----------|
| **Centralized Model** | 99.03% |
| **Federated Model (FedAvg)** | 99.20% |
| **Difference** | **0.17%** ✅ |

> ✅ Success: The difference is less than 2% (Target achieved)

## 🛠️ Technologies Used
- Python
- PyTorch
- MNIST Dataset
- Google Colab

## 📈 Training Progress
The federated model was trained for 5 rounds with 5 clients, each having 12,000 images. The accuracy improved from 97.23% in round 1 to 99.20% in round 5.

## 🚀 How to Run
1. Open `Untitled6.ipynb` in Google Colab
2. Run all cells
3. Wait for training to complete (~10 minutes)

## 👨‍🎓 Author
[Your Name]
AI-Farabi University - Computer Engineering Department

**Course:** Artificial Intelligence and Applications
**Supervisor:** Almutadher Alwhelat
