# Lecture 1 - Word2vec
Applications of NLP
- Machine translation
- GPT: general large model → can understand everything rather than just a task

## Meaning of a word
- Commonest linguistic way of thinking of meaning: a signifier (symbol, word) that denote a signified (an idea or thing)
Usable meaning in a computer
- Common NLP solution: Use a thesaurus containing lists of synonym sets and hypernyms (is-a relationship)
→ Problems: missing nuance, new meaning of words
- Representing words as discrete symbols: each word have a value that represent it (localist representation)
→ Large dimension (= number of words), no notion of similarity

 ## Distributional semantics - Word2vec
A word’s meaning is given by the words that frequently appear close-by
![[Screenshot 2025-02-20 at 23.56.33.png]]
- Word vectors: we build a dense vector for a word, chosen so that it is similar to vectors of words that appears in similar context (size often 300)
- Also called word embeddings or (neural) word representation
- Word embedding embed the context of the word into a vector space

Word2vec
- Given a large corpus (“body”) of text, we want to learn every word in a fixed vocabulary as a vector, using the distributional probability of the context around it
- Iterate through each word in the corpus, for every such center word c, and each context word o, we use the similarity of the word vector for c and o to calculate probability of o given c
- Keep adjusting the word vectors to maximize this probability - probability of a context word and a center word that did actually appear in the same corpus 
![[Screenshot 2025-02-23 at 02.32.42.png]]
→ Given a center word at position t ($w_{t}$), we consider the probability that context words appearing around it
- The model are defined in terms of the word vectors, which is supposed to predict the probability of context words given the center work

Objective function: for each position t in the corpus of length T, we want to predict context words within a window of fixed size m, given center word $w_{t}$. We then accumulate these probability into a combined “likelihood” that represents the probability that the word vectors need to maximize #hmm 
$$L(\theta)=\prod_{t=1}^T\prod_{\substack{-m\leq j\leq m\\j\neq 0}}P(w_{t+j}|w_{t};\theta)$$
- Note: likelihood measures how well a certain hypothesis works against existing data. Here $\theta$ (the word vectors) is the hypothesis, and this product of probability measure how well this model predict the distributional similarity between words of the same corpus
- Our objective is to maximize this likelihood, but for easy computation and standard adoption, we try to minimize the objective function (cost/loss) instead, which is the average negative log of the likelihood → This has the same effect of maximizing predictive accuracy
$$J(\theta)=-\frac{1}{T}\log(L(\theta))=-\frac{1}{T}\sum_{t=1}^T\sum_{\substack{-m\leq j\leq m\\j\neq 0}}\log(P(w_{t+j}|w_{t};\theta))$$

Notice how we have mentioned the word themselves in the corpus in the formula, but then we don’t really have a way to quantify this probability yet - $P(w_{t+j}|w_{t};\theta)$
- We define this probability using **two** vectors for each word $w$: $v_{w}$ for when $w$ is a center word and $u_{w}$ when $w$ is a context word (because it simplifies computation, how?). The prediction function is then
$$P(o|c)=\frac{\exp(u_{o}^Tv_{c})}{\displaystyle\sum_{w\in V}\exp(u_{w}^Tv_{c})}$$
→ Which is the softmax function of the dot product between the center word any other words in the dictionary. The dot product represent the ***similarity*** between 2 words (if they are similar the it will amplify the dot product, if they are not, components will cancel each other out) and the softmax takes the exponentiation of that similarity to avoid negative values and normalize it to get a **probability distribution that adds up to 1**.

To clear things up: Word2vec is a model that have the **word vectors as its parameter**. These word vectors are supposed to predict the probability of a word appearing as a context of another word, i.e. the output is that probability. The training data takes this probability and **maximize it for pairs of words that actually appears in the context of each other**.

Training: Optimize parameters to miminize loss
- Gradually adjust parameters by walking down the gradient/loss landscape 
- If $\theta$ is one long vector consist of all other vectors, and vectors are d-dimensional, with V-many words in the dictionary, with 2 vectors each words we have $\theta\in R^{2dV}$
- To update the parameter, we first compute the gradient of the objective function with respect to all word vectors
$$\frac{\partial}{\partial v_{c}}\log p(o|c)=u_{o}-\sum_{x=1}^{V}P(x|c)u_{x}=observed-expected$$

- Analogy, Word vector composition/arithmetic: by finding what is most similar to b and c but least similar to a we can get the analogy from the word meaning simply using the word vectors alone: a to b is like c to d
Assignment
- Word2vec

# Lecture 2 - Neural Classifiers
Word2vec is a Bag of words model: where model makes the same predictions no matter the word order or position
- It still gives reasonably high probabilities to words that occur in the context of the center word, if it does appear often in the corpus
- After learning the loss function, the model achieve the word vector meanings by putting similar words in nearby space (examine by PCA)
## Gradient descent
To learn good word vectors, we use Gradient Descent, which compute the **gradient** of $J(\theta)$ and change $\theta$ using the **negative of that gradient scaled by a certain step size** (learning rate)
![[Screenshot 2025-02-25 at 02.22.03.png]]
- Update equation $$\theta^{new}=\theta^{old}-\alpha \nabla _{\theta}J(\theta)$$where $\alpha$ is the learning rate
- For a single example, that means $$\theta_{j}^{new}=\theta_{j}^{old}-\alpha \frac{\partial}{\partial \theta_{j}^{old}}J(\theta)$$
Stochastic Gradient Descent
- Expensive gradient computation if **every window in the entire corpus is used to compute the objective function all at once**. You have to wait a long time before a single update is made → slow to converge
- Use stochastic gradient descent instead (which also include minibatch GD): instead of computing the gradient using every window, sample window(or batch of windows) repeatedly, and estimate the gradient, making update based on the estimated gradient after each window/batch of window
```python
# GD
while True:
	theta_gradient = evaluate_gradient(J, corpus, theta)
	theta = theta - alpha * gradient
# SGD
while True:
	window = sample_window(corpus)
	theta_gradient = evaluate_gradient(J, window, theta)
	theta = theta - alpha * gradient
```
- SGD even make learning better because it add noise to learning
- SGD make very sparse update in $\theta$ because it only compute gradient and make update for the vectors in the current sampled window. Technically we can still use the large parameter $\theta$ but we can update more efficiently by ***storing* each word vectors as a row vector in a matrix in memory**. Then we’d be able to randomly access and update that word vectors efficiently (another way is to make a hash for fast lookup)
## Negative sampling
Why two vectors → Easier for optimization. Average both the two word at the end
- You can implement the algorithm with just one vector per word, and it might actually improve performance
- How is it more complicated: when the context word is the same as the center word, the dot product become the square of the norm of vector → need to have special treatment for derivation → more complicated
Word2vec isn’t actually just one algorithm, but a **family of algorithm**, with 2 variants
- Skip-grams (SG): predict the **probability of context words, position independently, given center word**
- Continuous bag of words (CBOW): predict center word from (bag of) context words
→ Skip-grams feels more natural and is more commonly used

The loss in training was formulated based on sums of probability which is defined by naive softmax. However, the naive softmax is actually very computationally inefficient, and instead negative sampling is used

The intuition behind softmax (transfer of probability)
- Before going to how negative sampling works, we need to understand the intuition behind softmax. Softmax was formulated in such a way that when you maximize the term, you only maximize the probability of 1 context word that actually appeared, will appear, but you also minimize the probability of other words. It can be understood as a transfer of a bit of probability from all other words to this current context word
$$P(o|c)=\frac{\exp(u_{o}^Tv_{c})}{\sum_{w\in W}\exp(u_{w}^Tv_{c})}$$
- This is computationally expensive however, for each center word we would have to calculate the **sum of exponent of dot product between the center word’s vector and every other context word vectors**. And we’re considering every word as a center word
The more efficient negative sampling
- In standard word2vec is implemented with negative sampling, which basically train binary logistic regression for a **true pair** (center word with a word in its context window) versus several “**noise pairs**” (center word paired with random words)
- The objective function to *maximise* is still the average of sum of the loss for each center word t for all words inside a certain context, but for this loss is defined differently. Instead of just putting the dot product of context word and center word in the softmax, negative sampling put it through the log of the sigmoid function. 
$$J_{t}(\theta)=\log \sigma(u_{o}^Tv_{c})+\sum_{i=1}^k\mathbb{E}_{j\sim P(w)}[\log \sigma(-u_{j}^Tv_{c})]$$
- As the sigmoid is maximized, the dot product representing the similarity between the context word and center word is maximized. By taking the negative of the dot product and plug it into the sigmoid function, **maximizing the sigmoid will also minimize the similarity/probability of the noise words**
- This is equivalent to minimizing the negative log likehood as follow 
$$J_{sgns}(u_{0},v_{c},U)=-\log \sigma(u_{o}^Tv_{c})-\sum_{k\in sample}\log \sigma(-u_{k}^Tv_{c})$$
- About how sampling is done, rather than just sampling based probability of occurrence in the corpus or uniformly, instead they use the unigram distribution $U(w)$ of words but then take the power of $\frac{3}{4}$, specifically $P(w)=\frac{U(w)^{3/4}}{Z}$ This has the effect of **dampening the difference between common and rare words**, making rare words a bit more likely to be sampled but still not nearly as much as they would be if uniform distribution was used
- For **why a small sample would be enough**, first the random sample is meant to **represent the whole of the corpus**/vocabulary and second when we eventually meet the center word as the center word again, we would likely sample different words then so we will **gradually learn larger portion**s of the corpus
## Cooccurrence matrix & GloVe
Another way to construct the word vector is to count the number of times 2 words occur in each other’s context → co-occurrence matrix. 
- This would mean that for each word, there is a vector the size of the vocabulary representing the number of in-context (with a defined window size) co-occurrence of the word with other word
- Aside from using a window to catch co-occurrence, which gives some local semantic of the word, we can define the context based on the word-document, such as paragraphs or sentence, etc. This is referred to as “Latent Semantic Analysis”
There’s obviously some problem with this approach
- The words vector would be huge but sparse, considering that most words won’t likely co-occur with each other, at least not all the time to make a significant meaning. 
- This would require a lot of storage because the vectors are high dimensional. But more importantly, subsequent classification models will have sparsity issues with this structure, because there are more randomness and therefore models are noisier and less robust
One direction to tackle this problem is to perform dimensionality reduction with Singular Value Decomposition
![[Screenshot 2025-02-28 at 01.00.46.png]]
- Basically SVD states that you can decompose a random rectangular matrices into 3 component matrices, $A=U\Sigma V^T$ where U and V are formed from eigenvectors of $A^TA$ and $AA^T$ and $\Sigma$ contains a diagonal submatrix with diagonal containing “singular values”, which are conventionally sorted from largest to smallest downwards.
- Similar to the notion that the zero padding of $\Sigma$ make the last few rows of $V^T$ not actually doing anything, and that the singular values are ordered from largest to smallest down the diagonal, we can try to delete these smallest singular values, effectively removing the last few rows columns or U and V, reducing dimensions
- Running SVD on the raw count co-occurrence matrix actually makes it perform poorly, this is because unlikely what SVD expect is a normal distribution of errors, the actual corpus contains a lot of function words like “the”, “he” or “has” that are too frequent. We can mitigate this by trying reduce the impact of these function words on the co-occurrence matrix
- COALS is one effort of trying to do this, and in doing so the model actually was able to achieve the semantic meaning, similar to the analogies in word2vec

**GloVe**
The motivation for the GloVe algorithm is that there are strength and weaknesses in 2 approaches
- Co-occurrence matrix (COALS): has fast training and efficient use of statistics (know the entire matrix at time of calculation) but can mostly be used to capture word similarity only. Moreover, they also have a tendency to give disproportionate importance to large counts word
- Iterative ML (word2vec): can generate improved performance on other tasks and also capture complex patterns more than just word similarity, but it struggles to scales with large corpus size and have inefficient use of statistics
→ The idea is then to somehow encode meaning components using co-occurrence probabilities
A crucial insight to how it works is that the ratio of co-occurrence probabilities can encode meaning components
![[Screenshot 2025-02-28 at 01.22.10.png]]
→ For example, going from solid to gas is going from large to small, similar to going from ice to steam. But going from ice to steam is not similar to going from solid to water, which is not a meaning components
- To actually capture these meaning components as ratio of co-occurrence probabilities we use a log-bilinear model, which makes the vector differences become the probability ratio
$$\begin{align}
&w_{i}\cdot w_{j}=\log P(i|j) \\
&w_{x}\cdot (w_{a}-w_{b})=\log \frac{P(x|a)}{P(x|b)}
\end{align}$$
- Putting this in a loss function formulated as below, we aim to pull the bilinear dot product to be close to the log of the co-occurrence matrix (by computing the squared error between them), but we still learn this objective function iteratively. Additionally, just so that the very common word do not dominate, we cap the effect using the function $f$
![[Screenshot 2025-02-28 at 01.34.34.png]]
$$J=\sum_{i,j=1}^Vf(X_{ij})(w_{i}\cdot\tilde{w_{j}}+b_{i}+\tilde{b_{j}}-\log X_{ij})^2$$
- This result in a model with fast training, scalable to huge corpora, and have good performance even with small corpus and vectors
## Evaluation & Word senses
Evaluating word vectors: in general when doing evaluation in NLP, there is 2 type
- Intrinsic: evaluation on the specific subtask we’re working on. This is usually fast to compute, get you a good idea of the system but might not actually be helpful when using this subtask in another task
- Extrinsic: evaluation on a real task that uses this subtask. It can take a long time to compute accuracy since the real task is likely to be more complex than the subtask. It’s sometimes unclear if the subsystem is the problem or just its interaction with other subsystems

Intrinsic evaluations
- One intrinsic evaluation method is the idea of word vector analogy, where we can add and subtract meaning using word vectors to get analogies. We evaluate how well the cosine distance after addition captures the intuitive semantic and syntactic analogy. Sometimes the result would be the input word itself, so we need to discard it. Something to note is that the relationship is not always linear/parallel
![[Screenshot 2025-02-28 at 01.48.48.png]]
→ On analogy evaluation, GloVe outperforms every other model in overall score, but this might also be due to the amount/quality of data the model was trained on, which for GloVe was much better. One other factor that affect is the choice of dimension for the word vectors. It’s commonly agreed that 300 is the best
- Another intrinsic word vectors evaluation is to see how well the model mimic *human* judgement on word similarity. This basically means to just manually define and label similarity. What we can do is find the correlation between 2 word vectors to output their similarity score
Extrinsic evaluation
- One example where word vector should help directly is “named entity recognition”

Word senses: the word vector seems kind of counter intuitive when you realize that most words have a lot of meanings - word senses (especially common/old words), yet they are represented by only a single vector point
- Multiple vectors: the most natural way to approach this is to just have multiple vectors per word to represent the different senses. We can do this by clustering (the algorithm) word windows around 1 certain word, then retraining with each word assigned to multiple different clusters. This actually has its own flaw in that we manually cut up meanings of a word, when some meaning is that well separated (overlapping meanings)
- In practice you can do quite well with just 1 vector representing all senses of a word. This is called a linear superposition, which is simply a weighted sum, in standard word embedding like word2vec. The idea is that when you have learned the word vector with no regard to senses, the resulting vector already represent the expected meaning of the word across all senses with their frequency weighted
$$v_{\text{pike}}=\alpha_{1}v_{\text{pike}_{1}}+\alpha_{2}v_{\text{pike}_{2}}+\alpha_{3}v_{\text{pike}_{3}}$$
- A surprising result is that the vector, being as large as they are, are sparse enough that you can use sparse coding to reconstruct these word senses from the combined word vector
# Lecture 3 - Neural Network & Back propagation
## Neural Classifier for Named entity recognition (NER)
In Named entity recognition (NER), we are tasked to find names in text, by labelling word tokens, for example

![[Screenshot 2025-05-13 at 15.01.38.png]]

→ The tricky thing is that a name alone can have be different things in different context. For example, Paris can be a person’s name or a location’s name
→ This can be used to track mentions of particular entities in documents; **question answering** where answer are usually named entities and related **sentiment analysis** to entity under discussion
- One can even follow this by entity linking, using the found name to form a knowledge base (e.g. Wikipedia)

Using a neural classifier we can perform this task as such:
- Idea: Classify each word using its context window of neighboring words
- First we, concatenate word vectors of surrounding context words within a context window
- Then we train a logistic (or softmax) classifier on hand-labelled data to input the concatenated vector to output a label for the center word (i.e. a probability for each class)
- For example, if we want to classify “Paris” in a sentence into whether it’s a location or not
![[Screenshot 2025-05-13 at 15.31.51.png]]
→ If window length is 2, 2 adjacent word on each side is taken as the context, and the resulting vector is the window vector  $X_{\text{window}}\in \mathbb{R}^{5d}$
- Then to classify all words, we run the classifier on the window vector centered around each word in the sentence
Usual suspects: to train a neural classifier, we use supervised learning where we have a training dataset of input to output mappings
$$\{ x_{i},y_{i} \}^N_{i=1}$$
where $x_{i}$ are input words with a certain dimension and $y_{i}$ are labels (classes) we try to predict

Now when it comes to a classifier, all it does is it forms a linear decision boundary, that is learned through parameters $\theta$. 
- We will have multiple weight matrices $W$ that is represented as a linear unit for each classes, and when put through a softmax classifier, we get the distributed probabilities for each class
- Keep in mind x here is only sparse one-hot coding for words
$$p(y|x)=\frac{\exp(W_{y}x)}{\sum_{c=1}^C\exp(W_{c}x)}$$
Since linear decision boundary can be limiting, we can form a neural network classifier where we not only learn W but also the distributed representation for words
- That means we will basically transform x to an intermediate layer vector space for easy classification with a softmax classifier. This help us learn intermediate representations of the word spaces. Conceptually, it is as if we put an **embedding layer** $x=Le$ in between.
- We can stack these layer upon each other, and with the help of non-linearity, we can re-represent and compose data multiples, giving a non-linear classifier. 

Cross-entropy Loss
- To maximize probability of correct class y or minimizing probability of other classes is equivalent to the **cross entropy** (in information theory)
- Let the ground truth probability be p, and the computed (approximated) model probability be q. The cross entropy is summed over every classes c as
$$H(p,q)=-\sum_{c=1}^Cp(c)\log q(c)$$
- If there is already a ground truth for classification, then the ground truth probability would drive to 1 for one class and 0 for all other classes. Thus, if we have a labelled example $x_{i},y_{i}$ then the cross entropy for that example would fallback into the **negative log likelihood** of computed model probability over true class given input data
$$-\log q(y_{i}|x_{i})$$
Finally, when examine the structure of logistic regression unit and see that it contains a linear transformation of input features (representations) followed by the sigmoid non-linear function
$$h_{w,b}=f(w^{T}x+b),\text{ where } f(z)=\frac{1}{1+e^{-z}}$$
- We then notice that a neural network is equivalent to running **several logistic regression at the same time**, in parallel or on top of each other
- We don’t need to decide the **explicit features** these intermediate logistic regression unit are trying to predict, the loss function will direct the neural network to **learn that all by itself**
![[Screenshot 2025-05-13 at 17.20.58.png]]
Notation for neural network layer
- Concretely, we have multiple neurons, each taking in multiple output from previous layer. These neuron compute a weighted sum of these outputs and pass it through a non-linear function to get their output
- In matrix notation that is$$z=Wx+b,a=f(x)$$where z is a vector representing the vectorized output for each neuron, and the activation function $f(z)$ is applied element-wise

Non-linearities: why do we need non-linearities in the first place
- To give a bigger picture, the first non-linear function proposed was very simple threshold unit, but this threshold has no gradient and we cannot perform efficient gradient-based optimization based on it, so overtime different non-linear function have been used
![[Screenshot 2025-05-13 at 18.14.03.png]]
- The logistic function (or sigmoid function) is used in **binary classification**, but it show a tendency to drive weight to large values, and since there’s no negative values people suggested the tanh, which is basically the **rescaled and shifted** sigmoid
- Even though these 2 are still used, nowadays the first thing that comes to mind is the ReLU, because it trains **quickly** and performs well due to good gradient backflow (?)
![[Screenshot 2025-05-13 at 18.18.51.png|400]]
- Even so, it has a **negative “dead zone”**, and recent proposals have been made to mitigate this, such as Leaky ReLU, Swish or GELU. These are often used with Transformer
→ In general, non-linearities allow us to approximate complex function. 
- Although there is optimization benefit to stacking multiple affine transform unit on top of each other, they all fit one single linear function because extra layers can be compiled down to a single affine transform
- With layers that include non-linearities, the neural network can approximate **any complex function**.
## Computing Gradients by Hand
Recall that to train the neural network, we perform stochastic gradient descent by updating the parameter in the direction opposite to the **slope of the loss function** using a certain **learning rate**
$$\theta^{\text{new}}=\theta^{\text{old}}-\alpha \nabla_{\theta}J(\theta)$$
- We have performed the differentiation by hand for word2vec, but neural network architecture varies with different functions applied in different orders
- So the question is how to compute gradient in a structured way? We first learn to compute it by hand, then we will go on to the backpropagation algorithm, for automatic differentiation

**Single variable derivatives**: Going from the start, we have the basic gradients, of a scalar input, scalar output function, which is defined as 
$$\frac{df}{dx}=\lim_{ \Delta x \to 0 } \frac{f(x+\Delta x)-f(x)}{\Delta x} $$
- It is also the **slope of the tangent** to the graph of the function at any given point
- We think of it as the **rate of change** - how much the output function change if we change the input **a bit** (an infinitesimal amount)
e.g. $\frac{d}{dx}x^3=3x^2$
- At x = 1, if we change x a bit the change in f will be 3 times a much as the change in x. 
→ This is like **Newton’s approximation**, where 
$$f(x)\approx f(x_{0})+\left.\frac{df}{dx}\right|_{x=x_{0}}(x-x_{0})\iff\Delta f\approx \frac{df}{dx}\Delta x$$
Then we move on to **partial derivatives**. Consider multiple variable function with n inputs and 1 outputs. We represent the inputs as a single vector x
$$f(\mathbf{x})=f(x_{1},x_{2},\dots,x_{n})$$
→ Then for each element of the input, the partial derivatives is the derivative of the function with respect to that element
$$\frac{\partial f}{\partial x_{i}}=\lim_{ \Delta x_{i} \to 0 } \frac{f(x_{1},\dots,x_{i}+\Delta x_{i},\dots,x_{n})-f(x_{1},\dots,x_{i},\dots,x_{n})}{\Delta x_{i}} $$
And the gradient of the function is the vector of partial derivatives with respect to each input
$$\frac{\partial f}{\partial \mathbf{x}}=\begin{bmatrix}\displaystyle
\frac{\partial f}{\partial x_{1}},\frac{\partial f}{\partial x_{2}},\dots,\frac{\partial f}{\partial x_{n}}
\end{bmatrix}$$

Now if you go beyond that, considering a function of n inputs and **m outputs**
$$f(\mathbf{x})=\begin{bmatrix}\displaystyle
f_{1}(x_{1},x_{2},\dots,x_{n}),\dots,f_{m}(x_{1},x_{2},\dots,x_{n})
\end{bmatrix}$$
The **Jacobian matrix** is a generalization of the gradient, which compute the partial derivatives of each of the m outputs with respect to each of the n inputs, resulting in a **mxn matrix**
$$\frac{\partial f}{\partial \mathbf{x}}=\begin{bmatrix}
\displaystyle\frac{\partial f_{1}}{\partial x_{1}}&\cdots &\displaystyle\frac{\partial f_{1}}{\partial x_{n}} \\
\vdots & \ddots & \vdots \\
\displaystyle\frac{\partial f_{m}}{\partial x_{1}}&\cdots &\displaystyle\frac{\partial f_{m}}{\partial x_{n}}
\end{bmatrix}\quad \text{or} \quad \left( \frac{\partial f}{\partial \mathbf{x}} \right)_{ij}=\frac{\partial f_{i}}{\partial x_{j}}$$


Then the idea of a neural network is multilevel **composition of functions**: a layer of neurons takes in input vector x and output some other vector y (each neuron correspond to the m outputs), which is then inputted into another layer, which output another vector z
→ When this happen, you compute the gradient **using the chain rule**
Just as with single variable functions, where we multiply derivatives
$$\frac{dz}{dx}=\frac{dz}{dy} \frac{dy}{dx}$$

For matrix calculus, we multiply Jacobians
$$\begin{align}
&\mathbf{h}=f(z) \\
&z=\mathbf{W}\mathbf{x}+\mathbf{b} \\
&\frac{\partial \mathbf{h}}{\partial x}=\frac{\partial \mathbf{h}}{\partial z} \frac{\partial z}{\partial x}
\end{align}$$
Let’s consider this piece by piece. First the activation function is applied element wise, that is
$$h_{i}=f(z_{i})\text{ where } \mathbf{h},z\in \mathbb{R}^n$$where $f$ is a single input, single output function.
→ However, the activation function still has n inputs and n outputs, so the gradients is still an nxn Jacobian. But since each output element is affected by only the corresponding input element, partial derivatives for output-input pair of different rows will be 0
$$\left( \frac{\partial \mathbf{h}}{\partial z} \right)_{ij}=\frac{\partial h_{i}}{\partial z_{j}}=\begin{cases}
f'(z_{i}) & \text{if } i=j \\
0 &\text{otherwise}
\end{cases}$$
Thus
$$\frac{\partial \mathbf{h}}{\partial z}=\begin{bmatrix}
f'(z_{1}) & \cdots & 0 \\
\vdots & \ddots & \vdots \\
0 & \cdots &f'(z_{n})
\end{bmatrix}=\text{diag}(f'(z))$$

Now for matrix multiplication, matrix calculus gradient work the exact same as single variable gradient
$$\begin{align}
& \frac{\partial}{\partial \mathbf{x}}(\mathbf{W}\mathbf{x}+\mathbf{b})=\mathbf{W} \\
& \frac{\partial}{\partial \mathbf{b}}(\mathbf{W}\mathbf{x}+\mathbf{b})=\mathbf{I} \\
& \frac{\partial}{\partial \mathbf{u}}(\mathbf{u}^T\mathbf{h})=\mathbf{h}^T
\end{align}$$

A simple **neural network gradient**
![[Screenshot 2025-05-17 at 10.36.37.png]]
Say we have this neural network, where x is the input vectors. To compute the prediction, we follow
$$\begin{align}
&\mathbf{h}=f(\mathbf{W}\mathbf{x}+\mathbf{b}) \\
&s=\mathbf{u}^T\mathbf{h}
\end{align}$$
For example, if we want to find $\displaystyle \frac{ \partial s }{ \partial \mathbf{b} }$, using the chain rule, first we break the functions down to manageable compositions
$$\mathbf{h}=f(z),z=\mathbf{W}\mathbf{x}+\mathbf{b}$$
Then by the chain rule
$$\begin{align}
\frac{ \partial s }{ \partial \mathbf{b} } &=\frac{ \partial s }{ \partial \mathbf{h} } \frac{ \partial \mathbf{h} }{ \partial z } \frac{ \partial z }{ \partial \mathbf{b} } \\
&=\mathbf{u}^T\text{diag}(f'(z))\mathbf{I}
\end{align} $$
So how does this really look like? Since $\mathbf{u},\mathbf{h},z$ have the same dimension
$$\begin{bmatrix}
u_{1}&u_{2}&\dots &u_{n}
\end{bmatrix}\begin{bmatrix}
f'(z_{1})&\cdots&0 \\
\vdots&\ddots&\vdots \\
0&\cdots&f'(z_{n})
\end{bmatrix}=\begin{bmatrix}
u_{1}f'(z_{1})&\cdots&u_{n}f'(z_{n})
\end{bmatrix}$$
So it is as if we are multiply element wise the vectors $\mathbf{u}$ and $f'(z)$, for that we have a notation called the **Hadamard product**
$$\frac{ \partial s }{ \partial \mathbf{b} } =\mathbf{u}^{T} \odot f'(z)$$

Now suppose we also want to compute 
$$\frac{ \partial s }{ \partial \mathbf{W} }=\frac{ \partial s }{ \partial \mathbf{h} } \frac{ \partial \mathbf{h} }{ \partial z } \frac{ \partial z }{ \partial \mathbf{W} }$$
Notice that the first part of this product is similar to that of the previous one. This means that the 2 gradient share the same component gradient. In a neural network, that happens a lot, so we want to avoid duplicated computation and just reuse it.
Thus
$$\frac{ \partial s }{ \partial \mathbf{W} } =\delta \frac{ \partial z }{ \partial \mathbf{W} },\frac{ \partial s }{ \partial \mathbf{b} } =\delta \frac{ \partial z }{ \partial \mathbf{b} } \quad\text{where}\quad\delta=\frac{ \partial s }{ \partial \mathbf{h} } \frac{ \partial \mathbf{h} }{ \partial z }=\mathbf{u}^{T} 
\odot f'(z)$$
- $\delta$ is known as the **upstream gradient** and the rest after that is called **local input signal**
- The upstream error signal that **arrives at** a hidden layer has the same dimension as that hidden layer #hmm This is because gradient with respect to the scalar output (or the scalar loss function) is the vector of partial derivatives with respect to each component of the hidden layer output.
Here is where we need to be careful, because gradients with respect to a matrix is not defined clearly. 
- It’s useful, especially in deeply composited function like neural network, to assess the shape of the gradient/output. 
- In the purest idea, we think of such gradient as yet another multivariable gradient, so each entry in the matrix is one input variable. There is 1 output s, and nm inputs, so the Jacobian would be 1 by nm.
- However, if we use this in the gradient descent update of the matrix $\mathbf{W}$, the shape won’t match
→ We use the **shape convention**, where the shape of the parameter is preserved in shape of the gradient. Thus
$$\frac{ \partial s }{ \partial \mathbf{W} } =\begin{bmatrix}\displaystyle
\frac{ \partial s }{ \partial \mathbf{W}_{11} }&\cdots  &\displaystyle\frac{ \partial s }{ \partial \mathbf{W}_{1m} } \\
\vdots&\ddots&\vdots \\
\displaystyle\frac{ \partial s }{ \partial \mathbf{W}_{n1}}&\cdots&\displaystyle\frac{ \partial s }{ \partial \mathbf{W}_{nm} }  
\end{bmatrix}$$
Going back to chain rule derivative, we know that
- $\mathbf{\delta}$ of dimension 1 by n (because it is the Hamadard product of transpose of $\mathbf{u}$) is going to be in the answer, and the other term should be $\displaystyle\frac{ \partial s }{ \partial \mathbf{W} }=\mathbf{x}$, which is m by 1
- Oddly, enough the answer is the outer product of the 2 vectors #hmm 
$$\frac{ \partial s }{ \partial \mathbf{W} } =\delta^T\mathbf{x}^T$$
- Checking the dimension, it works out miraculously, since we need the final gradient to be in n by m shape.
As for how that works, we need to look into the gradient of 
$$\frac{ \partial \mathbf{z} }{ \partial \mathbf{W} } $$
where we notice that for each element of $\mathbf{z}_{i}$, only entries of the form $\mathbf{W}_{ij}$ (or gradients in row $\mathbf{W}_{i}$) is used in computing that element. So the gradient would exist only for those connections
$$\frac{ \partial z_{i} }{ \partial W_{ij} }= \frac{ \partial  }{ \partial W_{ij} } \mathbf{W}_{i}\mathbf{x}+\mathbf{b}=\frac{ \partial  }{ \partial W_{ij} } \sum_{k=1}^{m} W_{ik}x_{k}=x_{j}$$
Thus the gradient of z with respect to W is an n by nm matrix (not accounting for shape convention)
$$\frac{ \partial \mathbf{z} }{ \partial \mathbf{W} } =\begin{bmatrix}
(x_{1}&\cdots&x_{m})&0&\cdots&0&\cdots &0&\cdots&0 \\
0&\cdots&0&(x_{1}&\cdots &x_{m})&\cdots &0&\cdots&0 \\
&\vdots&&&\vdots&&\ddots&&\vdots \\
0&\cdots&0&0&\cdots&0&\cdots&(x_{1}&\cdots &x_{m})
\end{bmatrix}$$
Now multiplied that by the upstream gradient $\delta=\mathbf{u}^{T} \odot f'(z)$ we get
$$
\begin{align}
\frac{ \partial s }{ \partial \mathbf{W} } &=\begin{bmatrix}
u_{1}f'(z_{1})&\cdots&u_{n}f'(z_{n})
\end{bmatrix}\begin{bmatrix}
(x_{1}&\cdots&x_{m})&0&\cdots&0&\cdots &0&\cdots&0 \\
0&\cdots&0&(x_{1}&\cdots &x_{m})&\cdots &0&\cdots&0 \\
&\vdots&&&\vdots&&\ddots&&\vdots \\
0&\cdots&0&0&\cdots&0&\cdots&(x_{1}&\cdots &x_{m})
\end{bmatrix} \\
&=\begin{bmatrix}
\delta_{1}x_{1}&\cdots&\delta_{1}x_{m}&\delta_{2}x_{1}&\cdots&\delta_{2}x_{m}&&\cdots&&&\delta_{n}x_{1}&\cdots&\delta_{n}x_{m} \\
\end{bmatrix}
\end{align}$$
Reshape this into the shape convention we get
$$\frac{ \partial s }{ \partial \mathbf{W} } =\begin{bmatrix}
\delta_{1}x_{1}&\cdots&\delta_{1}x_{m} \\
\vdots&\ddots&\vdots \\
\delta_{n}x_{1}&\cdots&\delta_{n}x_{m}
\end{bmatrix}=\begin{bmatrix}
\delta_{1} \\
\vdots \\
\delta_{n}
\end{bmatrix}\begin{bmatrix}
x_{1}&\cdots&x_{m}
\end{bmatrix}=\delta^{T} \mathbf{x}^T$$
Similarly, $\displaystyle\frac{ \partial s }{ \partial \mathbf{b} }=\mathbf{h}^{T} \odot f'(z)$ is a row vector. However, shape convention say the gradient should be a column vector because $\mathbf{b}$ is a column vector
→ There is a disagreement between the Jacobian form and shape convention
- Use Jacobian as much for computation, but reshape answer to follow shape convention at the end
- Use shape convention to make sure the dimension match in the end

## Backpropagation
Doing gradient computation by hand is obviously not practical or maintainable on a large scale. Backpropagation requires 2 idea
- Taking derivative using the multivariate chain rule
- Re-using derivatives compute for higher layers to compute derivative for lower layers to minimize computation

Computation graphs: software represent neural network computation as graph, where
- Source nodes nodes are inputs: notice how we treated input features and parameters as inputs to the computational graphs
- Interior nodes are operations, i.e. a function
e.g. For $s=\mathbf{u}^T\mathbf{h},\mathbf{h}=f(z),z=\mathbf{W}\mathbf{x}+\mathbf{b}$
![[Screenshot 2025-05-18 at 22.35.16.png]]
→ Edges represent intermediate variables as result of functions being passed forward to the next function
→ Computing the final result from the graph is called **forward propagation**

After perform backpropagation, we trace backward along the edges to compute gradient, passing back upstream gradient for nodes to use to compute their downstream gradients
![[Screenshot 2025-05-18 at 22.36.43.png]]
Zooming into one single node
![[Screenshot 2025-05-18 at 22.38.13.png]]
- The node receive an upstream gradient, which is the gradient of the result with respect to the output of the node
- This is used to pass to the node behind it, whose input was passed to compute the output in forward propagation. Now the **downstream gradient**, which is with respect to the input (or output from the last node), is computed using the chain rule.
- To use the chain rule, we need the **gradient of output with respect to input** specific to the node. This is called **local gradient**
→ Thus: downstream gradient = local gradient x upstream gradient

Now what if that node receive multiple inputs. The goal is still to pass backward the upstream gradient to all input variables of the node
- We are given $\displaystyle\frac{ \partial s }{ \partial z }$ and we are supposed to find $\displaystyle \frac{ \partial s }{ \partial x }$ and $\displaystyle\frac{ \partial s }{ \partial y }$.
- Intuitively, the local gradient are $\displaystyle\frac{ \partial z }{ \partial x }$ and $\displaystyle\frac{ \partial z }{ \partial y }$. And the downstream gradient is computed separately for each input
- Thus $$\frac{ \partial s }{ \partial x } =\frac{ \partial s }{ \partial z } \frac{ \partial z }{ \partial x } ,\frac{ \partial s }{ \partial y } =\frac{ \partial s }{ \partial z } \frac{ \partial z }{ \partial y } $$

Let’s now take a simple example, albeit not what is usually seen in a neural network, but is good demonstration nonetheless
![[Screenshot 2025-05-18 at 22.59.00.png]]
Given a series of forward propagation step as follow
$$\begin{align}
a&=x+y \\
b&=max(y,z) \\
f&=ab
\end{align}$$
Given also that x=1, y=2, z=0, we are to compute $\displaystyle\frac{ \partial f }{ \partial x },\frac{ \partial f }{ \partial y },\frac{ \partial f }{ \partial z }$
- First we perform the forward pass
$$\begin{align}
a&=x+y=3 \\
b&=max(y,z)=2 \\
f&=ab=6
\end{align}$$
- Then we start backward propagation, starting from $\frac{ \partial f }{ \partial f }$, computing local gradient and downstream gradient along the way
$$\begin{align}
&\frac{ \partial f }{ \partial a } =b=2,\frac{ \partial f }{ \partial b } =a=3 \\
&\frac{ \partial a }{ \partial x } =1\implies \frac{ \partial f }{ \partial x } =\frac{ \partial f }{ \partial a } \frac{ \partial a }{ \partial x } =3 \\
&\frac{ \partial a }{ \partial y } =1,\frac{ \partial b }{ \partial y } =\mathbb{1}(y>z)=1 \implies \frac{ \partial f }{ \partial y } =\frac{ \partial f }{ \partial a } \frac{ \partial a }{ \partial y } +\frac{ \partial f }{ \partial b } \frac{ \partial b }{ \partial y } =2 \\
&\frac{ \partial b }{ \partial z } =\mathbb{1}(z>y)=0\implies \frac{ \partial f }{ \partial z } =\frac{ \partial f }{ \partial b } \frac{ \partial b }{ \partial z } =0
\end{align}$$
An important point to node here is of how chain rule works in a multivariable context
- If 1 input is used to compute multiple intermediate variable, which are eventually used to compute the final result, the gradients sums at outward branches

More concretely, Given a variable x, and 2 function a(x) and b(x). a(x) and b(x) is used to compute y as 
$$y=f(a(x),b(x))$$
We will have
$$\frac{ \partial f }{ \partial x } =\frac{ \partial f }{ \partial a } \frac{ \partial a }{ \partial x } +\frac{ \partial f }{ \partial b } \frac{ \partial b }{ \partial x } $$

To get an intuition at what the different operations do to gradients during backpropagation, let’s consider the 3 operations in the example
- The “+” operation has a local gradient of 1 for every input, so it simply **distributes** the upstream gradient to downstream node, keeping gradient the same
- The “max” node has an effect of **routing** the gradient, since its gradient is 1 for the actual maximum input, and 0 for the rest → route upstream gradient to only 1 of the 
- The “\*” node **switches** the gradient, so the upstream gradient is scaled by the other multiplier’s value at the other branch (input variable) and vice versa
![[Screenshot 2025-05-18 at 23.28.55.png]]
Finally, we have to be mindful about efficiency, a backward pass should reuse upstream gradient for all downstream gradient that needs it. 
- This means that we can’t traverse the graph one variable at a time, we need to do a BFS in the correct order to compute every upstream gradient before their respective downstream gradients

**Back propagation implementation**: The complete and generic procedure of backpropagation in computation graph is as follow
- First we perform forward pass. To do so, we need a **topological order** to compute dependencies before those depends on the dependencies
- Second, we perform backward pass. Output gradient is initialized as 1, and we traverse nodes in **reverse order**. Again, we compute gradient with respect to (w.r.t) each node’s **output** (downstream) using **local gradient** and gradient w.r.t its **successor** (upstream)
- We must be careful to **sums the gradient passed on from all outward path** from the out (which have the same forward prop value)
- If this is done correctly, forward and backward propagation should have the **same time complexity**. In general, neural network have **layered structure** so we can use matrix calculus and Jacobian for quick local gradient computation
As to how the differentiation is done in code, gradient computation should be automatically inferred from **symbolic expression from the forward propagation**
- So each node type needs to know how to **compute its output** AND how to **compute its gradient**
- However, this automatic properties turns out to be not the most efficient way to do things with too much granularity. That is, when modular layers and nodes are defined with their forward propagation, **the writer** should include an efficient expression of the gradient themselves
→ These bigger modules with simplified gradient can speed up automatic differentiation, and their implemented gradient will still be automatically derived in complex composition
- One more thing, when implementing back propagation, we must **record forward pass’s result** (even intermediate result) inside a cache (e.g. class’s instance variables) so that it can be used in backward pass’s expression
```python
class MultiplyGate():
	def forward(x, y):
		z = x * y
		self.x = x
		self.y = y
		return z
	def backward(dz): # upstream 
		dx = self.y * dz
		dy = self.x * dz
		return [dx, dy]
```

Lastly, **gradient checking**: When implementing these gradients, we can check if our computation is correct using gradient checking, which just takes the difference quotient to both side by a tiny amount h
$$f'(x)=\frac{f(x+h)-f(x-h)}{2h}$$
where h = 1e-4
- This is easy to implement correctly, but inefficient because we have to tweak each input (scalar) and perform 2 forward pass each time. Moreover, the it is, in the end only an approximation
- As to why we used both side computation, it’s simply because it’s more stable
→ This is much less needed when it was before, when gradient were being implemented (in backward function)

# Lecture 4 - Dependency Parsing
