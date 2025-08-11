# 🧠 Personality Prediction from Interview Transcripts

This project predicts **Big Five personality traits** (OCEAN: Openness, Conscientiousness, Extraversion, Agreeableness, Neuroticism) from transcribed interview texts using a **TextCNN model**.

It is built with PyTorch and TorchText, and uses **GloVe word embeddings** to encode text data.

---

## 📌 Project Overview

- **Input**: Interview transcripts (text format)
- **Output**: Five continuous scores representing personality traits
- **Model**: TextCNN (Convolutional Neural Network for text)
- **Embeddings**: Pre-trained GloVe (100D)
- **Evaluation Metrics**: MAE, R², PCC, CCC

---

## 📁 Dataset

The dataset should include the following CSV files:

