# Singular Value Decomposition
**What SVD does geometrically**
Singular Value Decomposition (SVD) breaks any matrix $A$ of size $m \times n$ into three simpler operations: a rotation, a stretch (or compression) along orthogonal axes, and another rotation. In machine learning, this decomposition turns raw matrices—images, user ratings, or word counts—into ordered layers of dominant patterns and noise.
# An input vector set (shown as a unit circle/sphere) undergoes three sequential actions:
- $V^T$ aligns the input directions ($v_1, v_2$) with the standard coordinate axes.
- $\Sigma$ stretches or shrinks along those axes by the singular values ($\sigma_1, \sigma_2$).
- $U$ rotates the stretched shape into its final orientation in the output space along left singular vectors ($u_1, u_2$).
# Coordinate-by-Coordinate Action
For each index $i$ from $1$ to $r$:
$$A v_i = \sigma_i u_i$$
Read this as: multiplying matrix $A$ by input unit vector $v_i$ produces output vector $u_i$ scaled by $\sigma_i$. If $\sigma_i = 0$, that input direction is collapsed to zero by $A$.
# Outer Product Form and Eigendecomposition
**Outer Product Sum**
- Expanding $U \Sigma V^T$ gives a sum of $r$ rank-1 matrices (each formed by an outer product $u_i v_i^T$, an $m \times n$ matrix):
$$A = \sum_{i=1}^{r} \sigma_i u_i v_i^T = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T + \dots + \sigma_r u_r v_r^T$$
The first term ($\sigma_1 u_1 v_1^T$) carries the largest energy/variance; later terms add progressively finer structure.
# Connection to Eigendecomposition
Multiplying $A$ by its transpose reveals how SVD relates to eigenvalues and eigenvectors:
$$A^T A = (U \Sigma V^T)^T (U \Sigma V^T) = V \Sigma^T U^T U \Sigma V^T = V (\Sigma^T \Sigma) V^T$$
$$A A^T = (U \Sigma V^T)(U \Sigma V^T)^T = U \Sigma V^T V \Sigma^T U^T = U (\Sigma \Sigma^T) U^T$$
- Because $U^T U = I$ and $V^T V = I$, those middle terms cancel out.
- The diagonal entries of $\Sigma^T \Sigma$ and $\Sigma \Sigma^T$ are $\sigma_i^2$.
- Therefore, the columns of $V$ are eigenvectors of $A^T A$, the columns of $U$ are eigenvectors of $A A^T$, and each $\sigma_i$ is $\sqrt{\lambda_i}$ where $\lambda_i$ is a non-zero eigenvalue of $A^T A$ (or $A A^T$).
- In numerical code, computing eigendecomposition of $A^T A$ explicitly is often avoided because forming $A^T A$ squares the condition number (ratio of largest to smallest singular value), risking rounding error. Direct SVD algorithms compute $\sigma_i$ more accurately. When $A$ is symmetric and positive semi-definite, SVD and eigendecomposition coincide.
# Truncated SVD and Low-Rank Approximation
Keeping only the top $k$ singular values and vectors (where $k < r$) gives the rank-$k$ truncated SVD: $$A_k = U_k \Sigma_k V_k^T$$
- $U_k$ has shape $m \times k$ (first $k$ columns of $U$).
- $\Sigma_k$ is $k \times k$ (top-left $k \times k$ block of $\Sigma$).
- $V_k^T$ has shape $k \times n$ (first $k$ rows of $V^T$).
By the Eckart–Young–Mirsky theorem, $A_k$ is the closest possible rank-$k$ matrix to $A$ measured in either:
Spectral norm (largest singular value of the error matrix $A - A_k$): $\Vert{}A - A_k\Vert{}_2 = \sigma_{k+1}$.
Frobenius norm (square root of the sum of squared entry differences): $\Vert{}A - A_k\Vert{}_F = \sqrt{\sum_{i=k+1}^{r} \sigma_i^2}$
