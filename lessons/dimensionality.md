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
