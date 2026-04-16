# Spatio-Temporal Video Detectors and Descriptors
- Many image detectors and descriptors can be modified for video content,

## Space Time Interest Points
- Detect edges in three orthogonal directions in space and time.
- Spatio-temporal second moment matrix:
$$
\mu = g(x, y, t; \sigma_l^2, \tau_l^2) *
\begin{bmatrix}
	L_x^2 & L_xL_y & L_xL_t \\
	L_xL_y & L_y^2 & L_yL_t \\
	L_xL_t & L_yL_t & L_t^2
\end{bmatrix}
$$

- $g(x, y, t; \sigma_l^2, \tau_l^2)$ - window with spatial width $\sigma$ and temporal width $\tau$.
- Rule to determine spatio-temporal 'cornerness':
$$
H = det(\mu) - ktrace^3(\mu) = \lambda_1 \lambda_2 \lambda_3 - k(\lambda_1 + \lambda_2 + \lambda_3)^3
$$
- $\lambda_1, \lambda_2, \lambda_3$ are the eigenvalues of the **spatio-temporal** second moment matrix.
- To find the right size and speed for a video feature, the computer tries out many different $\sigma$'s and $\tau$'s. The pair that achieves the peak cornerness (the peak $H$ value) is the one the computer chooses as the official scale for that point.

# Motion Estimation with Optical Flow: Preliminaries
- The motion field describes 3D scene motion
- Here it is visualised via a projection of the 3D scene motion onto the image on the right.
![[MotionField.png]]

## Motion field and parallax
![[MotionFiledAndParallax.png]]

- The motion field is the realworld 3D scene motion
- In practice estimating the motion flow is not always possible.
- Optical flow is the **apparent** motion of the brightness patterns.
- Example of barber pole:
	- Motion flow of the barber pole expresses rotation of cylinder around a pole.
	- Optical flow of the barber pole expresses an upward motion.
- The basic idea of optical flow is to compute the velocity of apparent motion between two consecutive images
- ![[HamburgTaxiMotionFlowExample.png]]

## Applications of Optical Flow
- Motion-based Image Segmentation
	- Rigid objects have same motion pattern and can be segmented
- Video Compression
	- Predict new frames based on apparent flow
	- Store only differences between actual prediction and true movement.
- Global motion compensation (e.g. Reducing hand shake in camera video)
- Reconstruct 3D structure of the world from motion (structure from motion problem)
- Tracking of moving objects (e.g. Human body motion)
- Video mosaics
	- Stitch multiple views together into panorama

## Estimating optical flow
- Given two subsequent frames, we want to estimate the apparent **motion field** $u(x, y)$ and $v(x, y)$ between them.
- Key assumptions:
	- **Small motion:** points do not move very far.
		- Image measurements (e.g. brightness) in a small region remain the same although their location may change.
		- $I(x + u(x, y), y + v(x, y), t + 1) = I(x, y, t)$
	- **Spatial coherence:** points move like their neighbours.
		- Neighbouring points in the scene typically belong to the same surface and hence typically have similar 3D motions. Since they also project to nearby points in the image, we expect spatial coherence in the image flow.
	- **Brightness constancy:** projection of the same point looks the same in every frame.

### Simple Flow Estimation using brightness constancy constraint
- Discretize space of possible motions
- For each pixel, try al possible motions in pixel neighbourhood.
- Pick pixel that minimises the Sum of Squares Distance.
$$
E_{SSD}(u, v) = \sum_{(x, y) \in R}(I(x + u, y + v, t + 1) - I(x, y, t))^2
$$

- Problems of the simple approach:
	- Inefficient
	- Motions can only exist in discrete pixel space
	- Surface of $E_{SSD}$ is difficult to optimize over (non-convex).

### Linearizing brightness constancy constraint
- Brightness Constancy Equation:
$$
I(x, y, t - 1) = I(x + u(x, y), y + v(x, y), t)
$$
- Using Taylor expansion of the right hand side (approximated by a linear function):
$$
I(x, y, t - 1) \approx I(x, y, t) + I_x \cdot u(x, y) + I_y \cdot v(x, y) + I_t
$$
$$
I_y = \frac{\partial}{\partial y}I(x, y, t)
$$
- Rearranging: the linearised brightness constancy equation:
$$
I_x \cdot u + I_v \cdot v + I_t \approx 0
$$
- For each pixel, 1 equation, 2 unknowns.

![[SolveForUAndV1.png]]
![[SolveForUAndV2.png]]
![[SolveForUAndV3.png]]

# Horn and Schunk's Optical Flow Method
- If every point of the brightness pattern can move independently, we have little chance to recover the flow vector.
- So we expect neighbouring points on a moving object to have similar velocities.
- Then we can minimise the magnitude of the **gradient** of the optical flow.

## Finding u and v (Horn and Schunk's method)
- Need additional constraint to find parallel flow vector so minimise:
![[HornAndSchunkAdditionalConstraint.png]]
- Differentiate the constraint w.r.t u and v and then set to 0.
![[HornAndSchunkDifferentiate.png]]
- The main take home here is: to obtain a reasonable estimate for $u$ and $v$, we assume the constraint describes the shape of the possible solution space. To find the best solution, we need to find a peak in the result to 0 allows us to find a solution to u and v that satisfies this constraint.

### Used Derivative Masks
$$
I_x = 
\begin{bmatrix}
	-1 & 1 \\
	-1 & 1
\end{bmatrix} * I(t - 1) + 
\begin{bmatrix}
	-1 & 1 \\
	-1 & 1
\end{bmatrix} * I(t)
$$
$$
I_y = 
\begin{bmatrix}
	-1 & -1 \\
	1 & 1
\end{bmatrix} * I(t - 1) +
\begin{bmatrix}
	-1 & -1 \\
	1 & 1
\end{bmatrix} * I(t)
$$
$$
I_t = 
\begin{bmatrix}
	-1 & -1 \\
	-1 & -1
\end{bmatrix} * I(t - 1) + 
\begin{bmatrix}
	1 & 1 \\
	1 & 1
\end{bmatrix} * I(t)
$$
$$
u_{xx} + u_{yy} = u - u_{av} =
\begin{bmatrix}
	0 & -\frac{1}{4} & 0 \\
	-\frac{1}{4} & 1 & -\frac{1}{4} \\
	0 & -\frac{1}{4} & 0
\end{bmatrix} * u
$$
- The matrix above is the Laplacian Mask.
- The main point here is that the filters and equations in the subsequent slides can be literally copied and pasted to make the actual implementation of this method. It is that simple.
- What I got from the slides:
$$
u_{av}(x, y) = \frac{1}{4}(u_{\text{left}} + u_{\text{right}} + u_{\text{up}} + u_{\text{down}})
$$
![[HornAndSchunkPseudoCode.png]]
- The main thing to take away from this slide is that by applying the two equations shown over and over, you will eventually reach a solution for u and v. To do that, of course, u and v must be defined in terms of itself in a previous iteration. That is done by $u_{av}$, which is an average of the neighbouring pixels.

# The Aperture Problem
- A fundamental ambiguity in visual motion perception where the movement direction of an object's edge cannot be uniquely determined when viewed through a small, localized, or moving aperture.
![[ApertureProblemExample1.png]]
![[ApertureProblemExample2.png]]
