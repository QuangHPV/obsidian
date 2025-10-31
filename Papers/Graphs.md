# PageRank
Graphs in PageRank formulation are concerned with a particular graph formulation
- Directed graph: The notion of in-degree and out-degree
- The stochastic matrix: where each row represent outward transition probability from a state and sums to 1. The left stochastic matrix is the transpose of the stochastic matrix, where each column sums to 1. This also means that the rows in the inward transition probability
$$
\begin{align}
&A=\begin{bmatrix}
1 & 2 & 0 \\
4 & 0 & 2 \\
3 & 5 & 1 \\
\end{bmatrix},D=\begin{bmatrix}
3 & 0 & 0 \\
0 & 6 & 0 \\
0 & 0 & 9
\end{bmatrix},P=\begin{bmatrix}
\frac{1}{3}& \frac{2}{3} & \frac{1}{3} \\
\frac{2}{3}& 0& \frac{5}{9} \\
0& \frac{1}{3}& \frac{1}{9}
\end{bmatrix} \\
&PD=A^{T}
\end{align}
$$
- The random walk: a random walk is a stochastic process that describe a sequence of random steps on a mathematical space. In this case, the space are neighbors in the graphs. The next step is chosen probabilistically and depends only on current position

PageRank
- At a given node, score is aggregated from inward edges and and distributed uniformly to outward edges
- At the position of an user, this process models the random walk the user take, where the transition probability converges into a stationary distribution
- Starting from Ergodic theorem, which states that an irreducible and aperiodic Markov chain will always converge to its unique stationary distribution no matter the starting point
- PageRank takes this model and start consider periodic and reducible Markov Chain. It argues that if at any point, the random surfer have a chance to jump randomly to any node in the graph, then he won’t get stuck in cycles and the reducibility problem is resolved
$$\pi=(1-\alpha)P\pi+\alpha  \frac{1}{n}\mathbf{1}$$
- To solve for PageRank values, it might be tempting to just solve the identity matrix equation for the probability vector
- However, it has been empirically observed that just iterating the recursion can be more scalable due to solving the equation taking $O(n^3)$ times

Personalized PageRank
- For each node $s$, PPR solve for the value $\pi_{s}$ such that
$$\pi_{s}=(1-\alpha)P\pi_{s}+\alpha e_{s}$$
- What’s important is the preference/reset probabilities $e_{s}$, which is here the identity vector, wherein starting from a particular source node $s$, a random surfer has a chance to “teleport” back to $s$. This bias the surfer towards starting from source node instead of any node randomly 
- For multiple source node, we can either take a weighted average of the PPR values from multiple PPR for single source nodes, or set the preference vector to have be a distribution over the multiple source nodes.

Importance of nodes based on links
Flow equation and stochastic adjacency matrix formulation
Random walk and stationary distribution
Eigenvectors formulation and solving PageRank

# Graph Convolutional Networks
Relies on the following preliminaries
- Spectral graph theory: The Laplacian matrix is the difference between the degree matrix and the adjacency matrix. It has the properties t 

Problem formulation
- We first give the generic output of a Graph Neural Network, which we then use to define how it can be used to solve tasks involving graphs.
- Given a graph $G=(V,E)$, we define $X\in \mathbb{R}^{|V|\times d}$ as the input features vector where $X_{i}$ is the feature of node $v_{i}$ and $d$ is the dimension of the features vector.
- The output features is defined as $Y\in R^{|V|\times o}$ where each node is assigned an output feature vector $Y_{i}$, with dimension $o$.
- These output features can then be used to solve: nodes classification, link prediction, graph prediction, recommendation, etc.

GCN
- GCN contains L layers, where the output of each layer is defined similarly to the output of the network, such that for each node there is a feature vector of a certain dimension that must be the same across all nodes features in the same layer.
- The propagation rule is as follow
$$H^{(l+1)}=\sigma(\tilde{D}^{-1/2}\tilde{A}\tilde{D}^{-1/2}H^{(l)}W^{(l)})$$
- Here $\tilde{A}=A+I_{|V|}$ is the modified adjacency matrix, which is the sum of the adjacency matrix and the identity matrix. Essentially, this is adding a self-relfexive edge from each node to itself, so that when aggregation (or message passing) is performed a node’s feature vector is propagated to itself in the next layer
- Then the term $\hat{A}=\tilde{D}^{-1/2}\tilde{A}\tilde{D}^{-1/2}$ is the normalized version of $\tilde{A}$. In effect the terms becomes 
$$\hat{A}=\begin{cases}
\frac{1}{\sqrt{ d_{i,i}d_{j,j} }}&\text{if }(v_{i},v_{j})\in E, \\
0&\text{otherwise}
\end{cases}$$
- For more detailed explanation of normalization, [Bernsterin](https://mbernste.github.io/posts/gcn/) has an excellent discussion. However, the basic idea is that if a node has many neighbor, unnormalized features vector will aggregate and explode, creating numerical instability. Furthermore, instead of taking the mean of aggregation over feature vectors, this approach also normalize the number of neighbor the its neighbor have, which can indirectly affect the message passing ability of the node itself.
- After than aggregation is performed by multiplying the normalized adjacency with the feature vector, and we can then see that the features are then normalized with the reciprocal term defined above
$$\begin{align}
\hat{A}H^{(l)}_{i}=\sum_{(v_{i},v_{j})\in E} \frac{1}{\sqrt{ d_{i,i}d_{j,j} }}h^{(l)}_{j}=\frac{1}{\sqrt{ d_{i,i} }}\sum_{(v_{i},v_{j})\in E} \frac{h_{j}^{(l)}}{\sqrt{ d_{j,j} }}
\end{align}$$
- Up until this point, aggregation and normalization has been without any learnable weights, we have just been aggregating information from neighboring nodes as a form of convolutional operation. Now, similar to the grid convolution, we also parameterize the “filter” with the matrix $W^{(l)}\in \mathbb{R}^{d_{l-1}\times d_{l}}$ specific to this layer by multiplying aggregation result with $W^{(l)}$, producing the output features with dimension defined by $W^{(l)}$
- Finally, non-linearity is introduced using an activation function $\sigma$ such as ReLU $\sigma(x)=\max(0,x)$

LightGCN

# Graph Attention Networks