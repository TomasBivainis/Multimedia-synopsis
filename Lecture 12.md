# Lucas and Kanade's Optical Flow Method
## Solving the aperture problem
- Use a larger path -> more equations to solve simultaneously
- **Spatial coherence constraint:** assume the pixel's neighbours all move with the same $(u, v)$
	- If we use a 5x5 window, that gives us 25 equations per pixel
	- Solvable! 25 constraints with 2 unknowns (u and v)
$$
\begin{bmatrix}
	I_x(\textbf{p}_1) & I_y(\textbf{p}_1) \\
	I_x(\textbf{p}_2) & I_y(\textbf{p}_2) \\
	\vdots & \vdots \\
	I_x(\textbf{p}_{25}) & I_y(\textbf{p}_{25})
\end{bmatrix}
\begin{bmatrix}
	u \\
	v
\end{bmatrix} = -
\begin{bmatrix}
	I_t(\textbf{p}_1) \\
	I_t(\textbf{p}_2) \\
	\vdots \\
	I_t(\textbf{p}_{25})
\end{bmatrix}
$$
- The systems of equations is now written in matrix form for easier manipulation.
- We have a Least squares problem (minimise the SSD)
- The form of the formula is $Ad=b$.
- The system is not invertible if A is not square (the first matrix of $I_x$ and $I_y$).
- It can be made square by multiplying both sides by the transpose of A, which lead to a 2x2 matrix. This is called a pseudo inversion: $(A^TA)d=A^Tb$ 
$$
\begin{bmatrix}
	\sum I_x I_x & \sum I_x I_y \\
	\sum I_x I_y & \sum I_y I_y
\end{bmatrix}
\begin{bmatrix}
	u \\
	v
\end{bmatrix} = -
\begin{bmatrix}
	\sum I_x I_t \\
	\sum I_y I_t
\end{bmatrix}
$$
- The summations are over all pixels in window.

## Conditions for solvable solution
- Optimal $(u, v)$ is computed via the inverse of $A^TA$
- $A^TA$ should be invertible
	- Matrix is symmetric with only positive eigenvalues
- $A^TA$ should not be too small due to noise:
	- eigenvalues $\lambda_1$ and $\lambda_2$ of $A^TA$ should not be too small
- $A^TA$ should be well-conditioned:
	- $\frac{\lambda_1}{\lambda_2}$ should not be too large ($\lambda_1$ = larger eigenvalue)
- The eigenvector associated with the largest eigenvalue points in the direction of fastest intensity change, and the other eigenvector is orthogonal to it.

## Interpreting the eigenvalues
![[LucasKanadeInterpretingEigenvalues.png]]

## Pros and Cons
- Advantages:
	- Using larger patches overcomes aperture problem
	- Using larger patches with more constraints on $u$ and $v$ lead to a solvable solution
- Errors when:
	- Brightness constancy assumption is not satisfied
	- Motion is not small
	- Spatial coherence is violated
		- Patch to big? What is the right size?

# Extending Lucas and Kanade's Optical Flow Method with Pyramids
- If the motion is not small enough - reduce the resolution.
- Use $u$ and $v$ calculated from lower resolution frames to predict the movement in the same upper resolution frames. Then run L-K (Lucas and Kanade's) flow to correct.
![[LucasAndKanadePyramid.png]]

## Iterative refinement
1. Initialize $(u, v) = (0, 0)$
2. Compute $(u, v)$ by
$$
\begin{bmatrix}
	\sum I_x I_x & \sum I_x I_y \\
	\sum I_x I_y & \sum I_y I_y
\end{bmatrix}
\begin{bmatrix}
	u \\
	v
\end{bmatrix} = -
\begin{bmatrix}
	\sum I_x I_t \\
	\sum I_y I_t	
\end{bmatrix}
$$
	- $\begin{bmatrix} \sum I_x I_x & \sum I_x I_y \\ \sum I_x I_y & \sum I_y I_y \end{bmatrix}$ - $2^{nd}$ moment matrix for feature patch in first image
	- $\begin{bmatrix} u \\ v \end{bmatrix}$ - displacement
	- $-\begin{bmatrix} \sum I_x I_t \\ \sum I_y I_t \end{bmatrix}$ - After first iteration, $I_t = I(x, y, t - 1) - I(x + u, y + v, t)$
3. Shift window by $(u, v)$
4. Repeat steps 2-3 until small change
	1. Only $I_t$ changes per iteration

# Spatio-Temporal Video Descriptor using Optical Flow
## Histogram of Optical Flow (HOF)
- 4 OF (Optical Flow) direction bins + 1 bin for no motion.
- Everything else is the same as HoG (as far as I understand)

# Local Binary Patterns (LBP)
- LBP (Local Binary Patterns) describes texture by comparing a pixel to its neighbours and encoding the result as a binary number.
$$
s(x) = 
\begin{cases}
	1 & if & P_x \geq C \\
	0 & & otherwise
\end{cases}
$$
$$
LBP = \sum_{x \in 1,8} s(x)2^{x - 1}
$$
![[LBPExample.png]]
- Important properties:
	- Contrast Invariant
	- Shift Invariant
	- Computational Simplicity

- Compute contrast as difference between average pixel intensities greater than center intensity minus average intensities less than center.
$$
C = \frac{\text{sum of intensities greater than center intensity}}{\text{number of intensities greater than center intensity}} - \frac{\text{sum of intensities less than center intensity}}{\text{number of intensities less than center intensity}}
$$

## Descriptor
- Build a histogram of LBP codes over a region.
- The histogram describes the texture of the image.
- The feature vector.

## Generic Form of LBP
- Not constrained by pixel grid
- Multi-scale
- Usually interpolate rather than just nearest pixel values
![[GenericLBPExample1.png]]
![[GenericLBPExample2.png]]

## Rotation Invariant LBP Codes
- Shift the code to achieve the lowest resulting code value
$$
LBP_R(P, R) = min\{ROR(\sum_{i \in 1, P}s(x(i))2^{i-1})\}
$$
- $ROR$ - Circular shift function
- $R$ - radius
- $P$ - number of points

## Using LBP as Region Sensitive Image Features
- Researches in facial expressions analysis found dividing the face up into blocks was more appropriate. This is because the histogram of the whole image loses spatial information. Computing LBP histograms for specific blocks preserves where the texture occurs.

## Uniform LBP Codes
- Basic features (only 8 patterns)
	- Has at most 2 "0-1" or "1-0" transitions.
	- 1-7 show lines of varying curvature (1: end of a point; 2: sharp point; 4: edge; etc.) 
- Non uniform binary patterns
	- Has more than 2 transitions, therefore many more combinations.

- Transition count:
$$
U(LBP_S(P, R)) = |s(x(0)) - s(x(P))| + \sum_{i \in 1, P - 1} |s(x(i)) - s(x(i + 1))|
$$
$$
LBP_U(P, R) = 
\begin{cases}
	\sum_{i \in 1, P} s(x(i)) & if & U < 3 \\
	N & & otherwise
\end{cases}
$$

# Using LBP to describe Spatio-Temporal Volumes
- **Spatio-temporal volume:** a three dimensional volume represented with respect to $x$ ,$y$ (image plane), and $t$ (time).

## LBP-TOP
- Extension of Local Binary Patterns to Time.
- Concatenate LBP histograms in XY, XT, YT.
- Three Orthogonal Plane (TOP).
- In practice, radii in three planes can be different.
![[LBPTOPExample.png]]