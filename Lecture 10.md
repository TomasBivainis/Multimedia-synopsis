# Preliminaries on Corner Detection (Moravec's Corner Detection Operator)
- We should easily recognize the point by looking through a small window.
- Shifting a window in any direction should give a large change in intensity.
![[CornerDetectionBasiIdea.png]]

- Change in appearance of window $w(x, y)$ for the shift $[u, v]$:
$$
E(u, v) = \sum_{x,y}w(x,y)[I(x+u, y+v) - I(x,y)]^2
$$

- $w(x, y)$ - window function
- $I(x + u, y + v)$ - shifted intensity
- $I(x, y)$ - intensity

- The window function can be:
	- 1 in window, 0 outside
	- Gaussian

## Summary of Moravec's Corner Detection Operator (E(u, v))
- Corner is found to be minimum of $E(u, v)$ in the 4 possible directions that u, v could be shifted $(1, 0), (0, -1), (0, 1), (-1, 0)$.
- Edge is observed when shifts along edge have small E(u, v) and shifts perpendicular to edge have high E(u, v).
	- Minimum in 4 directions has small minimum E(u, v).
- When Corner is observed
	- Minimum in all 4 directions has high minimum E(u, v).
- Con: Only considers 4  possible directions shift.

# Harris Corner Detector
- Change in appearance of window $w(x, y)$ for the shift $[u, v]$:
$$
E(u, v) = \sum_{x,y}w(x,y)[I(x + u, y + v) - I(x, y)]^2
$$
- We want to find out how this function behaves for small shifts; i.e. small values of u and v.
- Local quadratic approximation of $E(u, v)$ in the neighborhood of $(0, 0)$ is given by the second-order Taylor expansion:
$$
E(u, v) \approx E(0, 0) + 
\begin{bmatrix}
u & v
\end{bmatrix}
\begin{bmatrix}
E_u(0,0) \\
E_v(0, 0)
\end{bmatrix} + \frac{1}{2}
\begin{bmatrix}
u & v
\end{bmatrix}
\begin{bmatrix}
E_{uu}(0, 0) & E_{uv}(0, 0) \\
E_{uv}(0, 0) & E_{vv}(0, 0)
\end{bmatrix}
\begin{bmatrix}
u \\
v
\end{bmatrix}
$$

- $E_u(0, 0)$ - first derivative with respect to $u$.
- $E_{u, u}(0, 0)$ - second derivative with respect to $u$.
- $E_{uv}(0, 0)$ - partial derivative with respect to $u$ and $v$.

$$
E_u(u, v) = \sum_{x,y}2w(x,y)[I(x + u, y + v) - I(x, y)]I_x(x + u, y + v)
$$
$$
E_{uu}(u, v) = \sum_{x,y}2w(x,y)I_x(x + u, y + v)I_x(x + u, y + v) + \sum_{x,y}2w(x,y)[I(x + u, y + v) - I(x, y)]I_{xx}(x + u, y + v)
$$
$$
E_{uv}(u, v) = \sum_{x,y}2w(x,y)I_y(x + u, y + v)I_x(x + u, y + v) + \sum_{x,y}2w(x,y)[I(x + u, y + v) - I(x, y)]I_{xy}(x + u, y + v)
$$

- Then calculate all needed $E(0, 0)$:
$$
E(0, 0) = 0
$$
$$
E_u(0, 0) = 0
$$
$$
E_v(0, 0) = 0
$$
$$
E_{uu}(0, 0) = \sum_{x,y}2w(x,y)I_x(x, y)I_x(x, y)
$$
$$
E_{vv}(0, 0) = \sum_{x,y}2w(x,y)I_y(x, y)I_y(x, y)
$$
$$
E_{uv}(0, 0) = \sum_{x,y}2w(x,y)I_y(x, y)I_x(x, y)
$$

- Second-order Taylor expansion of $E(u,v)$ about $(0, 0)$:
$$
E(u, v) \approx 
\begin{bmatrix}
u & v
\end{bmatrix}
\begin{bmatrix}
\sum_{x,y}w(x, y)I_x^2(x, y) & \sum_{x,y}w(x, y)I_x(x, y)I_y(x, y) \\
\sum_{x,y}w(x, y)I_x(x, y)I_y(x, y) & \sum_{x,y}w(x, y)I_y^2(x, y)
\end{bmatrix}
\begin{bmatrix}
u \\
v
\end{bmatrix}
$$

- The quadratic approximation simplifies to:
$$
E(u, v) \approx 
\begin{bmatrix}
u & v
\end{bmatrix}
M
\begin{bmatrix}
u \\
v
\end{bmatrix}
$$
where $M$ is a second moment matrix computed from image derivatives:
$$
M = \sum_{x,y}x(x, y)
\begin{bmatrix}
I^2_x & I_xI_y \\
I_xI_y & I_y^2
\end{bmatrix}
$$
$$
M = 
\begin{bmatrix}
\sum I^2_x & \sum I_xI_y \\
\sum I_xI_y & \sum I_y^2
\end{bmatrix} = 
\sum
\begin{bmatrix}
I_x \\
I_y
\end{bmatrix}
\begin{bmatrix}
I_x & I_y 
\end{bmatrix} = 
\sum \nabla I (\nabla I)^T
$$

## Interpreting the Second Moment Matrix
- First, consider the axis-aligned case (gradients are either horizontal or vertical)
$$
M = 
\begin{bmatrix}
\sum I^2_x & \sum I_xI_y \\
\sum I_xI_y & \sum I_y^2
\end{bmatrix} = 
\begin{bmatrix}
	\lambda_1 & 0 \\
	0 & \lambda_2
\end{bmatrix}
$$
- If either $\lambda$ value is close to $0$, then this is not a corner, so look for locations where both are large.

## Eigenvectors and eigenvalues
- We can rewrite the equation of the system in terms of its eigenvector as
![[ToyExampleEigenvectors.png]]

# The eigen decomposition of the second moment matrix
- Consider a horizontal "slice" of $E(u, v)$: $\begin{bmatrix} u & v \end{bmatrix} M \begin{bmatrix} u \\ v \end{bmatrix} = \text{const}$.
- This is the equation of an ellipse where M is its **covariance.**
- Rewriting M in terms of its eigenvectors and eigenvalues:
$$
M = Q^{-1}
\begin{bmatrix}
	\lambda_1 & 0 \\
	0 & \lambda_2
\end{bmatrix}
Q
$$
- The axis lengths of the ellipse are determined by the eigenvalues and the principal orientation are determined by $Q$.
![[EigenEllipse.png]]

## Visualization of second moment matrices
- Each ellipse shows 2 principal directions of variation of the second moment matrix of image patch. The angle of the ellipse is determined by the corresponding eigenvectors.
![[VisualizationOfSecondMomentMatrices.png]]

## Interpreting the eigenvalues
![[InterpretingTheEigenvalues.png]]
![[RScore.png]]
- Instead of finding the eigenvalues, you can just calculate the R score directly with the $M$ matrix. If:
$$
M = 
\begin{bmatrix}
	A & B \\
	B & C
\end{bmatrix}
$$
then
$$
det(M) = AC - B^2
$$
$$
trace(M) = A + C
$$
so
$$
R = AC - B^2 - \alpha (A + C)^2
$$
![[AnotherCornerResponseFunction.png]]

# Steps to detect Harris Corners
1. Compute $M$ matrix for image window surrounding each pixel to get its cornerness score.
2. Find points with large corner response (f or R > threshold)
3. Take the points of local maxima, i.e., perform non-maximum suppression.

# Properties of the Harris Corner Detector
- Derivatives and window function are shift-invariant (for small shifts within the region of interest)
	- **Corner location** is covariant w.r.t. image translation.
- Second moment ellipse rotates but its shape (i.e. eigenvalues) remains the same inside window (rotation invariance)
	- **Corner location** is covariant w.r.t. rotation of the image.
- **Corner location** is not covariant to scaling! (this is where SIFT (scale invariant feature transform) comes in)

# Matching Harris Keypoints
- Match Local grey-level image patch (n x n pixel patch) around corner point.
- Some possible distance measures between 2 image patches:
$$
c(I_1, I_2) = \sum_x f(I_1(x), I_2(x))
$$
	- cross correlation: dot product of row or column concatenated patches $f(I_1, I_2) = I_1 I_2 \rightarrow c(I_1, I_2) = I_1 \cdot I_2$
	- sum of squared difference $f(I_1, I_2) = (I_1 - I_2)^2$
	- normalised cross correlation: Mean $\mu_1$ and standard deviation $\sigma_1$ computed from $I_1$.
$$
ncc(I_1, I_2) = \frac{1}{n - 1} \sum_x \frac{(I_1(x) - \mu_1)}{\sigma_1} \cdot \frac{(I_2(x) - \mu_2)}{\sigma_2}
$$