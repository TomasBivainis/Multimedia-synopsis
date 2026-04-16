# Feature Engineering
- We have been focusing on **"feature engineering"**:
	- Ways to define and keep track of different characterizations of the data to fit our pusposes
	- We have been using tools like signal processing and mathematics for this, but we laso need to consider the "semantic gap" in our performance criteria.
- If a problem is general, has many aspects, uncertainties, variabilities to consider and does not require interpretability as much as having best performance, use deep learning.
- Otherwise, use machine learning with feature engineering.
## General steps: Feature Engineering
1. Data collection
2. Feature extraction
3. Feature selection
4. Training model
5. Validation
6. Testing
7. Performance Evaluation
![[FeatureEngineering.png]]

# Speech Information Systems: Automatic Speech Recognition (ASR)
- Common Task: Automatic conversion of the speech signal into a sequence of written words
	- Input: Sound (recorder time-continuous function)
	- Output: Text
- Find the **most likely sentence S out of all sentences** in the language L given some acoustic input X
- Bayes Theorem: $argmaxP(S|X) = argmax\frac{P(X|S)P(S)}{P(X)}$
- Find the **most likely word sequence** $W_s$  **out of all sequences (sentences)** in the language L given some acoustic input X
- Bayes Theorem: $argmaxP(W_s|X) = argmax\frac{P(X|W_s)P(W_s)}{P(X)}$
- $P(X)$ is constant, so can be ignored. Also can assume that $P(X) \sim$ uniform, which implies that we consider every query as informative.

## Pipeline
- Speech recognition is the problem of deciding on:
	- How to *represent* the signal
	- How to *model* the constraints ($P(X|W_s)$ and $P(W_s)$)
	- How to *search* for the most optimal answer ($P(W_s|X)$)
![[ASRPipeline.png]]

- You will have to retrain the system for every:
	- Speaking style
	- Accent
	- Domain
	- Recording artefacts / Acoustic Scene conditions

## Feature extraction
- MFCCs are used because:
	- They are a model for the *"vocal tract filter"* (and other speech related characteristics) and so
	- Contain information about the speech signal that is most useful for phone (phoneme) recognition
	- Work very well when you have clean speech

## Modeling constraints
- Three constraints / information sources to help limi the search space to the sequence of words
	1. Probabilistic acoustic model (information unit matching): to model the phone(me)s of the language
	2. Lexicon: to model the constraints on the order of phone(me)s inn a language. Determined by the words of a language
	3. Language model: to model the constraints inherent to word order in the language
$$
P(W_s|X) = P(X|W_s)P(W_s)
$$

- $P(X|W_s)$ - Acoustic model computes the probability of a sequence of speech features given a word.
- $P(W_s)$ - Language model computes the probability of word(s) (sequences) occurring in a language.
- $W_s$ = (sequence of) word(s)
- $X$ = sequence of speech feature vectors (e.g. MFCCs)
- Derive an estimate of the probability that a particular recognition unit $W_s$ generated a particular stretch of speech.
- A word consists of multiple phonemes. Therefore we can build an unigram system for word (lexical decoding in a further step would take care of phoneme order).
- For example: $P(X|\text{tree}) = P(X|/t/)P(X|/r/)P(X|/ee/)$
- $P(X|W_s) = P(X|\text{phoneme})P(X|\text{phoneme})P(X|\text{phoneme})...$
- Lexicon determines the order of the phonemes in a word
- Hidden Markov Models - Statistical model used to calculate $P(X|\text{phoneme})$
![[HiddenMarkovModels.png]]
- Speech is a stochastic process: Instances of the same sound being produced would never match an exact speech signal, not even in (time) length!
- HMMs can deal with the variability in pronunciations and duration of the speech signal.
- Temporal warping of the speech signal is easily done using HMMs, through self-loops.
- Assign a probability to an **ambiguous sequence** of **observations**, e.g., a sequence of speech vectors.
- Each state represents a different part of the speech sound.