# 🎭 Emotion Detection from Text using BERT

Fine-tuning a BERT model for multi-class emotion classification (Joy, Sadness, Anger, Neutral) and deploying it via Streamlit.

---

## 📘 Overview
This project focuses on building a **BERT-based NLP model** that can detect **human emotions from text**.  
The model is fine-tuned on a labeled emotion dataset from Kaggle and deployed as an **interactive Streamlit web app** for real-time emotion prediction.

---

## 🧠 Objectives
- Perform **multi-class emotion classification** (joy, sadness, anger, neutral)  
- Fine-tune a **pre-trained BERT encoder** on emotion-labeled text  
- Evaluate performance using accuracy, F1-score, and confusion matrix  
- Deploy the trained model using **Streamlit**

---

## 📊 Dataset
**Dataset:** [Emotion Categories — Neutral, Joy, Sadness, Anger (Kaggle)](https://www.kaggle.com/datasets/faiqahmad01/emotion-categories-neutraljoysadnessanger)

Each sample contains:

| Column | Description |
|---------|--------------|
| `text`  | Sentence or phrase |
| `label` | Emotion label (`joy`, `sadness`, `anger`, `neutral`) |

---

## 🏗️ Project Structure
bert-emotion-detection/
│
├── app.py # Streamlit web app
├── emotion_detection.ipynb # Colab notebook with training code
├── bert_emotion_model/ # Saved model & tokenizer
├── requirements.txt # Dependencies
├── README.md # Project documentation
└── data/
├── train.csv
├── test.csv
└── validation.csv

---

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/bert-emotion-detection.git
cd bert-emotion-detection

pip install -r requirements.txt

🚀 Model Training

The training notebook handles:

  1- Data preprocessing and tokenization
  2- BERT fine-tuning using Hugging Face Transformers
  3- Evaluation and visualization
📈 Evaluation Metrics
  Accuracy
  Weighted F1-score
  Confusion Matrix
