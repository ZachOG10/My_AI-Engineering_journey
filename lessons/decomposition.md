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

# SVD for Noise Reduction (Signal Subspace vs. Noise Floor)
**Why Truncation Removes Noise**
Suppose a true data matrix $S$ has low rank (say rank $2$), meaning its energy sits in two dominant modes, while an additive noise matrix $E$ spreads small fluctuations across all directions:
$$A_{\text{noisy}} = S + E$$
- If $S$ alone has singular values $[20,\; 10,\; 0,\; 0,\; 0]$, the true signal lives strictly in the first two singular vectors.
- Adding small random noise $E$ perturbs every singular value upward slightly—producing, say, $[20.1,\; 10.2,\; 0.8,\; 0.7,\; 0.6]$.
- Notice the spectral gap between $\sigma_2 \approx 10.2$ and $\sigma_3 \approx 0.8$. Components $3$ through $5$ represent the noise floor.
- Keeping $k = 2$ reconstructs $A_2 = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T$, dropping the low-energy noise tail while retaining the primary structure. If noise is heavy enough to overlap with weaker true signal modes, choosing $k$ becomes a trade-off between discarding noise and losing subtle signal.
# Pseudoinverse via SVD and Least-Squares Walkthrough
**Numerical Walkthrough: Solving an Overdetermined System**
Consider three linear equations in two unknowns ($Ax = b$, where $A$ is $3 \times 2$ and $b$ is $3 \times 1$):

$$A = \begin{bmatrix} 1 & 1 \\ 2 & 1 \\ 3 & 1 \end{bmatrix}, \qquad x = \begin{bmatrix} x_1 \\ x_2 \end{bmatrix}, \qquad b = \begin{bmatrix} 3 \\ 5 \\ 6 \end{bmatrix}$$

There is no exact solution because the third row demands $3x_1 + x_2 = 6$, whereas the first two imply $x_1 = 2$ and $x_2 = 1$ (which would give $3(2) + 1 = 7 \ne 6$).
**Compute $A^T A$ ("A transpose times A", a $2 \times 2$ matrix):**
$$A^T A = \begin{bmatrix} 1 & 2 & 3 \\ 1 & 1 & 1 \end{bmatrix} \begin{bmatrix} 1 & 1 \\ 2 & 1 \\ 3 & 1 \end{bmatrix} = \begin{bmatrix} 14 & 6 \\ 6 & 3 \end{bmatrix}$$

- Eigenvalues of $A^T A$ (which equal $\sigma_i^2$):
Solve $\det(A^T A - \lambda I) = (14 - \lambda)(3 - \lambda) - 36 = \lambda^2 - 17\lambda + 6 = 0$.
Using the quadratic formula $\lambda = \frac{17 \pm \sqrt{289 - 24}}{2} = \frac{17 \pm \sqrt{265}}{2} \approx \frac{17 \pm 16.2788}{2}$:

- $\lambda_1 \approx 16.6394 \implies \sigma_1 = \sqrt{\lambda_1} \approx 4.0791$
- $\lambda_2 \approx 0.3606 \implies \sigma_2 = \sqrt{\lambda_2} \approx 0.6005$
**Compute $A^T b$ ("A transpose times b"):**
$$A^T b = \begin{bmatrix} 1 & 2 & 3 \\ 1 & 1 & 1 \end{bmatrix} \begin{bmatrix} 3 \\ 5 \\ 6 \end{bmatrix} = \begin{bmatrix} 3 + 10 + 18 \\ 3 + 5 + 6 \end{bmatrix} = \begin{bmatrix} 31 \\ 14 \end{bmatrix}$$

- Solve $(A^T A)\hat{x} = A^T b$:
$$\begin{aligned} 14\hat{x}_1 + 6\hat{x}_2 &= 31 \\ 6\hat{x}_1 + 3\hat{x}_2 &= 14 \end{aligned}$$
From the second equation, $\hat{x}_2 = \frac{14 - 6\hat{x}_1}{3}$. Substitute into the first:
$$14\hat{x}_1 + 6\left(\frac{14 - 6\hat{x}_1}{3}\right) = 31 \implies 14\hat{x}_1 + 28 - 12\hat{x}_1 = 31 \implies 2\hat{x}_1 = 3 \implies \hat{x}_1 = 1.5$$
Then $\hat{x}_2 = \frac{14 - 6(1.5)}{3} = \frac{5}{3} \approx 1.6667$.
**Check the residuals:**
- Row 1: $1(1.5) + 1(1.6667) = 3.1667$ (residual $+0.1667$)
- Row 2: $2(1.5) + 1(1.6667) = 4.6667$ (residual $-0.3333$)
- Row 3: $3(1.5) + 1(1.6667) = 6.1667$ (residual $+0.1667$)
- Sum of squared residuals: $0.1667^2 + (-0.3333)^2 + 0.1667^2 = \frac{1}{36} + \frac{4}{36} + \frac{1}{36} = \frac{6}{36} = \frac{1}{6} \approx 0.1667$. Any other $(x_1, x_2)$ gives a strictly larger sum of squared errors. Using $\hat{x} = A^+ b = V \Sigma^+ U^T b$ reaches this exact same least-squares solution without explicitly inverting $A^T A$.

# Numerical Stability Advantages and Condition Numbers
**Why Forming $A^T A$ Hurts Precision**
In floating-point arithmetic (such as float32 with roughly $7$ decimal digits of precision or float64 with roughly $15\text{–}17$ decimal digits):
- A small perturbation $\delta b$ in right-hand side $b$ or rounding error in arithmetic can be amplified in the solution $\hat{x}$ by up to a factor proportional to $\kappa(A)$ in direct SVD/QR methods, or $\kappa(A)^2$ when solving normal equations via $A^T A$.
- Suppose a matrix has singular values $\sigma_1 = 1000$, $\sigma_2 = 1$, and $\sigma_3 = 0.001$:
$\kappa(A) = \frac{1000}{0.001} = 10^6$.
Eigenvalues of $A^T A$ are $\sigma_1^2 = 10^6$, $\sigma_2^2 = 1$, and $\sigma_3^2 = 10^{-6}$, giving $\kappa(A^T A) = \frac{10^6}{10^{-6}} = 10^{12}$.
- In float32 (machine epsilon $\epsilon \approx 1.19 \times 10^{-7}$), a condition number of $10^{12}$ exceeds $1/\epsilon$, meaning small rounding errors can completely swamp the smallest mode before you even invert anything.
- Direct SVD algorithms (such as Golub–Kahan bidiagonalization or divide-and-conquer SVD) operate on $A$ directly using orthogonal transformations, avoiding the squaring of $\kappa(A)$ at the matrix-multiplication stage.
# Connection Between SVD and PCA
**Step-by-Step Equivalence**
- Take the SVD of the centered data matrix $X$ ($n \times p$):
$$X = U \Sigma V^T$$
- Plug this into the sample covariance formula $C = \frac{1}{n - 1} X^T X$:
$$C = \frac{1}{n - 1} (U \Sigma V^T)^T (U \Sigma V^T) = \frac{1}{n - 1} V \Sigma^T U^T U \Sigma V^T$$

- Because $U$ has orthonormal columns ($U^T U = I$) and $\Sigma^T \Sigma$ is diagonal with entries $\sigma_i^2$ (for $i \le \min(n, p)$):
$$C = V \left(\frac{1}{n - 1} \Sigma^2\right) V^T$$

This matches the eigendecomposition $C = V \Lambda V^T$ of the symmetric covariance matrix $C$:
- The columns of $V$ (the right singular vectors of $X$) are the principal component directions (eigenvectors of $C$).
- The $i$-th explained variance is $\lambda_i = \frac{\sigma_i^2}{n - 1}$.
- Projecting centered samples onto the top $k$ principal axes gives the scores matrix $T_k = X V_k = U_k \Sigma_k$, showing that PCA projection and rank-$k$ SVD reconstruction are two views of the exact same linear algebra.