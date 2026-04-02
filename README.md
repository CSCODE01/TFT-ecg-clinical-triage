# 🫀 Temporal Fusion Transformer (TFT) for ECG Classification
**A highly precise Attention-based Deep Learning approach for 12-lead ECG clinical triage and multi-label pathology detection using the PTB-XL Dataset.**

## 📌 Project Overview
This repository contains a purely attention-based architecture (Temporal Fusion Transformer) designed to classify 12-lead electrocardiogram (ECG) signals. The primary objective is to evaluate the model's performance not just as a standard classifier, but as a **Hierarchical Clinical Triage System**.

The model is built to act as a highly precise, conservative diagnostic assistant that minimizes false alarms and ensures high confidence in complex medical predictions.

## 📊 Clinical Evaluation Framework
The model is strictly evaluated across three distinct clinical dimensions:
1. **Level 1: Rapid Triage (Sick vs. Healthy)** - Acting as an initial ER gatekeeper.
2. **Level 2: Specific Pathology Detection** - Classifying between CD, HYP, MI, NORM, and STTC.
3. **Level 3: Co-morbidities (Complex Cases)** - Detecting patients suffering from two or more overlapping diseases simultaneously.

## 🚀 Key Clinical Results 
The model was trained and evaluated using a rigorous, unbiased **80% Train | 10% Validation | 10% Test** split to prevent data leakage.

* **Overall Triage Accuracy:** 89.44%
* **Triage Precision (Confidence):** 91.64% (Highly reliable risk alerts)
* **Specificity (Clearing Healthy):** 89.93% (Safely clears healthy individuals)
* **Co-morbidity Overall Accuracy:** 88.44%
* **Co-morbidity Precision:** 80.24% (Conservative and safe diagnostic behavior)

## ⚙️ Dataset & Preprocessing
* **Dataset:** PTB-XL (approx. 21,800 patients, cleaned version).
* **Signal Specifications:** 1000 samples per lead (10 seconds at 100Hz across 12 leads).

## 🛠️ Requirements & Execution
This project is optimized for a GPU environment (e.g., Kaggle with GPU P100).

### Dependencies:
```bash
numpy
tensorflow >= 2.x
matplotlib
seaborn
scikit-learn
