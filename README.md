<div align="center">

# 🎙️ Speech Emotion Recognition (SER)

**An end-to-end deep learning system that detects human emotions from speech using a hybrid CNN+BiLSTM architecture and a Flask web interface.**

[![Python](https://img.shields.io/badge/Python-3.10.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](runtime.txt)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.14.0-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](requirements.txt)
[![Flask](https://img.shields.io/badge/Flask-2.3.3-000000?style=for-the-badge&logo=flask&logoColor=white)](app/app.py)
[![Test Accuracy](https://img.shields.io/badge/Test%20Accuracy-94.48%25-2EA043?style=for-the-badge)](#performance--evaluation)
[![Research Paper](https://img.shields.io/badge/ICCK%20Paper-Read%20Now-1E40AF?style=for-the-badge)](https://www.icck.org/article/abs/tmi.2025.306750)

[Overview](#overview) · [Research Paper](#research-paper) · [How It Works](#how-it-works) · [Model Details](#model-details) · [Evaluation](#performance--evaluation) · [Quick Start](#running-the-app)

</div>

---

## ✨ Overview

This project is a complete end-to-end **Speech Emotion Recognition** system that classifies human emotions from audio recordings using machine learning. It brings together:

1. **Deep Learning Model** — A trained hybrid **CNN+BiLSTM** network for classifying emotions from speech audio.
2. **Flask Web Backend** — REST endpoints in [`app/app.py`](app/app.py) for uploading audio files and returning emotion predictions with confidence scores.
3. **Interactive Frontend** — Multi-page web interface for exploring the project and running live demos.

---

## 📄 Research Paper

> **Emotion Detection from Speech Using CNN-BiLSTM with Feature rich Audio Inputs**
>
> *Shreya Tiwari · Devansh Kumar · Akshit Mahajan · Silky Sachar*
> <br>
> Amity School of Engineering and Technology, Amity University, Punjab

<div align="center">
  <a href="https://www.icck.org/article/abs/tmi.2025.306750">
    <img src="docs/screenshots/research-paper.png" alt="Research Paper — Emotion Detection from Speech Using CNN-BiLSTM with Feature rich Audio Inputs" width="85%" />
  </a>
</div>

<p align="center">
  <a href="https://www.icck.org/article/abs/tmi.2025.306750"><strong>🔗 Read Published Paper on ICCK</strong></a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <a href="docs/ICKK_Jouranl_Paper_On_SER.pdf"><strong>📥 View Local PDF Copy</strong></a>
</p>

---

## 🎧 How It Works

```mermaid
flowchart LR
    A["🎤 Upload .wav Audio<br/>(up to 4 seconds)"] --> B["⚙️ Flask Backend<br/>(app/app.py)"]
    B --> C["📊 Preprocessing<br/>40 MFCCs × 173 frames"]
    C --> D["🧠 CNN+BiLSTM Model<br/>(models/model.h5)"]
    D --> E["🎯 Output<br/>Emotion + Confidence"]
```

1. **Upload** — The user uploads a `.wav` audio file through the web interface.
2. **Preprocess** — Flask (`app/app.py`) saves the file temporarily and extracts normalized MFCC features.
3. **Predict** — The trained model runs inference and computes the predicted emotion and confidence score.
4. **Display** — Results are returned as JSON and rendered cleanly on the frontend.

---

## 🧠 Model Details

| Component | Specification |
| :--- | :--- |
| **Input Format** | `.wav` audio file (up to 4 seconds) |
| **Feature Extraction** | 40 MFCCs with fixed length (173 frames) |
| **Architecture** | Hybrid Model (**CNN + BiLSTM**) |
| **Training Datasets** | Labeled speech datasets (e.g., **RAVDESS**, **CREMA-D**) |
| **Training Strategy** | Dataset balancing · Data augmentation · Normalization · Stratified splits · Early stopping & tuning |
| **Output Classes** | 8 emotions |

### Supported Emotions

| | | | |
| :---: | :---: | :---: | :---: |
| 😠 **Angry** | 😌 **Calm** | 🤢 **Disgust** | 😨 **Fearful** |
| 😄 **Happy** | 😐 **Neutral** | 😢 **Sad** | 😲 **Surprised** |

---

## 🎯 Performance & Evaluation

<div align="center">

### 🏆 Test Accuracy: **94.48%**

</div>

### Classification Report

| Emotion | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| **angry** | 0.96 | 0.99 | 0.97 | 77 |
| **calm** | 1.00 | 0.97 | 0.99 | 77 |
| **disgust** | 0.94 | 0.87 | 0.91 | 77 |
| **fearful** | 0.87 | 0.90 | 0.88 | 77 |
| **happy** | 0.97 | 0.96 | 0.97 | 77 |
| **neutral** | 0.89 | 0.96 | 0.93 | 77 |
| **sad** | 0.93 | 0.96 | 0.94 | 77 |
| **surprised** | 1.00 | 0.95 | 0.97 | 77 |
| **accuracy** | — | — | **0.94** | **616** |
| **macro avg** | **0.95** | **0.94** | **0.94** | **616** |
| **weighted avg** | **0.95** | **0.94** | **0.94** | **616** |

### 📊 Visual Results

<p align="center">
  <strong>Model Performance per Emotion</strong><br />
  <img src="docs/screenshots/model-performance.png" alt="Model performance across individual emotions" width="80%" />
</p>

<p align="center">
  <strong>Training &amp; Validation Accuracy and Loss Curves</strong><br />
  <img src="docs/screenshots/Accuracy-Loss-curves.png" alt="Training and validation accuracy and loss curves" width="80%" />
</p>

---

## 🌐 Web Application Features

- **Audio Upload & Prediction** — Upload a `.wav` file (sample recordings are available in [`data/samples/`](data/samples/)) and get instant emotion classification.
- **Confidence Visualization** — Displays the model's confidence score alongside the predicted emotion.
- **Multi-Page Interface**:
  - **Home** — Project introduction and overview
  - **Technical Details** — Architecture, features, and methodology
  - **Demo** — Interactive audio upload and prediction page
  - **About** — Project background and team

---

## 🚀 Running the App

Install dependencies from [`requirements.txt`](requirements.txt) (Python `3.10.11`):

```bash
pip install -r requirements.txt
```

**Development**

```bash
python app/app.py
```

**Production**

```bash
gunicorn app.app:app
```

---

<div align="center">

Published research: [icck.org/article/abs/tmi.2025.306750](https://www.icck.org/article/abs/tmi.2025.306750)

</div>
