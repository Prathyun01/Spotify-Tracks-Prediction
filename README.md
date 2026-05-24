# Spotify Tracks Prediction

## Overview

Spotify Tracks Prediction is a Machine Learning project that uses clustering techniques to analyze and group Spotify songs based on their audio features. The project applies data preprocessing, feature scaling, Principal Component Analysis (PCA), and K-Means Clustering to identify patterns and similarities among tracks.

This project helps understand how unsupervised learning works in real-world music recommendation and audio analytics systems.

---

# Project Objectives

* Analyze Spotify track features
* Perform feature scaling using StandardScaler
* Reduce dimensionality using PCA
* Apply K-Means Clustering
* Visualize clusters of songs
* Save trained ML models using Joblib/Pickle

---

# Machine Learning Concepts Used

| Concept            | Description                     |
| ------------------ | ------------------------------- |
| Data Preprocessing | Cleaning and preparing data     |
| Feature Scaling    | Standardizing numerical values  |
| PCA                | Dimensionality reduction        |
| K-Means Clustering | Grouping similar songs          |
| Elbow Method       | Finding optimal clusters        |
| Data Visualization | Understanding clusters visually |

---

# Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib
* Jupyter Notebook

---

# Dataset Features

The dataset contains Spotify audio features such as:

* Danceability
* Energy
* Loudness
* Speechiness
* Acousticness
* Instrumentalness
* Liveness
* Valence
* Tempo

These features are used to cluster songs with similar musical characteristics.

---

# Project Workflow

```text
Dataset Collection
        ↓
Data Cleaning
        ↓
Feature Selection
        ↓
Feature Scaling (StandardScaler)
        ↓
PCA Dimensionality Reduction
        ↓
K-Means Clustering
        ↓
Visualization of Clusters
        ↓
Model Saving
```

---

# Feature Scaling

StandardScaler is used to normalize data so that all features contribute equally.

Formula:

```math
z = (x - mean) / standard deviation
```

Why scaling?

* K-Means is distance-based
* Large values dominate clustering
* Scaling improves clustering performance

---

# PCA (Principal Component Analysis)

PCA reduces high-dimensional data into fewer dimensions while preserving important information.

Benefits:

* Faster computation
* Better visualization
* Reduced noise
* Improved clustering performance

---

# K-Means Clustering

K-Means groups similar songs into clusters.

Workflow:

1. Select number of clusters (K)
2. Initialize centroids
3. Assign points to nearest centroid
4. Update centroids
5. Repeat until convergence

---

# Elbow Method

The Elbow Method is used to determine the optimal number of clusters.

It calculates WCSS (Within Cluster Sum of Squares) for different K values.

The point where the graph bends like an elbow is selected as the optimal K.

---

# Model Files

| File                 | Description                             |
| -------------------- | --------------------------------------- |
| scaler.pkl           | Saved StandardScaler model              |
| pca.pkl              | Saved PCA model                         |
| kmeans_model.pkl     | Saved K-Means clustering model          |
| Spotify Tracks.ipynb | Main notebook containing implementation |

---

# Installation

## Clone the Repository

```bash
git clone https://github.com/Prathyun01/Spotify-Tracks-Prediction.git
```

## Move into the Project Folder

```bash
cd Spotify-Tracks-Prediction
```

## Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / Mac

```bash
python3 -m venv venv
source venv/bin/activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Run the Project

## Open Jupyter Notebook

```bash
jupyter notebook
```

Then open:

```text
Spotify Tracks.ipynb
```

---

# Requirements.txt

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
joblib
jupyter
```

---

# Output

The project generates:

* Clustered song groups
* PCA transformed features
* Visualized clusters
* Saved trained models

---

# Future Improvements

* Build a music recommendation system
* Deploy using Streamlit or Flask
* Add real-time Spotify API integration
* Improve clustering with DBSCAN or Hierarchical Clustering
* Add interactive dashboards

---

# Learning Outcomes

This project demonstrates practical understanding of:

* Unsupervised Machine Learning
* Data preprocessing
* PCA dimensionality reduction
* K-Means clustering
* Model persistence
* Data visualization

---

# Author

Prathyun Reddy

GitHub: [https://github.com/Prathyun01](https://github.com/Prathyun01)

---

# License

This project is licensed under the MIT License.
