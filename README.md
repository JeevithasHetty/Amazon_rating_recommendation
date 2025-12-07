# ⭐ ACGR-Based Product Rating Prediction using PySpark

This repository presents an AI-driven system for **predicting product ratings from customer review text** using a hybrid **Aspect–Contrastive Graph-Regularized Regressor (ACGR)** architecture. The model integrates **Natural Language Processing (NLP)**, **Aspect-Based Opinion Mining**, and **Big Data Machine Learning with PySpark** to produce accurate and scalable predictions suitable for enterprise applications.

---

## 🎯 Objective

To develop a **highly scalable, data-driven rating prediction model** that helps e-commerce platforms and businesses analyze customer sentiment, identify product performance trends, and make informed decisions.

---

## 🚀 Key Features

🔹 Hybrid **ACGR Model** combining text semantics, product behavior, and aspect-level sentiments  
🔹 Distributed NLP pipeline using **PySpark MLlib**  
🔹 **KMeans-based aspect clustering** for contextual understanding  
🔹 **Gradient Boosted Regressor** for robust rating prediction  
🔹 Rule-based sentiment correction to handle extreme negative reviews  
🔹 Capable of processing **50K+ reviews efficiently**  
🔹 Modular design suitable for **dashboard integration and deployment**

---

## 🧠 Tech Stack & Tools

| Category | Technologies |
|----------|--------------|
| Programming | Python |
| Big Data Processing | Apache Spark (PySpark) |
| Machine Learning | MLlib (TF–IDF, KMeans, GBT Regressor) |
| Visualization | Matplotlib (optional dashboard) |
| Dataset | Amazon Fine Food Reviews |

---


---

## 🧪 Methodology Overview

### 🔸 1. Data Preprocessing  
- Stopword removal, text cleaning, tokenization

### 🔸 2. Feature Extraction  
- TF–IDF for semantic text representation  
- Product-level features (avg rating, review frequency)

### 🔸 3. Aspect Extraction (KMeans)  
- Clusters reviews into intrinsic product topics (e.g., taste, packaging, delivery)

### 🔸 4. Rating Prediction (ACGR)  
- Graph-regularized Gradient Boosted Regression leveraging:
  - Text similarity
  - Aspect similarity
  - Product behavioral features

### 🔸 5. Post-Processing  
- Sentiment-based adjustment for highly negative feedback to eliminate prediction bias

---

## 📝 Sample Prediction Output

🎤 Input Review: "Worst product, waste of money!"

⭐ Predicted Rating: 1.32 / 5
📌 Sentiment: Strongly Negative


