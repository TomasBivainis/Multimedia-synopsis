# Speech-based information systems
## The Speech signal
- Sampling rate = 8 kHz
- Good for human listeners (when played back). Non informative for direct machine manipulation. Not compact (8000 samples per second)

## Speech Features
- We want to represent direct speech signals as features because features are **more informative** (in many application we want also to extract / retain semantic information) and **more compact** than speech-signal samples.
### Basics
- Represent the speech signal in terms of vectors designed depending on the application.
- Feature vary from simple (e.g. short-term energy (analogous to pixel-color-intensity histograms)) to "advanced" (e.g. Mel-Frequency Ceptral Coefficients (MFCCs)).
- Generic approach to obtain features:
	1. Divide the time-domain speech signal into short (possibly overlapping) segments (typically 10-30ms)
	2. For each segment calculate some representation / characteristic of the signal
	3. (Optional) Calculate statistics of short-term features for a longer superframe. e.g. Mean, variance, kurtosis, etc.

### Example task: Build a Voice Activity Detector (VAD)
#### Short-term framing
- The speech signal $s(n)$ is divided into short frames for feature calculations
$$
s_l(n) = s(n + lR)w(n), \hspace{0.5cm} n=0, ..., N - 1
$$
$R$ - hop length
$w(n)$ - windowing function
$N$ - frame length
$l$ - frame index

- $N$ is often in the range 10-30ms
- Hop length typically 25-75% of the frame length

#### Calculate feature 1: Log energy
- The log energy of the frame is calculated as
$$
E_{s,l} = log(\frac{1}{N}\Sigma^{N - 1}_{n=0}s_l^2(n))
$$
- Rationale (assumption): The energy of speech is greater than the energy of the noise.

#### Calculate feature 2: Zero-crossing rate
- Number of time the signal crosses the zero line
$$
ZCR_{s,l} = \Sigma^{N - 1}_{n=1}I\{s_l(n)s_l(n - 1) < 0\}
$$
$$
I\{a < 0\} = 1 \hspace{0.2cm} if \hspace{0.2cm} a < 0, \hspace{0.2cm} 0 \hspace{0.2cm} otherwise
$$
- Rationale (assumption): Zero-crossing rate is greater for noise than for speech

#### Calculate feature 3: Lag-one autocorrelation
- The signal correlated with itself delayed by one sample
$$
\gamma_{s,l}(1) = \frac{\Sigma^{N-1}{n=1}s_l(n)s_l(n-1)}{\sqrt{\Sigma^{N-1}{n=1}s_l^2(n)\Sigma^{N-2}{n=0}s_l^2(n)}}
$$
- Rationale (assumption): Speech (voiced) is highly correlated, noise is not correlated.

#### Build the feature vector
- Collect the features in a vector
$$
\textbf{w} = [E_{s,l}, ZCR_{s,l}, \gamma_{s,l}(1)]
$$

- Can be plotted in 3D space: each blue circle is the feature vector of one frame.
- Two visibly well-defined clusters.

## Feature vector analysis - What do we do with the feature vectors? (analogous to query / document classification and analysis)
- Threshold for each feature component
	- Can be difficult to find universal threshold values
	- Not scalable
- Clustering
	- No need for training data
	- Ad-hoc decision rules
	- K-means, Gaussian Mixture Model (GMM)
- Classification
	- Supervised learning - Requires annotated learning data
	- Gaussian Mixture Models (GMMs); Random Forest; Support Vector Machines (SVMs); Neural Networks (Deep Learning)

### Classify to perform the task: VAD.
- This example uses a two-component GMM
- Basic VAD decision rules
	- Cluster with highest mean log energy is voice activity (1)
	- The other cluster is not voiced speech (noise) (0)

#### Related application: Noise gating
- Noise gating suppresses the portions that are not voiced speech
- Simple speech enhancement. Not too good but often used.
- Some speech codecs don't transmit signal when in silence / noise only.

## Simple and advanced speech features
- Simple / Low-level features:
	- Simple calculations based on some direct observation of the speech signal e.g. Short-term energy
- Advanced features:
	- Series of calculations and transforms
	- Algorithms to estimate relevant parameters (often of statistical or stochastic nature)
	- Rationale build upon more formal and rigorous studies of the speech signal. What is, in fact, speech?
- 
#### Examples of advanced speech features
- Perceptual spectral features
- Linear prediction
- Perceptual Linear Prediction (PLP)
- Modulation domain features
- Mel-frequency Cepstral Coefficients (MFCCs)
- Linear-frequency Cepstral Coefficients (LFCCs)