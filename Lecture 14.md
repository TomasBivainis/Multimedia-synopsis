# Evaluating Multimedia Systems
## Obtaining Ground Truth: Human Labeled Corpora (a collection of written texts)
- **Retrieval Systems:**
	- Start with a corpus of documents.
	- Collect a set of queries for this corpus.
	- Have one or more human experts exhaustively label the relevant documents for each query.
	- Typically assumes binary relevance judgments (e.g. user clicks)
	- Requires considerable human effort for large document/query corpora.
- **Classification Systems:**
	- Start with a set of data.
	- Have one or more human experts exhaustively label all data.
	- Typically assumes binary labels (one data point cannot have two labels)
	- Requires considerable human effort for large data sets.

# Evaluation Metrics
## Metrics for Performance Evaluation
- Focus on the predictive capability of a model, rather than how fast it takes to classify or build models, scalability, etc.
- Confusion Matrix:
![[ConfusionMatrixExample.png]]
- Most widely used metric:
$$
\text{Accuracy} = \frac{a + d}{a + b + c + d} = \frac{TP + TN}{TP + TN + FP + FN}
$$

### Word Error Rate
$$
\text{WER} = 100 \times \frac{\text{Insertions} + \text{Substitutions} + \text{Deletions}}{\text{Total Correct Words in Transcript}}
$$
- The reference transcript ("ground truth") is aligned with the output of the speech recogniser (using DP I think).
- Because of the definition, it is possible for the $\text{WER}$ to be over $100\%$.

### Precision and Recall
- **Precision (P)**: the fraction of retrieved documents that are relevant
$$
\text{Precision} = \frac{\text{\#(relevant items retrieved)}}{\#(retrieved items)} = P(\text{relevant} | \text{retireved})
$$
$$
P = \frac{TP}{TP + FP}
$$
- **Recall (R)**: the fraction of relevant documents that are retrieved
$$
\text{Recall} = \frac{\text{\#(relevant items retrieved)}}{\text{\#(relevant items)}} = P(\text{retrieved} | \text{relevant})
$$
$$
R = \frac{TP}{TP + FN}
$$
![[PrecisionRecallVennDiagram.png]]

### F-Measure
- One measure of performance that takes into account both recall and precision.
- Harmonic mean of recall and precision:
$$
F = \frac{2PR}{P + R} = \frac{2}{\frac{1}{R} + \frac{1}{P}}
$$
- Compared to the arithmetic mean, both need to be high for harmonic mean to be high.

### AUC ROC Curve
- $(TP, FP)$:
	- $(0, 0)$: declare everything to be in negative class.
	- $(1, 1)$: declare everything to be in positive class.
	- $(1, 0)$: ideal.
- Diagonal line: Random guessing
- Below diagonal line: prediction is opposite of the true class
![[AUCROCCurveExample.png]]

- To construct and ROC curve:
	1. Use classifier that produces posterior probability for each test instance $P(+ | A)$
	2. Sort the instances according to $P(+ | A)$ in decreasing order
	3. Apply threshold at each unique value of $P(+ | A)$
	4. Count the number of $TP$, $FP$, $TN$, $FN$ at each threshold
	5. $TP$ rate, $TPR = \frac{TP}{TP + FN}$
	6. $FP$ rate, $FPR = \frac{FP}{FP + TN}$
![[ConstructingROCCurveExample.png]]

#### Using ROC for Model Comparison
- No model consistently outperforms the other
	- $M_1$ is better for small $FPR$
	- $M_2$ is better for large $FPR$
- Area Under the ROC curve
	- Ideal: $Area = 1$
	- Random guess: $Area = 0.5$

# Evaluating Retrieval Systems
- **Determining Recall is difficult**
	- Total number of relevant items is sometimes not available se we need to take a subset of total data:
		- Take a sample across the database and perform relevance judgment on these items.
		- Apply different retrieval algorithms to the same database for the same query
		- The aggregate of relevant items is taken as the total relevant set.

## R-Precision
- Precision at the R-th position in the ranking of results for a query that has $R$ relevant documents.
![[RPrecisionExample.png]]
(it's wrong but you get the idea)

## Mean Average Precision (MAP)
- **Average Precision**: Average of the precision values at the ranking at which each relevant document is retrieved.
![[MAPExampleQueries.png]]
	- Assuming 6 relevant docs are retrieved, average precision:
		- Query 1: $$\frac{1 + 1 + \frac{3}{4} + \frac{4}{6} + \frac{5}{13} + 0}{6} = 0.633$$
		- Query 2: $$\frac{1 + \frac{2}{3} + \frac{3}{5} + \frac{4}{8} + \frac{5}{9} + \frac{6}{14}}{6} = 0.625$$
- **Mean Average Precision**: Average of the average precision value for a set of queries.

## Other Factors to Consider
- **User effort**: Work required from the user in formulating queries, conducting the search, and screening the output.
- **Response time**: Time interval between receipt of a user query and the presentation of system response.
- **Form of presentation**: Influence of search output format on the user's ability to utilize the retrieved materials.
- **Collection coverage**: Extent to which any/all relevant items are included in the document corpus.

## A/B Testing in a Deployed System
- Can exploit an existing user base to provide useful feedback.
- Randomly send a small fraction ($1-10\%$) of incoming users to a variant of the system that includes a single change.
- Judge effectiveness by measuring change in clickthrough.
- **Clickthrough**: The percentage of users that click on the top result (or any result on the first page).

## Handling Non-Binary Relevance in Retrieval Systems
- Documents are rarely entirely relevant or non-relevant to a query.
- Many sources f graded relevance judgments
	- Relevance judgments on a 5-point scale
	- Multiple judges
	- Click distribution and deviation from expected levels:
		- click-through != relevance judgments
		- Click distribution: probability that a particular retrieved result is clicked on.

## Cumulative Gain
- With graded relevance judgments we can compute the gain at each rank.
- **Cumulative Gain** at rank $n$:
$$
CG_n = \sum^n_{i=1}rel_i
$$
where $rel_i$ is the graded relevance of the document at position $i$.

- Users care more about high-ranked documents, so we **discount** results by $\frac{1}{log_2(rank)}$
- **Discount Cumulative Gain:**
$$
DCG_n = rel_1 + \sum^n_{i=2} \frac{rel_i}{log_2i}
$$

## Normalised Discounted Cumulative Gain (NDCG)
- To compare DCGs, normalise values so that ideal ranking would have a **Normalised DCG** of $1.0$
	1. Construct the idea ranking (all relevant results at the top, in the same ordered they were (sorted by relevance)) and its corresponding $DCG$:
![[IDCGExample.png]]
	2. Normalise by $DCG$ of the ideal ranking: $$NDCG_n = \frac{DCG_n}{IDCG_n}$$
		- $NDCG \leq 1$ at all ranks
		- $NDCG$ is comparable across different queries.

# Evaluation Methodologies: Obtaining reliable estimates of performance
## Obtaining Reliable estimates on performance
- Split training and test data
- Balancing imbalanced data
	- over/undersampling
- Cross validation
	- Leave one out (hold out method)
	- Nested / double
	- k-fold
	- Stratification
	- Bias-variance dilemma

- The **holdout method** reserves a certain amount of data for testing and uses the remainder for training
	- Usually: one third for testing, the rest for training.
	- For "unbalanced" datasets, samples might not be representative (few or no instances of some classes)
- **Stratified sample**: advanced version of balancing the data
	- Make sure that each class is represented with approximately equal proportions in both subsets
- **Balancing data**: gives a classifier an equal chance of learning good models for all classes
	- randomly sub-sample (up-sample) larger (smaller) class to be same size as smallest (largest) class

# Choosing/Designing the right metric
## Some though about designing the right metric
- Is it representative of how the user would value a mistake (or successful operation?)
- Practicality of the data you have might limit what metric you can use
	- e.g. think about computing recall from a retrieval system
- Do you need an aggregation of multiple metrics?
	- e.g. if you number plate recogniser has to first detect the number plate and then recognise the letters, that's actually two separate modules that could have two different metrics.
- Separating out the performance of different modules with different metrics can help with modular improvements to performance.

## The Problem Solving Process
- You are a scientist. In any invention process you will need to design a metric that better suits the task.
- From the perspective of the entire system:
	- What would a user value as a successful or unsuccessful operation of the system?
	- Is a combined metric more appropriate? If so, what and why?
- From the perspective of sub-components of the system:
	- What would you as a system designer value as a successful or unsuccessful operation of the part of the entire system?
- Could a qualitative assessment make more sense than a quantitative assessment? If so, how and why?

# Developing Multimedia Systems: Experimental Design
## Three point iteration cycle
1. Think of a sub-assumption about the solution of your assignment.
2. Design qualitative and quantitative assessment for the task.
3. Analyse the results and check whether the assumption holds.
![[ThreePointCycle1.png]]
![[ThreePointCycle2.png]]
![[ThreePointCycle3.png]]
![[ThreePointCycle4.png]]
![[ThreePointCycle5.png]]