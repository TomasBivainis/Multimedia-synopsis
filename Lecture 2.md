# Information Retrieval
- Information Retrieval is **finding** material of an **unstructured** nature that satisfies an **information need** from within **large collections**.
![[InformationRetrievalSystem.png]]

# Vector Space Model
- **Bag of words model**/**orderless document representation**: frequencies of words from a dictionary.
- **Word tokens**: instances of words, or "running words".
- **Word types**: dictionary entry, the "class" to which a token belongs.

## Main Objective
1. Transform text into numerical vectors
2. Find close vectors (e.g. with cosine similarity)

## Term-document Matrix
- The term-document matrix contains the count of each **term** in each **document**.
- It destroys ordering relationships between words (referred to as **bag of words**).
- Even without ordering information, words can capture the **topic** or **style** of a document.
![[TermDocumentMatrix.png]]

## Choosing Useful Text Features
![[WordFrequencyGraph.png]]
$$
wf_{t,d}=
\begin{cases} 
      1 + log_{10}tf_{t,d} & if & tf > 0 \\
      0 & else
\end{cases}
$$

![[ConvertFrequency.png]]

## tf-idf weighting
- tf: term frequency in document (number of term occurrences in a document)
- df: document frequency containing term (number of documents that contain the term)
$W_{t,d}=tf_{t,d}*log_{10}\frac{N}{df_t}$

# Similarity and distance measures
## Manhattan distance
$$d(\mathbf{x},\mathbf{y}) = ||\mathbf{x}-\mathbf{y}||_1$$
$$d(\mathbf{x},\mathbf{y}) = |x_1 - y_1| + |x_2 - y_2|$$
- Also called $L^1$ distance, Taxicab distance, City-block distance.
- Generalizes to dimensions beyond two.

## Euclidean distance
$$d(\mathbf{x}, \mathbf{y}) = ||\mathbf{x} - \mathbf{y}||_2$$
$$= \sqrt{(x_1 - y_1)^2 + (x_2 - y_2)^2}$$
- Represent points as vectors.
- Also called $L^2$ distance.
- Generalizes to dimensions beyond two.
- **The Euclidean Squared distance metric**: same equation without the square root.

## Normalized Euclidean Distance
- Use the $L^2$ norm to normalize the vectors, i.e., create unit vectors.
- Here, $n$ is the dimensionality of the vectors.
$$d(\mathbf{x}, \mathbf{y}) = \sqrt{\Sigma^{n}_{i=1}(\frac{x_i}{||\mathbf{x}||} - \frac{y_i}{||\mathbf{y}||})^2}$$
$$||\mathbf{x}|| = \sqrt{\Sigma^{n}_{i=1}x_i^2}$$

## Dot product
- Also called scalar product, or inner product.
- $n$ is the dimensionality of the vectors.
- Also written $< \mathbf{x}, \mathbf{y} >$.
$$\mathbf{x} \cdot \mathbf{y} = \Sigma^{n}_{i=1}x_{i}y_{i}$$

## Cosine similarity
- Cosine of the angle between two vectors.
- $n$ is the dimensionality of the vectors.
- Use $1 - S_{c}(\mathbf{x}, \mathbf{y})$ to get the distance.
$$S_{c}(\mathbf{x}, \mathbf{y}) = \frac{\mathbf{x} \cdot \mathbf{y}}{||\mathbf{x}|| ||\mathbf{y}||} = \frac{\Sigma^{n}_{i=1}x_{i}y_{i}}{\sqrt{\Sigma^{n}_{i=1}x_i^2}\sqrt{\Sigma^{n}_{i=1}y_i^2}}$$

## Adjusted Cosine similarity
- Cosine similarity on mean-centered vectors.
- $n$ is the dimensionality of the vectors.
$$S_{c}(\mathbf{x}, \mathbf{y}) = \frac{\Sigma^{n}_{i=1}(x_i - \bar{\mathbf{x}})(y_i - \bar{\mathbf{y}})}{\sqrt{\Sigma^{n}_{i=1}(x_i - \bar{\mathbf{x}})^2}\sqrt{\Sigma^{n}_{i=1}(y_i - \bar{\mathbf{y}})^2}}$$
$$\bar{\mathbf{x}} = \frac{1}{n} \Sigma^{n}_{i=1}x_i$$

# Language model as a scoring function for Information Retrieval
- Train one language model per each document in the collection.
	- Choose a training set: use each document.
	- Determine the vocabulary: for the collection.
	- Estimate the necessary probabilities.
	- For each word the probability = raw count of words/Total running words.
- Vector Space Models (VSM) use tf-idf weighting to find similarities.
- Language models use distributions of words in the documents.
	- Build the probabilities of a word being in a document.
	- $P(Q|MD)$: how likely to get query $Q$ given document $MD$.
	- $P(MD|Q)$: how likely is to get document $MD$ given query $Q$.
	- Bayes Rule:
$$P(M_D|Q)=\frac{P(Q|M_D)P(M_D)}{P(Q)}$$
	- $P(Q)$: Same query for all documents; can be ignored.