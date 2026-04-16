# From Information Retrieval to content-based image retrieval
- What is the input? - *A query image.*
- What is the output? - *An ordered list of relevant images.*
- How is the input represented?

## Color Histograms
- Use color histograms to represent images.
- **Advantages:**
	- Are easy to implement
	- The results are relevant in color-based contexts and applications: If other meanings in the image are not important (like shapes, textures, objects, etc.)
	- Results are interpretable: We know that the returned results will have similar color profiles.
- **Disadvantages:**
	- "Bag-of-pixel-color-intensities": They only capture and describe the "global color profile". Any other low- and high-level contexts are not preserved (shapes, edges, forms, objects, or any meaning), at least not directly.
	- In its basic form you would first need to bring the images to the base resolution, transform to the right color space representation, and maybe first pre-process for color equalization, for it to be making a right comparison system.

## Bag-of-features model
- Steps:
	1. Extract features
	2. Learn "visual vocabulary"
	3. Quantize features using visual vocabulary
	4. Represent images by frequencies of "visual words"

### SIFT-based Bag of Visual Words
- Our features are SIFT descriptors. We want to use them for image comparison.
- The descriptor is only a single point in our space. The chances that two images contain the identical descriptor is low (no generalization). So we work with visual words (clusters of descriptors) and not descriptors. Visual words define their own feature space.
### Visual Word Vectors
1. Extract SIFT descriptors from training data
2. Cluster the descriptors
3. Each cluster is a component of your visual word vector.
### Representing an image
1. Extract SIFT descriptors from the new image
2. For each descriptor, identify the cluster to which it belongs.
3. Each component of the vector corresponds to a cluster. The value of the number of descriptors identified for that cluster.

# Semantic Gap
- The semantic gap is the **difference** between the information that a **machine** can extract from the (perceptual) data and the interpretation that a **user** in a **given situation** has for the same data.
- The Semantic Gap is defined with respect to a given situation, which is how CBIR (Content Based Information Retrieval) is related to the user information need.

## Instance vs. class
- Instance (entity) - specific occurrence of a class
- Class (concept) - a abstract idea of an object

## Events and Scenes
- Events can be seen as a triple of (x, t, p):
	- x - objects (or living beings)
	- t - time
	- p - place
- If you don't care about the exact nature of x, it's a "scene"
- (x, t, p) can each themselves either be instances or classes.