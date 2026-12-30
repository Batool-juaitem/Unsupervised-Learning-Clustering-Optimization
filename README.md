Unsupervised Learning: K-Means Clustering

Project Overview

This project focuses on Unsupervised Learning using the Seeds Dataset and applies the K-Means clustering algorithm to group similar data points based on their features.

The main goal is to explore the dataset, preprocess the data, apply K-Means clustering, and evaluate the clustering results using different performance metrics.

Dataset

The project uses the Seeds Dataset from the UCI Machine Learning Repository.

* Number of samples: 210
* Number of features: 7 numerical features
* Number of classes: 3
* Samples per class: 70

The dataset contains measurements of wheat kernels:

* Area
* Perimeter
* Compactness
* Kernel Length
* Kernel Width
* Asymmetry Coefficient
* Kernel Groove Length

The class label is not used during the clustering process because this project focuses on Unsupervised Learning.

Dataset source: UCI Seeds Dataset

Project Objectives

* Explore and understand the Seeds Dataset.
* Perform data preprocessing and feature scaling.
* Apply the K-Means clustering algorithm.
* Group similar data points into clusters.
* Evaluate clustering performance using different metrics.
* Visualize the clustering results.

Data Preprocessing

The preprocessing stage includes:

1. Loading the Seeds Dataset.
2. Assigning column names.
3. Separating the numerical features from the class label.
4. Applying StandardScaler to scale the features.
5. Using PCA to reduce the data to two dimensions for visualization.

Note: PCA is used for visualization only. K-Means clustering uses all seven scaled features.

K-Means Clustering

K-Means is an Unsupervised Learning algorithm that divides data points into a predefined number of clusters.

The algorithm works by:

1. Initializing the cluster centroids.
2. Assigning each data point to its nearest centroid.
3. Updating each centroid based on the mean of its assigned points.
4. Repeating the assignment and update steps until the centroids stabilize or the maximum number of iterations is reached.

Main parameters:

* Number of clusters (K): 3
* Random State: 42

Evaluation Metrics

The clustering performance is evaluated using:

Metric	Purpose	Better Result
WCSS	Measures the sum of squared distances between data points and their assigned centroids.	Lower
Silhouette Score	Measures cluster compactness and separation.	Higher
Davies-Bouldin Index	Measures similarity between clusters.	Lower
Calinski-Harabasz Index	Measures the separation between clusters compared to their internal dispersion.	Higher

Visualizations

The project includes:

* PCA scatter plots to visualize the clusters.
* Cluster centroid visualization.
* WCSS results to examine clustering compactness.

Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Jupyter Notebook

Conclusion

This project demonstrates the application of K-Means clustering on the Seeds Dataset. It covers data exploration, preprocessing, clustering, evaluation, and visualization to understand how Unsupervised Learning can identify patterns and group similar data points.
