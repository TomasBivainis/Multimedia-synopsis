# What is Speech?
- The speech waveform is recorded sound.
- Sound (physics): Difference in air pressure.
- Humans (we) have evolved to communicate making and hearing sounds.

## Categorization of Speech
- Language dependent:
	- **Phoneme:** the smallest contrastive linguistic unit that distinguishes meaning, e.g., **c**at vs. **b**at vs. **h**at (in American English around 45 phonemes)
	- **Allophone:** a variation of a phoneme, e.g., **ph**ot vs. S**p**ot
	- **Words:** sequences of phonemes
- General:
	- **Phone:** a distinct speech sound

# Speech production model
## Our speech production system
- Lungs
- Larynx: Organ of voice production
- Vocal tract: Area between vocal cords and Lips - Pharynx (throat) + nasal cavity + oral cavity
![[HumanSpeechProductionSystem.png]]
- Lungs + Vocal cords: Excitation signal
- Cavities: Main acoustic filter
- Velum: "Switch" for nasal sounds 
![[AcousticFilterModel.png]]

### Excitation
- Excitation signal: The air stream signal that enters the pharyngeal cavity (throat), i.e., after vocal folds.
- Types of excitation:
	- Voiced: Air pushed through glottis which oscillate, generating quasi-periodic puffs of air (e.g. vowels /a/, /i/, etc.)
	- Unvoiced: Air forced through constriction somewhere along vocal tract (e.g. /s/, /f/)
	- Mixed: Quasi-periodic excitation but with constriction along vocal tract (e.g. /z/)
	- Plosive: Complete closure of vocal tract, build-up of air pressure + release (e.g. /p/, /t/)

## The vocal tract
- Vocal tract system changes over time: spectral/temporal characteristics of the speech waveform are time-varying
- Only short segments of speech waveform can be assumed to have similar acoustic properties: "short-term stationarity"
- Speech signals typically assumed stationary over 20-30ms time frames.
- Typical maximum speech bandwidth 7-8 kHz.
- Articulators have mass (tissue/muscles, etc.): Therefore The components of the physical speech production system cannot move instantly.
- Consequences:
	- Speech is not a series of discrete sound events, but rather a continuous and relatively slowly varying system (in milliseconds)
	- Coarticulation: Neighbouring speech sounds color (affect) each other.

# Challenges in Speech Information Systems
- Speaker (person) dependent:
	- Speaker differences: e.g., gender, vocal tract length, age
	- Speaker idiosyncrasies: e.g., lisp, creaky voice
	- Accent: dialects, non-nativeness, sociolects
- Speaker independent:
	- The acoustic scene: Convolutive and additive noise!
	- Artefacts due to (digital) processing for storage or transmission, or noisy hardware.

## The acoustic scene
- Every enclosed place (e.g. a room, a car) will add convolutive noise to the acquired speech signal: Perceived as reverberation or echo
- There always are going to be other sounds (e.g. other speakers, music, noises): Additive noise
- The realm of applications like: speech enhancement, dereverberation, acoustic echo cancellation, sound field synthesis, etc (single and multi-microphone or even multi-modal)

# Speech signal representations and models for parameter characterisation
## The spectrogram
- Spectrogram: Time-Frequency-Spectral Magnitude (no phase!).
![[SpectrogramExample.png]]

## Speech signal model
- The speech signal $s(n)$ is first divided into short frames.
$$
s_l(n) = s(n + lR)w(n), \hspace{0.5cm} n = 0, ..., N - 1
$$
$R$ - hop length
$N$ - frame length
$w(n)$ - windowing function
$l$ - frame index

- $N$ is often in the range 10-30ms
- Hop length is typically 25-75% of the frame length
- Then we have the following general (short-time) signal model. Where the frame index is dropped for clarity.
- System model:
$$
S(f) = \Theta_0U(f)H(f)R(f)
$$

- **Signals**:
	- **Output:** $S(f)$ Fourier transform of the signal (frame)
	- **Input:** $U(f)$ Fourier transform of the excitation signal (for the frame)
	- $\Theta_0$ Gain factor
- **Filters**:
	- $H(f)$ Fourier transform of the vocal tract filter: the filter transfer function
	- $R(f)$ Fourier transform of the radiation at the lips: radiation transfer function
![[ShortTermAcoustingFilterModel.png]]

- General models for the excitation signal: Voiced case
$$
S_v(f) = \Theta_0U_v(f)H(f)R(f) = \Theta_0E_v(f)G(f)H(f)R(f)
$$
$$
U_v(f) = E_v(f)G(f)
$$

- $\Theta_0$ - Gain factor
- $e_v(n)$ - Discrete-time impulse train
- $E_v(f)$ - Fourier transform impulse train
- $G(f)$ - Fourier transform of the glottal shaping filter: the filter transfer function
![[DiscreteTimeImpulseTrain.png]]
![[ShortTermAcousticFilter2.png]]

- General models for the excitation signal: Unvoiced case
$$
S_u(f) = \Theta_0U_u(f)H(f)R(f) = \Theta_0E_u(f)H(f)R(f)
$$
$$
U_u(f) = E_u(f)
$$

- $\Theta_0$ - Gain factor
- $e_u(n)$ - Is usually modelled as white noise
- $E_u(f)$ - Fourier transform of the unvoiced input signal
![[UnvoicedExcitations.png]]

### Vocal Tract Filter
- Multitube lossless (time-continuous) model of the vocal tract
	- Vocal tract is modelled as a series of concatenated acoustic tubes
	- Tubes are having "hard walls" (no wall friction, no wall vibrations) and lossless (no acoustic energy loss due to heat dissipation)
	- Air particles within the same cross sectional are $A_k$ have same particle velocity.
	- The final filter is normally modelled as an "all pole" filter with "one pole" per tube section.
![[VocalTractFilter.png]]

### Lips radiation
- Lips radiation normally gets modelled as a first-order FIR (Finite Impulse Response) high-pass filter:
$$ R(z) = 1 - a_0z^-1 $$
$$ a_0 \approx 1 $$
$$ a_0 \leq 1 $$
$$ R(f) = 1 - a_0e^{-i2\pi f} \hspace{0.5cm} for \hspace{0.2cm} -\frac{F_s}{2} < f < \frac{F_s}{2} $$

- Notation: $z$-domain -> Discrete-time signal analysis.
- Gets implemented in the time domain as: $y(n) = x(n) - a_0x(n - 1)$
	- $y(n)$ - Output signal
	- $x(n)$ - Input signal
	- $a_0$ - Filter parameter

![[CompleteSourceFilterModel.png]]

## Complete source-filter model
- Model assumptions:
	- $S(f)$ Constant within frame (valid for short time)
	- $U(f)$, $H(f)$, $R(f)$ Are linear
	- $U(f)$, $H(f)$, $R(f)$ Are separable (no coupling between sub-systems)
	- It's implemented in discrete-time: parameters are (most of the time) z-domain related

$$
S(f) = 
\begin{cases} 
	\Theta_0E_v(j)G(j)H(j)R(j) & \text{if voiced} \\
    \Theta_0E_u(j)H(j)R(j)& \text{if unvoiced}
\end{cases}
$$

# Mel-Frequency Cepstral Coefficients (MFCCs)
- Probably the most widely used feature representation for speech and audio
	- Originally used for speech recognition
	- Inspired in human hearing and the speech production model
	- European Telecommunications Standards Institute (ETSI) standard for use in mobile phones

## Short-term framing
- The speech signal $s(n)$ is divided into short frames for feature calculations
$$
s_l(n) = s(n + lR)w(n), \hspace{0.5cm} n = 0, ..., N - 1
$$
$R$ - hop length
$N$ - frame length
$w(n)$ - windowing function
$l$ - frame index

- Short-term Fourier Transform (STFT)
$$
S_l(k) = F\{s_l(n)\} = \Sigma^{N - 1}_{n = 0}s_l(n)e^{-\frac{2i\pi kn}{N}}
$$
$$
s_l(n) = F^{-1}\{S_l(k)\} = \frac{1}{N}\Sigma^{N - 1}_{n = 0}S_l(k)e^{\frac{2i\pi kn}{N}}
$$

- Observations from example spectrum:
	- Frequency axis is linear: All frequencies are considered equally important
	- Voiced speech has larger energy in low frequencies

## MFCCs calculation
### Pre-emphasis (optional)
- Pre-emphasis makes frequencies more equal (with respect to previous observations): Boosts high frequencies to capture the information there better.
- Pre-emphasis filter:

$$
H(z) = 1 - az^{-1} \hspace{0.3cm} a \approx 1 \hspace{0.3cm} a \leq 1
$$

$$ 0.9 < a < 1 $$

### Mel scale
- Mel scale - A perceptual scale based on perceived pitches to be equal. Maps objective frequencies (Hz) to human subjective perception. It accounts for the human ear's higher sensitivity to frequency differences at lower frequencies than higher ones. The logarithms is used because our ears do not perceive sound linearly, we are more sensitive to lower frequencies. With the Mel scale, a jump of some mels always feels (hears) the same, no matter the starting point (if in hertz, you can hear the jump from 100 Hz to 200 Hz, but not from 10000 Hz to 10100 Hz).
- Relationship between Mel and Hz:
$$ m(f) = 1127ln(1 + \frac{f}{700}) $$
$$ f(m) = 700(exp(\frac{m}{1127}) - 1) $$

### Mel filterbank
- Implemented as a filterbank (group of filter) using triangular filters (other shapes than triangular are possible)
$$
H_m(j) = 
\begin{cases} 
	0 & j < f(m - 1) \\
	\frac{j - f(m - 1)}{f(m) - f(m - 1)} & f(m - 1) \leq j \leq f(m) \\
	\frac{f(m + 1) - j}{f(m + 1) - f(m)} & f(m) \leq j \leq f(m + 1) \\
	0 & j > f(m + 1)
\end{cases}
$$
- Typically 20-40 mel-bands
- Generates a (much smaller) set of coefficients than the samples (DFT coefficients) in the frame.

### The Cepstrum
- The cepstrum is defined as:
$$
C_l = |F^{-1}\{ln(|F\{s_l(n)\}|^2)\}|^2 
$$
- Has units of *quefrency* - A measure of time but not as in time-domain (t)
- The inverse Fourier transform is replaced by a discrete cosine transform (DCT)
	- Cepstrum is a real-valued symmetric function: the DCT is here more convenient than the DFT.
	- Other forms of the DCT can be also valid
- Mainly compresses the data, makes the filters independent, separates vocal excitation (pitch) and vocal tract (formants), since they are additive in the logarithm of the power spectrum (it this case, the Mel-filterbanks go instead of $F\{s_l(n)\}$)

$$
S_l(k) = \frac{1}{2}s_l(0) + \Sigma^{N - 1}_{n=1}s_l(n)cos[-\frac{\pi n}{N}(k + \frac{1}{2})]
$$
- Cepstrum pitch determination is particularly effective because the effects of the vocal excitation (pitch) and vocal tract (formants) are additive in the logarithm of the power spectrum and thus they clearly separate in this representation.
![[BlockDiagram.png]]

### Delta and Delta-Delta features
- In addition to the per frame MFCCs we can calculate two more entities, delta and delta-delta coefficients
	- Delta: Rate of change of speech between frames (velocity)
	- Delta-delta: The rate of change of the rate of change (acceleration)
- They capture the dynamics of speech

$$
\Delta_l = \frac{c_{l+1} - c_{l-1}}{2}
$$
$$
\Delta \Delta_l = \frac{\Delta_{l+1} - \Delta_{l-1}}{2}
$$

### The complete feature vector
- If 12 MFCCs are computed the feature vector will contain:
	- 12 MFCCs + 12 Delta + 12 DeltaDelta coefficients = 36 components
- Compare to the original frame size (in the example, 256 samples)
- Compact
- Informative

## MFCCs features
- MFCCs works very well when you have clean speech
- But more often speech is captured in noisy and reverberant environments
- MFCCs are not robust to noise and reverberation
- MFCCs are a good example of feature design that combines signal processing with knowledge from other fields of science.
