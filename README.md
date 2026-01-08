# Med-VQA: Accuracy vs. Interpretability in Medical Imaging

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-orange)
![MedGemma](https://img.shields.io/badge/Model-MedGemma-green)

This repository contains the source code and experimental logs for the **WOA7015 Advanced Machine Learning** Alternative Assessment (Sem 1, 2025/2026).

**Project Title:** The Alchemists: Evaluating the Trade-off between Accuracy and Explainability in Med-VQA
**Dataset:** SLAKE 1.0 (English Subset)

## 👥 Team Members (Group: The Alchemists)

| Name | Matrix No. | Contribution |
| :--- | :--- | :--- |
| **BIAN XINYI** | 24224564 | Data Curation, MedGemma Implementation (CoT), Validation |
| **GAO HUIMIN** | 24227427 | Conceptualization, Baseline (ResNet-LSTM) Implementation, Comparative Analysis |

## 📖 Project Overview

Medical Visual Question Answering (Med-VQA) aims to bridge radiological imaging and clinical decision-making. This project investigates a critical paradigm shift in AI healthcare: **The trade-off between quantitative accuracy and clinical interpretability.**

We compare two distinct architectures on the [SLAKE 1.0 Dataset](https://www.med-vqa.com/slake/):

1.  **Baseline (Supervised):** A discriminative model combining **ResNet50** (Vision Encoder) and **LSTM** (Text Encoder).
2.  **Advanced (Zero-shot):** A generative Large Vision-Language Model (**MedGemma-4b**) using Chain-of-Thought (CoT) prompting.

## 🏗️ Model Architectures

### 1. Baseline: ResNet50 + LSTM
* **Vision:** ResNet50 (Pre-trained on ImageNet, frozen initial layers).
* **Text:** LSTM (Hidden dimension: 512).
* **Fusion:** Element-wise multiplication.
* **Strategy:** Supervised learning on the full training set.

### 2. Advanced: Google MedGemma-4b
* **Base:** PaliGemma architecture fine-tuned on medical datasets.
* **Strategy:** Zero-shot inference (no training on SLAKE).
* **Prompting:** Chain-of-Thought (CoT) to elicit reasoning (e.g., *"Analysis: [Evidence] ||| Answer: [Result]"*).

## 📊 Key Results

Our experiments revealed a distinct "Accuracy-Interpretability Paradox":

| Model | Accuracy (Subset) | Key Characteristic | Failure Mode |
| :--- | :--- | :--- | :--- |
| **ResNet50 + LSTM** | **78.00%** | High metric performance, "Black Box" | **Conservative Bias:** Tends to predict "No" (False Negatives). |
| **MedGemma-4b** | 70.00% | **High Interpretability**, Generative | **Hallucination:** May generate plausible but factually incorrect details. |

> **Critical Insight:** While the Baseline achieves higher accuracy by exploiting dataset biases (e.g., frequently predicting "Normal"), MedGemma offers verifiable rationale, which is indispensable for clinical trust, despite slightly lower raw accuracy.
