# Unsupervised Clustering: Preliminaries
- How the clusters are determined depends on what **features** are extracted from the data.

# K-means Clustering
- Partitions data into $K$ distinct groups.
- The value of $K$ is determined before grouping.
- Each group is represented by a centroid (may not necessarily be a member of the data set)
- Final grouping depends on:
	- The structure of the data
	- How the data is represented in the feature space.
- Stop K-means Clustering when:
	- Centroids stop changing
	- When less than $1\%$ of data points change cluster
	- When all centroid positions shift less than some threshold
![[KMeansMath.png]]

## K-means as an optimization problem
- Objective Function: Sum of square errors (SSE)
	- low intra-cluster distance
$$
SSE = \sum^K_{i=1} \sum_{\boldsymbol{x} \in C_i} d(\boldsymbol{x}, \boldsymbol{c}_i)^2
$$
$$
\boldsymbol{c}_i = \frac{1}{|C_i|} \sum_{\boldsymbol{x} \in C_i} \boldsymbol{x}
$$
	- $d()$ is the error or distance function (e.g. Euclidean)
	- $\boldsymbol{x}$: feature vector for one data point (can be multi-dimensional)
	- $\boldsymbol{c}_i$: centroid of cluster $i$
	- $C_i$: set of data points of cluster i
- Finding globally optimal solution computationally infeasible
- Typically we use local optimization technique known as gradient descent
	1. Select initial solution
	2. Compute change to the solution that best optimizes objective function
	3. Update solution
- In K-means initialisation matters.
	- Try many different initialisations. Use objective function Sum of square errors (SSE) to rank which initialisation gave best results. Keep the lowest one.

## Pros and Cons
- Pros:
	- Easy to implement.
	- Time and space complexities typically lower than some other clustering algorithms (e.g. Hierarchical agglomerative clustering).
- Cons:
	- Sensitive to outliers.
	- Sensitive to initialisation.
	- Difficult to predict best value for K.
- K-means Clustering can also be considered a hierarchical process. Apply k-means iteratively with $k=2$.

# What applications are there for unsupervised clustering?
- Use K-Means clustering to cluster space-time interest points.
- Constructing Visual Words
	- Use clustering and then find the cluster prototypes for each cluster as the representative visual word
![[WarningAboutVisualWordGeneration.png]]
- Vector Quantization
- Speaker Diarization: Who Spoke When?
![[SpeakerDiarizationDiagram.png]]

# Multimodal Fusion
- **Multimodal Fusion**: The process of integrating information from multiple data sources - such as text, images, audio, and sensors - to improve machine learning model performance, robustness and accuracy.

## The Characteristics of Multimodal Fusion
- **Signal asynchrony**: different media, different formats, different sampling rates.
- Processing time of different media streams can differ.
- Modalities may be correlated or independent - knowing when to exploit complementarity or correlatedness.
- Knowing when to 'exploit' or switch to which modality based on the task. Some modalities are better suited for some tasks than others.

## The Challanges of Multi-modal Fusion
- Levels of fusion
	- Feature level, decision level, hybrid
- Method of fusion
	- Exploiting feature level of decision level correlation?
	- Exploiting context and confidence
- When to fuse
	- Varying data capture rates and computation time
- What to fuse
	- Dealing with complementary vs contradictory information

# Multimodal Data and the Human
- From a machine perspective, the classic understanding of videos is a sequence of images.
- From a human perspective videos are a mixture of moving image and audio.
- From a human perspective video conveys more than text and more than text+images.
- Humans process audio and video together and can fill in the gaps of one modality for another.
- The **McGurk Effect** shows we hallucinate sounds from a collection of moving images and audio.

# Levels of Fusion
## Multimodal Fusion Strategies
- **Feature level**: early fusion
- **Decision level**: late fusion
- **Hybrid**: early and late fusion

## Feature Level Fusion
- Merges multimodal features (e.g. skin color and motion cues)
- Analysis Unit: e.g. Face detection unit
- Feature Categories
	- Visual Features
		- e.g. Color, texture, shape, etc.
		- Extracted from entire image, patches, blocks, segments, feature points...
	- Text Features
		- e.g. ASR transcript, optical character recognition (OCR), video closed caption text, production meta data
	- Audio Features
		- e.g. FFT, MFCCs, volume standard deviation, non-silence ratio, spectral centroid, pitch
	- Motion Features
		- Kinetic energy 
		- e.g. Pixel variation, motion direction, magnitude histogram, optical flow, motion patterns.
	- Meta data
		- Name, time stamp, source, duration, location of an image or video (and also text and visual features)
![[FeatureLevelFusionExample.png]]

### Correlation
- Correlation - measure how different modalities co-vary with each other.
- **Correlation Coefficient:** measures strength and direction of linear relationship between modalities.
- e.g. Pearson's product-moment coefficient:
$$
\hat{C}(i,j) = \frac{C(i, j)}{\sqrt{C(i,i)C(j,j)}}
$$
$$
C = \frac{1}{N} \sum_{\boldsymbol{x} \in \mathcal{X}} (\boldsymbol{x} - \boldsymbol{m})(\boldsymbol{x} - \boldsymbol{m})^T
\hspace{0.6cm}
\text{where}
\hspace{0.3cm}
\boldsymbol{m} = \frac{1}{N}\sum_{\boldsymbol{x} \in \mathcal{X}} \boldsymbol{x}
$$

- $C$ is the covariance matrix
- $\boldsymbol{x} = (x_1, x_2, ..., x_k)^T$ (feature vector i am guessing)
- $\mathcal{X}$ is the set of all feature vectors used in training data.
- $N$ is the total number of feature vectors in $\mathcal{X}$

- **Mutual Information:** theoretic measure of correlation between the information of two modalities
	- Measure how much information does one modality convey about another
	- **For discrete distributions (e.g. normalised histograms)** the mutual information between two empirical distributions is:
$$
MI(I, J) = \sum_{i \in I, j \in J} p(i, j)log\frac{p(i, j)}{p(i)p(j)}
$$
	where $p(i)$ is the probability of observing feature $I$ with value $i$
	- **For continuous distributions (e.g. Multivariate Gaussians):**
$$
MI(I_i, I_j) = \frac{1}{2}log\frac{|\Sigma_{I_i}||\Sigma_{I_j}|}{|\Sigma_{I_iI_j}|}
$$
where $I_i$ and $I_j$ are features for two different normally distributed modalities with covariances $\Sigma_{I_i}$ and $\Sigma_{I_j}$ and covariance $\Sigma_{I_iI_j}$. $|\Sigma_{I_j}|$ is the determinant of the matrix

### Synchronising with feature level fusion
- Need to decide on appropriate times to synchronise features.
- When is a good time? What is the best synchronisation sample rate?
![[FeatureLevelFusionSynchronisationExample.png]]

### Pros and Cons
- Pros
	- Uses correlation between multiple features from different modalities
	- Requires only one learning phase on the combined feature vector
- Cons
	- Feature-level synchronisation is challenging
		- Features might be extracted at different times
		- Features would need to be converted to same format before fusion

## Decision Level Fusion
- Analysis Units provide local decisions from features.
- Local decisions are then combined using Decision Fusion unit.
- Final decision is output of the Analysis Unit at the decision level.
![[DecisionLevelFusionExample.png]]

### Pros and Cons
- Pros
	- Decision at semantic level usually have same representation (at feature level, this is not the case)
	- Decision at fusion level is easier to implement
	- Scalability and flexibility (easy to add and take away modalities)
	- Enables most suitable method of analysis (classifiers) for each respective modality
- Cons
	- Fails to use feature level correlation among modalities
	- Using different analysis units (classifiers) for local decisions leads to added system training complexity

## Hybrid Multimodal Fusion
- Exploits advantages of feature and decision level fusion
- Can mix and match different approaches, e.g.:
	- Features first used by Feature Fusion unit, the analyzed by Analysis Unit, which outputs a number of decisions.
	- Other features can be analysed by different Analysis Units and then decisions fused with Decision Fusion unit.
	- Finally all decisions fused by another Decision Fusion unit and then analysed for final decision.
![[HybridFusionExample.png]]

# Methods of Fusion
- **Rule-based methods**: Makes a decision based on a rule.
- **Classification-based methods**: Classifies multimodal observations into one of a pre-defined set of classes
- **Estimation-based methods**: Estimates or predicts state of a moving object based on multimodal data (outside the scope of the course)

## Rule-based Methods
- **Linear weighted fusion**
	- Let $I_i$, $1 \leq i \leq n$ be a feature vector obtained from $i_{th}$ media source (e.g. audio, video, ...) or decision obtained from a classifier. Let $w_i$, $1 \leq i \leq n$ be the normalised weight assigned to the $i_{th}$ media source or classifier.
	- Sum combination: $$D = \sum^n_{i=1}w_iI_i$$
	- Product combination: $$D = \prod^n_{i=1}I_i^{w_i}$$
- **Majority Voting**
	- Special case of weighted combination (all weights are equal)
	- Final decision is the one voted by the majority of classifiers
- **Custom rules**
	- Certain applications need more specialised if-then-else rules related to the context of the application
	- Very domain specific so needs good domain knowledge
	- e.g. Multimodal dialogue system or sports video analysis

## Classification-based Fusion Methods
- e.g. Classifier takes intermediate scores or representations from each modality by either fusing earlier or at the decision level.
![[ClassificationBasedFusionMethods.png]]