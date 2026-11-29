# The curse of dimensionality
**The Curse of Dimensionality & Dimensionality Reduction**
- Why High Dimensions Break Intuition
When data has many features (dimensions), geometric intuition from 2D or 3D stops working:
- Distance concentration: In high-dimensional spaces, pairwise distances between points become nearly indistinguishable. When the ratio between the farthest and nearest neighbor approaches $1$, distance-based methods (such as k-nearest neighbors) lose contrast.
- Corners hold the volume: A $d$-dimensional hypercube has $2^d$ corners. As $d$ grows, the volume near the center shrinks relative to the outer corners and edges, leaving interior regions sparse.
- Data sparsity: Keeping sample density constant across dimensions scales exponentially. Moving from $2$ dimensions to $20$ dimensions requires on the order of $10^{18}$ times as much data if you sample a grid at fixed resolution.
# Principal Component Analysis (PCA)
PCA is a linear projection method that rotates the coordinate axes toward directions of maximum variance:
1. Center the data: Subtract each feature's mean so the cloud sits around the origin.
2. Compute covariance: Measure how pairs of features vary together in a covariance matrix.
3. Eigendecomposition: Find orthogonal directions (eigenvectors) and variance magnitudes (eigenvalues) of the covariance matrix. Because a covariance matrix is symmetric and positive semi-definite, real non-negative eigenvalues and orthogonal eigenvectors are guaranteed.
4. Sort by eigenvalue: Order components from largest variance (PC1) to smallest (PC2, PC3, ...).
5. Project: Keep the top $k$ eigenvectors and project data onto them, discarding lower-variance directions.
Choosing $k$: Use a variance threshold (such as $0.90$ to $0.95$ cumulative explained variance), look for an "elbow" where gains flatten, or tune $k$ by downstream model validation score.

# t-SNE vs. UMAP (Non-Linear Visualization)
Unlike PCA, t-SNE and UMAP are primarily used to visualize high-dimensional structure in 2D or 3D:
- t-SNE (t-Distributed Stochastic Neighbor Embedding): Converts pairwise distances in high dimensions into neighborhood probabilities and matches them in low dimensions. It excels at local clusters, is non-linear and stochastic (seed-dependent), uses perplexity (roughly effective neighborhood size, often $5$ to $50$), treats inter-cluster distances in the plot cautiously, and has quadratic time complexity in naive form.
- UMAP (Uniform Manifold Approximation and Projection): Builds a weighted nearest-neighbor graph ("fuzzy topological representation") and optimizes a low-dimensional layout to preserve it. It typically runs faster via approximate nearest neighbors, preserves more global arrangement between clusters than t-SNE, and relies on n_neighbors (local vs. global balance) and min_dist (cluster tightness).

# When to Use Which (Decision Matrix)
-  PCA: Best for model preprocessing, compression, and fast linear exploration on large datasets. It preserves global variance and runs quickly on millions of samples.
- t-SNE: Best for 2D visualization of local neighborhoods (clusters), typically on smaller datasets (often under $10{,}000$ samples) due to speed limits.
- UMAP: Best for 2D visualization at larger scale when you want both local clusters and some global arrangement between clusters.
- Practical rule: Use PCA before training models or compressing data; use t-SNE or UMAP when making 2D visual plots.
# Kernel PCA (Nonlinear Manifolds)
Standard PCA only rotates and projects linear axes. On concentric circles in 2D, any straight line or linear projection mixes the inner and outer rings together.
- Kernel trick: Computes inner products in a higher-dimensional feature space using a kernel function $k(\mathbf{x}_i, \mathbf{x}_j)$, avoiding explicit high-dimensional coordinates.
# Algorithm:
1. Build the $n \times n$ kernel matrix $K$ with entries $K_{ij} = k(\mathbf{x}_i, \mathbf{x}_j)$.
2. Center $K$ in the feature space so features have zero mean there.
3. Eigendecompose the centered kernel matrix.
4. Scale top eigenvectors (typically by $1/\sqrt{\lambda}$ for unit-variance projections in feature space; your notes write 1/eigenvalue shorthand).
# Trade-offs vs. Standard PCA:
- Kernel PCA handles nonlinear structure (such as concentric circles with an RBF kernel), but building and decomposing an $n \times n$ matrix is slower and memory-heavy for large $n$, lacks direct feature-level interpretability, and requires approximate pre-image methods for exact reconstruction.
# Reconstruction Error & Anomaly Detection
- After reducing data from $d$ dimensions to $k$ dimensions and projecting back to $\hat{X}$:
- Reconstruction error: Measures information lost during compression using Mean Squared Error (MSE) between original centered data $X$ and reconstructed data $\hat{X}$.
- Variance link: For standard PCA, the fraction of total variance lost equals the sum of eigenvalues of the dropped components divided by the sum of all eigenvalues.
- Anomaly detection: Normal samples lie closer to the learned principal subspace and have low reconstruction error; unusual or faulty samples deviate strongly and produce high reconstruction error, making reconstruction error useful for outlier/anomaly detection in production.
