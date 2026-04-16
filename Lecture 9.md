# Temporal Templates
## Temporal Difference Image
- For an image $I$, the temporal difference image is the subtraction of one image from the other:
$$
\hat{I_{xy}} = I_{xy}^{t-1} - I_{xy}^{t}
$$
- Typically, this is expressed as a thresholded difference:
$$
\hat{I_{xy}} = 
\begin{cases}
	1 & \text{if} & (I_{xy}^{t-1} - I_{xy}^{t}) > \beta \\
	0 & & \text{otherwise}
\end{cases}
$$
- Also known as "frame subtraction", "difference image"...
- To quantify movement per frame, take a sum over the white pixels per frame.


## Motion History Image
- Extension of thresholded temporal difference image where the movement of multiple frames is accumulated with a decay alpha
$$
MHI_{xy}^{t} = \hat{I^t_{xy}} + \alpha MHI^{t-1}_{xy} \
$$
$$
\text{where} \hspace{0.2cm} \hat{I_{xy}} = 
\begin{cases}
	1 & \text{if} & (I_{xy}^{t-1} - I_{xy}^{t}) > \beta \\
	0 & & \text{otherwise}
\end{cases}, \hspace{0.1cm} 0 \leq \alpha \leq 1
$$

## Motion Energy Image
- Extension of thresholded temporal difference image where the movement of multiple frames is accumulated.
$$
MEI^t_{xy} = 
\begin{cases}
	1 & \text{if} & (MHI^t_{xy}) > 0 \\ 
	0 & & \text{otherwise}
\end{cases}
$$

## Summary
- Pros:
	- Simple and fast
	- Works in controlled settings
- Cons:
	- Prone to errors of background subtraction
	- Does not capture interior motion and shape

# Video Shot Boundary Detection
## Properties of Edited Video
- Scene Change
- Shot change: Sudden change of camera view in same scene
- Camera pan or zoom: gradual change of camera view in same shot
- Challenging Transitions:
	- Dissolve: first shot gradually disappears while second shot gradually appears
	- Wipe: one shot dissolved into another following a pattern (e.g. Left to right transition, circular sweep)
	- Jump cut: abrupt change from one shot to another
	- Fade: dissolve from frame to black screen
- A shot boundary tries to identify the point of transitions between two shots.
- General idea: Compute the distance between current and previous frame. If the distance is greater than some threshold, classify.

## Shot Boundary Detection Methods
### Change in total thresholded intensity changes
$$
D_{t,t-1} = \frac{1}{XY}\Sigma^X_{x=1}\Sigma^Y_{y=1}\hat{I}_{x,y,t,t-1}
$$
$$
\hat{I}_{x,y,t,t-1} = 
\begin{cases}
	1 & \text{if} & (I_{x,y,t-1} - I_{x,y,t}) > \beta \\
	0 & & \text{otherwise}
\end{cases}
$$

### Color Histogram
- Colour percentages for a frame is stored.
- Difference value calculated with that of adjacent frame.
- Difference above a certain value (threshold) is shot change.

#### Calculating Histogram Differences
- Bin to bin difference (N is total number of pixels per frame):
$$
D(h_1, h_2) = \frac{1}{2N}\Sigma_{i}|h_1(i)-h_2(i)|
$$

- Chi square difference (Normalisation enhances frame difference, substitute $h_2(i)$ at the bottom with $h_1(i)$ when it equals $0$):
$$
D(h_1, h_2) = \frac{1}{N^2}\Sigma \frac{(h_1(i) - h_2(i))^2}{h_2(i)}, \hspace{0.2cm} h_2(i) \neq 0
$$

- Histogram intersection:
$$
I(h_1, h_2) = \frac{\Sigma_{i}min(h_1(i), h_2(i))}{N}
$$
$$
D(h_1, h_2) = 1 - I(h_1, h_2)
$$

### Edge Detection
- Frame turned into a grayscale image.
- Edge detection algorithm is then applied to the image.
- Difference value calculated for two adjacent frames.
- Difference above a certain value (threshold) is shot change.
- The threshold needs to be chosen arbitrarily.
- Learning threshold with greedy approach:
	1. Pre-select a range of threshold values to search over
	2. Label a bunch of videos with locations of shot boundaries
	3. Determine a metric to use to determine of the shot has been detected. e.g.:
		- hard: the detection has to match the exact frame index
		- soft: the detection has to match within a window of the true frame index.
	4. Select the threshold that leads to the best value of the chosen metric.
#### Testing and evaluating a shot boundary detector
- Testing:
	- Take the threshold parameter learned on the training data.
	- For all test examples, use the trained threshold to output where the shot boundaries are.
- Evaluation:
	- For all the outputted shot boundaries, compute the chosen metric.
	- Compile the overall performance of the trained threshold based on your metric.

### Spatio-Temporal Slice Model
- No shot change is necessarily smooth. Within shot variations can be deceptive. Or changes between shots is not always consistently different.
-  Heuristically chosen global threshold (T)
- Distribution of discontinuity values at shot change $T = \mu + r\sigma$
	- $r$ is a tweaking parameter which controls rate of false detections.
- Adaptive threshold using a sliding window $2w$
	- $D_{t,t+1}$ is the difference between consecutive frames.
	- The parameter alpha penalises how much larger the second largest discontinuity value (D2) should be.

$$
SB_t = 
\begin{cases}
	1 & \text{if} & (D_{t,t+1} = max_{\tau = -w ... w}D_{t+\tau, t+\tau - 1}) \text{and} (D_{t,t+1} \geq \alpha D2_{t,t+1}) \\
	0 & & \text{otherwise}
\end{cases}
$$
# Preliminaries on Interest Point Detectors and Descriptors
- Overview of Interest Point/Keypoint Matching:
	1. Find a set of distinctive key-points
	2. Define a region around each keypoint
	3. Extract and normalize the region content
	4. Compute a local descriptor from the normalized region
	5. Match local descriptors

## What are interest points?
- Detecting the salient (important) information from an image.
- Important -> meaningful
- Automatic way of getting the "meaningful" information from the scene
- What is meaningful/interesting?
	- Edges (gradients)
	- Corners
	- Points
	- Depends on your application

![[KeypointTradeOffs.png]]

- To ensure matches are good:
	- If $\frac{\text{distance to nearest neighbour}}{\text{distance to second nearest neighbour}} < 0.8$ -> Discard.
	- Sort matches by ration to obtain best keypoint matches.
- Using geometric verification:
	- Look for clusters of matched keypoints in local neighbourhood.
	- Perform image patch matching with affine transform: exploits out-of-plane rotation to improve matching accuracy.

## Detectors vs. Descriptors
- Detectors
	- Automatically find regions of interest e.g. SIFT finds location, scale and orientation, Harris finds corners
- Descriptors
	- Descriptors provide a **representation** that's hopefully discriminative in a region.
	- Representation of 'texture'
	- Some descriptors don't rely on the output of detectors! (HoG, LBP, ...)

# Histogram of Oriented Gradients (HoG)
- Overview
	1. Compute gradients on an image region of 64x128 pixels
	2. Compute histograms on 'cells' of typically 8x8 pixels (i.e. 8x16 cells)
	3. Normalize histograms within overlapping blocks of cells (typically 2x2 cells, i.e. 7x15 blocks) (the blocks are concatinated, not summed) (choose a block of 2x2 cells, concatinate the histograms and normalize, ignore the last row and column)
	4. Concatenate histograms.

## Basic idea: Gradients
- Convolution with [-1 0 1] filters
- No smoothing
- Compute gradient magnitude + direction
- Per pixel: color channel with greatest magnitude -> final gradient
![[HoGStep1.png]]
![[HoGStep2.png]]
![[HoGStep3.png]]
![[HoGStep4.png]]
![[HoGDisplay.png]]

# Remainder for SIFT
- SIFT approximates LoG (Laplacian of Gaussian) by a difference of Gaussian
- Orientation Assignment: accumulate gradient histogram around keypoint
	- weight by gradient response for gaussian window (1.5 x keypoint scale)
	- keep bins with value within 80% of highest peak
	- Assign dominant orientation to the keypoint based on this bigger window.
- Create 16 gradient histograms (8 bins each) weighted by gradient resopnse and gaussian window (0.5 x keypoint scale)
	- 128 dimensional keypoint descriptor (4x4x8)

# SIFT vs. HOG
- SIFT:
	- Orients grid based on dominant orientation (orientation invariant)
	- Feature extracted at detected interest points (**sparse**) (It only cares about "interesting" spots (keypoints). It finds a corner, zooms in, and describes it.)
	- SIFT was designed for finding interest points. Therefore good at finding duplicates/near duplicates.
- HoG:
	- Keeps the entire orientation histogram (orientation sensitive)
	- Feature extracted over overlapping blocks (**dense, overcomplete**) (It doesn't care if a spot is "interesting" or not; it calculates a descriptor for every single cell across the entire image. It’s designed to capture the "global" shape of an object (like a pedestrian's silhouette) rather than specific landmarks.)
	- HoG good at describing texture of local image gradients so good at finding similar but not identical items.