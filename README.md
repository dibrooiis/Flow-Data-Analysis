# Flow Type Classification and Clustering

This project classifies flow types—**Debris**, **Hyperconnected**, and **Stream**—using dimensionless features and employs both supervised and unsupervised learning approaches. Dimensionality reduction and clustering techniques are explored to gain insights into the data structure and separability.

## Table of Contents

- [Project Overview](#project-overview)
- [Data Preprocessing](#data-preprocessing)
- [Supervised Learning: Random Forest Classifier](#supervised-learning-random-forest-classifier)
- [Unsupervised Learning: K-Means and PCA](#unsupervised-learning-k-means-and-pca)
- [Anomaly Detection: One-Class SVM](#anomaly-detection-one-class-svm)
- [Advanced Clustering: Support Vector Clustering](#advanced-clustering-support-vector-clustering)
- [Results & Visualization](#results--visualization)
- [Requirements](#requirements)
- [Usage](#usage)
- [References](#references)

---

## Project Overview

The objective is to classify and analyze flow types using machine learning methodologies:
- **Random Forest Classifier** for supervised feature selection and importance ranking.
- **K-Means Clustering** and **Principal Component Analysis (PCA)** for unsupervised clustering and visualization.
- **One-Class SVM** for anomaly detection within each flow type.
- **Support Vector Clustering (SVC)** for handling complex, non-spherical cluster structures(though we haven't used this for our analysis).

The workflow ensures data preprocessing, feature selection, outlier removal, and interpretable clustering results.

--

## Requirements

Install dependencies via pip:
```bash
pip install numpy pandas scikit-learn matplotlib seaborn joblib
```



## References

- [Support Vector Clustering (Horn & Gottlieb, JMLR 2001)](https://www.jmlr.org/papers/volume2/horn01a/horn01a.pdf)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/documentation.html)
- [Seaborn Documentation](https://seaborn.pydata.org/)
- [Colab](https://colab.research.google.com/)

---

