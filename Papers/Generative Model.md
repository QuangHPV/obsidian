# Multivariate Probability Theory
Distribution: a function that maps a random variable to a probability of that random variable having a certain value
Joint distribution: model the distribution of 2 (sets of) random variables 
Bivariate distribution
Marginal distribution. 
Conditional distribution
Multivariate distribution. 
IID
Multinomial and Multi normal (Multivariate Gaussian) distribution
# Generative vs Discriminative Modeling 
Discriminative vs generative modeling is taken in the context of **statistical classification**, not generative AI
- Discriminative model learns a decision boundary between the data points in the space to perform classification. In the statistical sense, it learns a conditional probability $P(Y|X=x)$
- Generative model learns the distribution of data across the space, which can be used to compute the posterior probability to perform classification
Formally, a generative model learns a joint distribution over the observable variable $X$ and the target variable $Y$
$$P(X,Y)$$
Generative model such as this are also called **generative classifiers**. Generative classifier can be used for application beyond classification, such as generating a random instance based on the distribution learned by the model
# Maximum likelihood estimation
# Probabilistic Graph Models

VAE is a type of Probabilistic Graph Model. We give a brief introduction to Probabilistic Graph Model

It begins with the Bayesian networks
- Given a set of **variables** we want to predict a certain **label**. In the pure probabilistic sense, predicting means having a distribution for the label over all possible outcomes. Even in scenarios where labels are discrete (binary as the minimum complexity), the number of possible outcome would be exponential to the number of variables. 
- To mitigate this, Naive Bayes represent these outcomes by assuming that variables are independence. This way the probability conditioned on the **variables** can be written as a product of individual distribution
$$P(y,x_{1},\dots,x_{n})=p(y)\prod_{i=1}^np(x_{i},y)$$
- However, among variables there do exists dependencies and so Bayesian network is introduced to represent these dependencies. This is done by choosing a small number of **ancestor variables** that each variable depends on, forming a DAG. Then for each possible outcome of the ancestor variables, the probability distribution of the current variable is computed, generating a tabular representation format, which are also called **conditional probability distribution**.
# Variational inference & ELBO
Fast forward to inference, meaning using these probability distribution representation to answer useful questions, such as marginal inference (summing all possible outcome, what is the probability that the label is of a certain value), or MAP inference
- Inference of these types are often **intractable** (no efficient algorithm exist to solve in a reasonably short amount of time). Thus approximation methods have been created to approximate the result in a reasonable amount of time
- Among them is a class of inference techniques called sampling-based inference, which produces answer by repeatedly generating random numbers from a distribution of interest. Typical sampling-based inference methods include MCMC and Gibbs sampling. However they all have critical shortcomings, e.g. choosing sampling technique is not always straightforward
- **Variational inference** is an alternative approximation method. The main idea is to treat inference as an optimization problem. Instead of trying to infer directly from target distribution $p$, we choose a tractable class of distribution $Q$ and find the distribution $q\in Q$ that is most similar to $p$, hence an optimization problem.
- As with all optimization problem, we want to define our parameters (the class $Q$) and the optimization objective. Since the objective is to minimize similarity between 2 distribution, we need to capture that similarity. Enters **Kullback-Leibler divergence** (KL divergence in short). It’s called a divergence because it’s not symmetric and therefore not strictly a distance metric.
$$KL(q||p)=\sum_{x}q(x)\log \frac{q(x)}{p(x)}$$

It’s a good opportunity to slow down and explain this clearly, because this idea of variation inference will come up later in VAE and Diffusion model
- On a generic untractable and undirected model …
- The objective for variational inference involve extracting the normalization term $Z(\theta)$ out of the KL divergence to get the tractable objective
$$
\begin{align}
J(q)&=KL(q||\tilde{p})=\sum_{x}q(x)\log \frac{q(x)}{\tilde{p}(x)} \\
&=\sum_{x}q(x)\left( \log \frac{q(x)}{p(x)Z(\theta)} \right) \\
&=\sum_{x}q(x)\log \frac{q(x)}{p(x)}-\sum_{x}q(x)\log Z(\theta) \\
&=\sum_{x}q(x)\log \frac{q(x)}{p(x)}-\log Z(\theta) \\
&=KL(q||p)-\log Z(\theta)
\end{align}
$$
- This means that $\log Z(\theta)$, which is called the log partition function is bounded below by the negative objective
$$\log Z(\theta)=KL(q||p)-J(q)\geq -J(q)$$

Then we go on to learning, which is the task of fitting a model given a dataset, i.e. estimating a distribution
- Since we’re estimating an unknown distribution, we turn again to minimizing the divergence between our estimated distribution $p$ and the true distribution $p^*$, using KL divergence
$$KL(p^*||p)=\sum_{x}p^*(x)\log \frac{p^*(x)}{p^*(x)}=H(p^*)-\mathbb{E}_{x\sim p^*}[\log p(x)]$$
- But the first quantity does not depend on our changing parameter, so the problem turn into **maximizing the expected log-likelihood** $\mathbb{E}_{x\sim p^*}[\log p(x)]$ (likelihood is where you have data and you get a function of the parameters). We can further generalize this using a loss function, where instead of using logarithm, we can choose a **loss function** that is suitable for the task at hand. For example, classification (structured prediction) will benefit from Cross Entropy Loss.
- Now there is the concept of **latent variable models** in which we have unobserved variables that might be affecting the distribution of interest. That is, we are only presented with data with certain variables, but there are hidden variables that can be useful. We want to introduce those unobserved latent variables into our model, so that even without ever seeing any detail about them, we can leverage them for prediction: $p(x,z)=p(x|z)p(z)$
# Latent variable models & EM
The concept of latent variable refers to variables that is **never ever observed**. 
- In probabilistic modeling in general, you have a set of features, called variables, whose joint distribution gives the real model over. Sometimes these variables are observed in the data, other times there are some which cannot be observed. 
- Latent variable model **postulate upon these latent variables** to give more accurate modeling, whether generative or discriminative

Concretely, latent variable models (LVM) learn a joint distribution of the observed and latent variables
$$p(x,z;\theta)$$
Example: Gaussian Mixture Model
- In GMM, each data point is a tuple $(x_{i},z_{i})$ where the observed variables may be multidimensional $x_{i}\in R^d$ while the latent variable is one-dimensional, finite, discrete $z_{i}\in \{ 1,2,\dots,K \}$
- The joint distribution is then a **directed model** $$p(x,z)=p(x|z)p(z)$$ where $p(z=k)=\pi_{k}$ for a vector of class probabilities $\pi$ and $$p(x|z)=\mathcal{N}(x;\mu_{k},\Sigma_{k})$$which means that we postulate the assumption of there being K clusters among the data, and for each cluster, the distribution is multivariate Gaussian (because $x$ is multivariate)
- Then our model is a mixture that is the marginal probability with respect to $x$, hence the name “Gaussian Mixture Model”
$$p(x)=\sum_{k=1}^Kp(x|z=k)p(z=k)=\sum_{k=1}^K\pi_{k}\mathcal{N}(x;\mu_{k},\Sigma_{k})$$

**Learning** a Latent Variable Model requires maximizing the *marginal log-likelihood* of the data (observed variables)
$$\log p(D)=\sum_{x\in D}\log p(x)=\sum_{x\in D}\log\left( \sum_{z}p(x|z)p(z) \right)$$
- This is more difficult than regular log-likelihood due the summation term inside the logarithm that **cannot be expanded into a closed form**. Thus there requires specialized algorithm for LVM learning. One such algorithm is Expectation-Maximization (EM)
- EM is based on 2 observation. One is that if latent variable z is seen we can optimize using a closed form solution for $p(x,z)$. Two is that knowing the parameter $\theta$ we can compute the posterior for the latent variable $p(z|x;\theta)$ (depends on the model)
- As an example, for the GMM, using Bayes’ Theorem the posterior may be computed as$$p(z|x;\theta_{t})=\frac{p(z,x;\theta_{t})}{p(x;\theta_{t})}=\frac{p(x|z;\theta_{t})p(z;\theta_{t})}{\sum_{k=1}^Kp(x|z_{k};\theta_{t})p(z_{k};\theta_{t})}$$since the latent variable is only finite and 1 dimensional we can compute a vector representation of the posterior distribution.
- So what EM does it to first “hallucinate” values for $z$ as if it wasn’t a latent variable. By “hallucinate”, we mean to take the posterior computed above to estimate an expectation (thus expectation) for the **log-likelihood** given the other variables $x$
$$\mathbb{E}_{z\sim p(z|x)}\log p(x,z|\theta)$$
- Then, we maximize (thus maximization) this expected log-likelihood over the rest actually observed variables as always, and now since the summation term is brought out of the logarithm, we can derive a closed form and use regular MLE to update parameter $\theta_{t}$ iteratively.
$$\theta_{t+1}\leftarrow\arg\max_{\theta}\sum_{x\in D}\mathbb{E}_{z\sim p(z|x;\theta_{t})}\log p(x,z|\theta_{t})$$
- By iterating these 2 steps repeatedly, the updates converges.
→ The marginal likelihood is always increased at each iteration. And since it has global maximum, it will eventually converge. But it’s not guaranteed to converge at global optimum and often converge at local optimum. The behavior of local optimum convergence is heavily sensitive to parameter initialization 
# Auto-encoding Variational Bayes
About calculus of variations
Deep generative modeling
Maximizing the ELBO
Auto-encoding variational Bayes
# Generative adversarial nets
# Stochastic processes
Markov chain
# Denoising Diffusion Probabilistic Model
Diffusion models: markov chain, stochastic processes, forward processes, backward processes, KL divergence
# Text-to-Image
# Video and 3D tasks