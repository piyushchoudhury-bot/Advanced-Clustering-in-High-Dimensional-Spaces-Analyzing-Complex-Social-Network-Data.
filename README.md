
# Advanced Clustering in High-Dimensional Spaces: Analyzing Complex Social Network Data.
# Case Study: Grouping large-scale social media profiles based on shared interests using non-Euclidean clustering techniques.
---

## 📌 Project Overview

This project performs clustering on high-dimensional text data using Non-Euclidean similarity measures (Cosine Similarity).

The objective is to:
- Compare different clustering algorithms
- Evaluate cluster quality
- Analyze alignment with sentiment labels
- Demonstrate graph-based clustering methods

---

## 📂 Dataset

Twitter sentiment dataset:
- Text
- Sentiment labels (positive, negative, neutral)

TF-IDF vectorization is applied before clustering.

---

## ⚙️ Methods Used

### 1️⃣ TF-IDF Vectorization
- Unigram & Bigram support
- High-dimensional sparse representation

### 2️⃣ Cosine Similarity
Used instead of Euclidean distance because:
- Text data is sparse
- Magnitude is less important than direction
- Performs better in high-dimensional space

---

## 🤖 Clustering Algorithms Compared

| Algorithm | Type | Distance Used |
|-----------|------|---------------|
| Spectral Clustering | Graph-based | Cosine (precomputed) |
| MiniBatch KMeans | Centroid-based | Euclidean |
| DBSCAN | Density-based | Cosine |

---

## 📊 Evaluation Metrics

Since clustering is unsupervised, we used:

- Accuracy (label alignment)
- Precision
- Recall
- Silhouette Score (most important)

Silhouette Score is preferred for evaluating clustering quality.

---

## 🧠 Key Observations

- Cosine similarity works better than Euclidean for sparse text.
- Spectral clustering is powerful but memory intensive.
- MiniBatchKMeans is fast and scalable.
- DBSCAN detects noise and irregular cluster shapes.
- Clustering accuracy is lower because labels were not used during training.

---

## 📈 Results

The project compares:
- Execution time
- Cluster distribution
- Silhouette Score
- Sentiment alignment

---

## 🎓 Academic Explanation

Clustering is unsupervised.  
Sentiment labels were not used during training.  
Therefore, perfect alignment with sentiment is not expected.

Silhouette Score is the most appropriate metric for evaluating clustering quality.

---
