# Automatic Speech Recognition through time : From pattern-matching to Neural Networks
- 1952: First Digit recognizer, Bell Laboratories, called Audrey. Could recognize spoken numerical digits by looking for the formants as a sort of "fingerprint" for the spoken digits present in the waveform.
- 1060: IBM "ShoeBox": A system that could recognize digits and arithmetic commands like "plus" and "total" 
- 1970: Carnegie Mellon's "Harpy": 1000 word recognizer.
- Resonance frequencies of the vocal tract system give rise to peaks in the overall spectrum: **formants** (there are 3-5 formants within the Nyquist band).
![[Formants.png]]
- 1980s: Move from pattern matching to probabilistic modelling (HMM). "A large part of the improvement in speech recognition systems since the late 1960s is due to the power of this statistical approach, coupled with the advances in computer technology necessary to implement HMMs".
## HMMs in ASR
- $P(X|\text{phoneme}) = p(y_1|q_1)p(y_2|q_2)...p(y_t|q_i)$ where observations $y_i$ are the MFCC vectors (reminder: 1 MFCC vector for each frame)
- Calculate likelihood of a given state $q$ generating an observation $y$: $p(y_t|q_i)=b_j(t_t)$.
- Many MFCC vectors mapped onto one HMM state.
![[MFCCObservationMapping.png]]
- HMM computes the probability of a stretch of speech given the MFCCs.

## Training the model
- Large quantities of annotated (and segmented) speech data to determine all the state and emission probabilities in the HMMs

## The decoding problem (How to search for the most likely sentence?)
- Impossible to calculate all possible combinations of possible phonemes and possible orders -> pruning
	- Pruning based on relative likelihood score: remove paths with a probability $< \Theta$ -> beam search
	- Pruning based on the maximum number of hypotheses
- Pruning provides trade off between speed and accuracy -> Result is an approximation!

## Out-of-vocabulary-words
- Words in the training/test corpus that are not included in the lexicon.
- OOVs cannot be recognised.
- The OOV rate (%) is lower bound for the word error rate
	- Every OOV word leads to at least one recognition error; average is about 2 errors per OOV word
- Why no add all possible words into the lexicon?
	- Increases confusability (for one speech segment many words could have high probability) -> increase in the number of errors

## Language models
- $P(W_s)$ = probability of a (sequence of) particular recognition unit(s) occurring.
- Unigram - Given current word, what are the probabilities of the next possible words?
- Bigram - Given current and past word, what are the probabilities of the next possible words?
- Major limitation "The independence assumption": Successive observations (frames of speech) are independent, and therefore the probability of a sequence of observations can be written as a product of probabilities of individual observations.
- Another limitation is the assumption that the distributions of individual observation parameters can be well represented as a mixture of Gaussians.
- The Markovian assumption: That the probability of being in a given state at time $t$ only depends on the state at time $t-1$, is clearly inappropriate for speech sounds where dependencies often extend through several states.

## Summary of Automatic Speech Recognition (ASR) using HMMs
- ASR = finding the most likely sequence of words given the acoustic signal
- Acoustic models: Trained on large quantities of annotated (and segmented) speech data to determine the transition and emission probabilities in an HMM
- Lexicon: 'Hand-made' or trained on large quantities of phonetically transcribed data.
- Language models: Large quantities of text - determine the probabilities of word sequences.

# Neural Networks for ASR
## The perceptron
- A two-class (linear on the weights) discriminant model: It has to decide if input belongs to one class or the other.
- To make a general classifier out of perceptrons, build them into a multi-layer neural network.
- It allows to use a set of predefined parametric basis-functions in which the parameters are adapted during training.
- Neural networks with at least one hidden layer are *"universal function approximators"*
- To make a neural network "learn", you need to define an error cirterium.
- Find the network weights **w**, that minimze the "prediction loss" (cost function) between true and estimated labels of training examples:
$$
E(\textbf{w}) = \Sigma_il(\textbf{x}_i,y_i;\textbf{w})
$$
- Loss functions for binary problems:
	- Quadratic: $l(\textbf{x}_i,y_i;\textbf{w}) = (f_{\textbf{w}}(\textbf{x}_i) - y_i)^2$
	- Log-likelihood: $l(\textbf{x}_i,y_i;\textbf{w}) = -logP_{\textbf{w}}(y_i|\textbf{x}_i)$
	- Hinge loss: $l(\textbf{x}_i,y_i;\textbf{w}) = max(0, 1 - y_if_{\textbf{w}}(\textbf{x}_i))$
- To classify inputs into C different classes, put C units in the last layer to produce C "one-vs-others" scores ($f_1, f_2, ..., f_C$) and apply a softmax function to convert theses scores into probabilities.
$$
softmax(f_1, ..., f_C) = (\frac{exp(f_1)}{\Sigma_jexp(f_j)}, ..., \frac{exp(f_C)}{\Sigma_jexp(f_j)})
$$
- You can then use the log likelihood (cross-entropy) loss: $l(\textbf{x}_i,y_i;\textbf{w}) = -logP_{\textbf{w}}(y_i|\textbf{x}_i)$
- For the multi-layer perceptron to be trainable the nonlinearity should be differentiable.
- To train model:
	1. Initialize weights (best guess, random, zero)
	2. Run the network and compute the loss (error)
	3. Modify the weights (adapt them)
	4. Repeat (2-3 times)
- To adapt weights use gradient descent: $\textbf{w} \leftarrow \textbf{w} - \alpha \frac{\partial E}{\partial \textbf{w}}$
- Back propagation is an efficient algorithm to compute the error (the cost) over the multiple layers. 

## Convolution Neural Networks
- The key concept behind convolution layers is to have the functions made by **kernels** or **filters**.
- Filters then "slide" across the input space to detect and exploit correlations or patterns in local regions.
- Speech features can be fed into a CNN
- But there are also CNNs that take direct raw waveforms

## Neural Network Summary
- They are flexible and general function approximators that can be adapted given the data. Therefore solving many of the problems other machine learning approaches have.
- They can build powerful models by adding more (specialized) layers (like transformer layers).
- But hey are hard to analyze theoretically.
- They require huge amounts of training data and compute power.
- The implementation choices are huge (architecture, parameters, etc)

# Evaluation of ASR systems
- Test on unseen data
- Do dynamic programming to align the ASR output with a reference transcription
- There are three types of error, insertion, deletion, substitution.
- Word error rate (WER) takes all three types of error into account.
$$
WER = 100\% \frac{\text{deletions} + \text{insertions} + \text{substitutions}}{\text{total words spoken}}
$$