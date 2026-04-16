# Preprocessing text
## Preprocessing for term selection
- **Case flattening**: The -> the
- **Removal of punctuation**: Ceasar: -> Ceasar
- **Mapping contractions to full form**: i' -> i
- **Mapping abbreviations to full form**: EEMCS -> Electrical Engineering Mathematics and Computer Science
- **Stopword removal**: removing function words, i.e. words *that* *do* not *in and of* themselves carry meaning.
- **Hpmograph disambiguation**: separating words that are spelled the same, but have different meanings (iron vs. iron; board vs. board, bank vs. bank)
- **Compound decomposition**: "Bookstore" is a store where you can buy a book
- **Identification of phrases (collocations)**: "software development kit", "House of Representatives", "New York".
- **Stemming/Lemmatization**: reducing words to their base forms.

## Stemming and Lemmatization
- **Wordform**: fully inflected surface form (such as "cats" or "am")
- **Lemma**: a ***set*** of wordforms having the same stem, major part of speech, and rough word sense (such as "cat" or "be")
- **Lemmatization**: ***process*** of mapping a wordform to its baseform or stem
- **Stemming**: Same as lemmatization, but uses "crude heuristics" rather than linguistic principles.

### Examples
- **Lemmatization** would map "ponies" -> "pony"
- **Stemming** would map "ponies" -> "ponie" (just cut off the s and it's "good enough")

## Stemming
### Inflection morphology
- Inflection morphology *changes the function of words* allowing them to combine in different ways to create meaning.
- Changes caused by inflection morphology:
	- **Number**
	- **Person**
	- **Case**
	- **Gender**
	- **Tense**
	- **Mood**
	- **Aspect**
- Examples: carrot vs. carrots; derive vs. derived; waiter vs. waitress; is vs. are; I vs. Me

### Derivational morphology
- Derivational morphology create whole new words, generally of another part of speech.

## Zipf's Law
- Distribution of word frequencies is very skewed. A few words occur very often, many words hardly ever occur.
- Zipf's "law" - observation that rank (r) of a word times its frequency (f) is approximately a constant (k) (assuming words are ranked in order of decreasing frequency) (rf = k)
- Zipf's "law" may not apply to other languages.

# Evaluating IR systems
## Types of matches (from user perspective)
- **Exact match**: The two items are exactly the same.
- **Near duplicate match**: The tow items are the same for practical purposes.
- **Semantic match**: The two items are connected by "meaning".

$TP$ - True Positive
$FP$ - False Positive
$FN$ - False Negative
$P$ - Precision
$R$ - Recall

$$
P = \frac{TP}{(TP + FP)}
$$
$$
R = \frac{TP}{(TP + FN)}
$$

- **F1 score** - summarises precision and recall in one number. The score is the harmonic mean of precision and recall, since it tends strongly to the smaller of the two numbers (both precision and recall must be high for F1 to be high)

$$
F1 = \frac{2}{\frac{1}{precision} + \frac{1}{recall}} = \frac{2 * (precision * recall)}{precision + recall}
$$

# Multimedia definitions
- **Wide definition:** Multimedia is digital content that:
	- Comprises more than one modality (modalities include: audio, video, images, text, and metadata, such as geo-location.)
	- The modalities are complementary (together, they contain complete information)
- **Narrow definition:** Multimedia not only involves multiple, interdependent modalities, but it is also produced by humans for consumption by other humans.

# Features
- The feature vector for each image must capture what is common between images of a certain object.
- It must not capture to what is different between images of that object.
- For a new image of that object, the feature vector must be close to the vectors of previously seen flatscreen images (i.e., training data)
- 
