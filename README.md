# Task 8: Clustering with K-Means

## Objective
Perform unsupervised learning to segment data into meaningful groups using the K-Means algorithm.

## Implementation Details
- **Elbow Method**: Used to determine the optimal number of clusters by plotting inertia against $K$.
- **Feature Scaling**: Applied standardization to ensure distance calculations were not biased by feature scales.
- **Evaluation**: Calculated the **Silhouette Score** to measure how similar an object is to its own cluster compared to others.

## Key Findings
- **Optimal Clusters**: Based on the Elbow plot, the optimal number of clusters was found to be 10.
- **Segmentation**: Successfully identified distinct groups (e.g., high income/high spending vs. low income/low spending).

## Citations
- **Dataset**: [Mall Customer Segmentation](https://www.kaggle.com/vjchoudhary7/customer-segmentation-tutorial-in-python).
- **Tools**: Scikit-learn (KMeans), Matplotlib, Seaborn.