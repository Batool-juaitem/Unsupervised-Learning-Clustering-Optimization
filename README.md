# Unsupervised Learning – Clustering Optimization

## Project Overview

This project focuses on applying and comparing Unsupervised Learning clustering algorithms using the **Seeds Dataset** from the UCI Machine Learning Repository.

The main goal is to group data points into clusters without using class labels during training, and compare different clustering approaches and optimization algorithms.

## Dataset Description

**Dataset:** Seeds Dataset – UCI Machine Learning Repository

- Total Samples: 210
- Features: 7 numerical features
- Classes: 3 wheat varieties
- Missing Values: None

The dataset contains seven numerical measurements of wheat kernels:

- Area
- Perimeter
- Compactness
- Kernel Length
- Kernel Width
- Asymmetry Coefficient
- Kernel Groove Length

The `Class` column is excluded from clustering training and is used only for optional external evaluation.

## Algorithms Used

### K-Means with Optimization Algorithms

Five optimization algorithms were implemented to update K-Means centroids and minimize the Within-Cluster Sum of Squares (WCSS):

- Gradient Descent (GD)
- Stochastic Gradient Descent (SGD)
- Mini-Batch Gradient Descent
- RMSProp
- Adam

### Hierarchical Clustering

Agglomerative Hierarchical Clustering was applied using different linkage methods:

- Single Linkage
- Complete Linkage
- Average Linkage
- Ward Linkage

### DBSCAN

Density-Based Spatial Clustering of Applications with Noise was applied using different `eps` values and a fixed `min_samples` parameter to identify dense clusters and noise points.

## Data Preprocessing

The preprocessing stage includes:

- Loading and inspecting the dataset.
- Checking missing values and duplicate records.
- Separating numerical features from the class label.
- Applying StandardScaler to normalize feature scales.
- Using PCA to visualize the data in two dimensions.

PCA is used for visualization, while clustering is performed using the seven scaled features.

## Evaluation Metrics

The clustering methods are evaluated using:

- **Silhouette Score:** Higher values indicate better-separated clusters.
- **Davies-Bouldin Index:** Lower values indicate better clustering.
- **Calinski-Harabasz Index:** Higher values generally indicate better-defined clusters.
- **WCSS:** Measures the compactness of K-Means clusters.

Additional external evaluation metrics:

- Adjusted Rand Index (ARI)
- Normalized Mutual Information (NMI)

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data exploration and understanding.
2. Data cleaning and preprocessing.
3. Applying baseline K-Means clustering.
4. Optimizing K-Means using different optimization algorithms.
5. Applying Hierarchical Clustering and DBSCAN.
6. Evaluating and comparing clustering performance.

## How to Run the Project

1. Clone or download this repository.
2. Open the project notebooks using Jupyter Notebook or Google Colab.
3. Upload or provide the Seeds Dataset.
4. Run the notebooks in the appropriate project workflow order.
5. Review the clustering results and final comparison.

## Project Objective

The objective is to understand and compare different clustering techniques and optimization algorithms, analyze their performance using clustering evaluation metrics, and identify how different approaches affect clustering quality.

---

**Project:** Unsupervised Learning – Clustering Optimization  
**Dataset:** UCI Seeds Dataset
