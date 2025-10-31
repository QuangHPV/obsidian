# Context
Machine Translation is a **transduction problem**. A transduction model learn mapping from an input sequence to an output sequence (seq2seq)
- At that time, most transduction model are based off the recurrence or convolutional neural networks (e.g. GRU, LSTM). 
- Recurrent models: computation is organized **along the symbolic position** of input and output sequences. They generate a sequence of **hidden state** taking previous hidden state and current input as input. However, this sequential computations style **prevent parallelism**
- Attention mechanism: SOTA models also implement the **attention mechanism**, allow us to model **dependencies between words** in the text without regard to their distance. Up until this point, it has only between used together with recurrent networks
→ Transformer model rely solely on attention mechanism to draw global dependencies between input and output. This allows for more parallelization and achieved SOTA performance.
- Some has used CNN as the basic building block to reduce sequential computation, but the operations required to relate 2 **distant signals** in the sequence grows as distance increase
→ Transformer reduce this to a **constant number of operations** for distant signals, which can raise some other problems that will be treated with Multi-head Attention
- Self attention has been used to relate different position in a sequence to **compute a representation** of that sequence. Transformer rely entirely on self attention.
# Overall Encoder-Decoder Architecture
Transformer follow an encoder - decoder architecture, where the encoder maps an input sequence $(x_{1},\dots,x_{n})$ to a sequence of continuous representation $\mathbf{z}=(z_{1},\dots,z_{n})$. 
- Given $\mathbf{z}$ the decoder decodes the output sequence $(y_{1},\dots,y_{n})$ one word at a time. The decoder is autoregressive, so it take previously generated output token as additional input to generate the next token. 
![[Screenshot 2025-07-28 at 15.05.12.png|600]]
The encoder is a stack of 6 layer. Each layer contains 2 sublayer - a multi-head self attention and a fully connected feed forward neural network
- Around each sublayer, a residual connection is employed and the result pass through  layer normalization. The output of each sublayer is thus
$$\text{LayerNorm}(x+\text{Sublayer}(x))$$
- All sublayers in the model, include the embedding model produces output of dimension $d_{\text{model}}=512$ (meaning the each word has an embedded representation of dimension $d_{\text{model}}=512$)

The decoder is also a stack of 6 layer. However, in addition to the 2 sublayer as before, a third sublayer is introduced in each layer
- This performs multi-head attention **over output of encoder stack** and is inserted between the other multi-head self-attention layer and the fully connected layer. Basically, if $\mathbf{z}$ is the encoding from the encoder stack, then the output of this third sublayer is
$$\text{LayerNorm}(x+\text{Sublayer}(x,\mathbf{z}))$$
- Additionally, the first multi-head self-attention is modified to prevent a position in the output sequence from **paying attention to** the following positions. This is done using a mask, and combined with the fact that output embeddings are offset by 1 positions, we ensure predictions from position $i$ only depend on known outputs before $i$ #wtf 
# Attention
Original, attention is called alignment, where an **alignment model** use the hidden state for position $i$ and an annotation for position $j$ to compute a score which is then put through softmax at position $i$ over every possible position $j$ to give the **attention** that $i$ gives to each $j$ around it
![[Screenshot 2025-07-29 at 11.24.13.png|300]]
$$e_{ij}=a(s_{i-1},h_{j}),\alpha_{ij}=\frac{\exp({e_{ij}})}{\sum_{k}\exp(e_{ik})},c_i=\sum_{j=1}^{T_{x}}a_{ij}h_{j}$$
- By doing this, at output position $i$ the model can look at any input position $j$, compute an attention score using the hidden state of the output (the query) and an annotation that tells it how much attention to pay to each words, using the annotation again to compute the final context

Here it is rephrase into: attention is a **mapping from a query and a set of key-value pairs to an output**, where query, key, value and output are all vectors. The output is the **weighted sum of the values**, where the weights is computed from the **query and key**
- Analogous to the original attention mechanism, the values is the annotation $h_{j}$, and the weight $\alpha$ is computed from the hidden state which is a query somewhere else, and the key is the same as the value here. 
- The key difference between new attention and original attention is that the hidden state is now **replaced by a dedicated query** $Q$ and the **annotation** which was just more weight is now **separated into a key K and a value V**. 
- The key-value separation is necessary because they serves different purposes. The key is meant to serve the query coming in to evaluate how relevant each token is to compute a weight that will eventually be used in a weighted sum of the values.

In the Transformer, an iteration of this modern QKV attention called **Scaled Dot-Product Attention is used**
- First, we note that each input is associated with a query, key and value vector. Queries and keys are of dimension $d_{k}$ (for dot product) and value is of dimension $d_{v}$
- For each query we compute its dot product with every keys, then divide each by $\sqrt{ d_{k} }$. A softmax is then applied over the keys to compute the weights for the values
$$q_{i}\cdot k_{j}\quad\forall j \to \text{softmax}_{ij}=\frac{e^{q_{i}k_{j}}}{\sum_{t}e^{q_{i}k_{t}}}\to \text{out}_{i}=\sum_{j}\text{softmax}_{ij}v_{j}$$
- In reality this in done in parallel, meaning that the dot product for all queries and keys are computed as matrix multiplication. (assume row vector by default and vectors are stacked vertically to form matrices)
$$q_{i}k_{j} \quad\forall i,j \to 
q_{i}\begin{bmatrix}
k_{1}^\top&k_{2}^\top&\dots&k_{d_{\text{model}}}^\top
\end{bmatrix}\quad\forall i\to \begin{bmatrix}
q_{1} \\
q_{2} \\
\vdots \\
q_{d_{\text{model}}}
\end{bmatrix}\begin{bmatrix}
k_{1}^\top&k_{2}^\top&\dots&k_{d_{\text{model}}}^\top
\end{bmatrix}=QK^\top$$
- Afterward, the vectorized attention function is
$$\text{Attention}(Q,K,V)=\text{softmax}\left( \frac{QK^\top}{\sqrt{ d_{k} }} \right)V$$
- Note: QK produces a matrix where each row correspond to a query, and contains the raw logits over all keys for that query. The logits is scaled by $d_{k}$ and softmax is applied over the scaled logits row-wise. Again the weighted sum can be implemented as matrix multiplication where each softmax distribution row vector is used for a linear combination between all values vectors
$$\begin{bmatrix}
w_{1} &\dots &w_{d_{k}}
\end{bmatrix}\begin{bmatrix}
v_{1} \\
v_{2} \\
\vdots \\
v_{d_{k}}
\end{bmatrix}=\begin{bmatrix}
w_{1}v_{1}+w_{2}v_{2}+\dots+w_{d_{k}}v_{d_{k}}
\end{bmatrix}$$
- Two most commonly used attention are additive attention and dot product attention. Additive attention outperform additive attention for large vector size $d_{k}$. This might be because as $d_{k}$ gets larger, the dot products grow larger and pushes the softmax into region with very small gradient. Dot product attention here is additionally scaled because of that. 

Instead of performing a single attention function with queries, keys and values with sequence size $d_{\text{model}}$, it is more beneficial to **linearly project those matrices** multiple times onto $h$ different sets of queries, keys, values with vectors of size $d_{k},d_{k},d_{v}$
$$Q,K,V \to QW^Q_{i},KW_{i}^{K},VW_{i}^{K} \quad \forall i=\overline{1\dots h} $$
- The linear projection is done with **learned matrix** $W_{i}^Q,W_{i}^K\in \mathbb{R}^{d_{\text{model}}\times d_{k}},W_{i}^{K}\in \mathbb{R}^{d_{\text{model}}\times d_{v}}$
- Then we perform the attention function these sets of QKV, separately to separate output that we call **attention heads**
$$\text{head}_{i}=\text{Attention}(QW_{i}^Q,KW_{i}^K,VW_{i}^V)\in \mathbb{R}^{d_{\text{model}}\times d_{v}}$$
- Finally we concatenate these heads and once again project them with $W^O\in \mathbb{R}^{hd_{v}\times d_{\text{model}}}$, to get the **multi-head attention**
$$\text{Multihead}(Q,K,V)=\text{Concat}(head_{1},\dots,head_{h})W^O\in \mathbb{R}^{d_{\text{model}}}$$
- The reason we do this is because it allows the model to jointly attend to different representation subspaces at different positions. What this actually mean is that the way the query and key is indicative of how much attention is paid is different across heads. 
![[Screenshot 2025-07-29 at 17.14.42.png]]
Now looking at how multi-head attention is used in these blocks that connects to each other
- The encoder contains **self-attention** layer, which means that the queries, keys and values of a multi-head attention sublayer is the output from the multi-head attention sublayer from the previous layer still in the encoder
- On the other hand, the encoder-decoder attention uses the query from the previous decoder layer, while the keys and the values is inserted as the encoding achieved from the encoder block. The purpose of these attention sublayers is to allow every position in the output to attend over all positions in the input sequence
- Finally, the bottom of the decoder also contains **self-attention**, but we need to remember that in the pure scaled dot-product attention block, every output position is attending to every input position, so that dependencies (the dot products) can be track forward and backward. 
- However, without them subsequent tokens generated yet, we cannot use those not existent query, keys and values. To resolve this we mask out all values in the softmax which correspond to illegal connections

# FFN, Embeddings and Positional Encoding
In addition to attention sublayer, each of the layers in our encoder-decoder contains a fully connected feed forward neural network, which is applied to each position separately and identically #wtf (why?).
- The same parameter is used across different position, but different parameters are used across different layer

From token-to-token
- We use learned embeddings to convert input tokens and output tokens to vectors of dimension $d_{\text{model}}$. 
- We use linear and softmax layer to convert decoder output to text label.
- It’s important to note that after decoder output is converted to text label, we autoregressively feed it back as output tokens in the decoder through an embedding that is shared with the input tokens

An apparent weakness of the non-recurrent model is that it treat words anywhere in the sequence the same without knowledge of where the word it is in the sentence. To account for this, the author uses a very complicated scheme called the sine-cosine positional encoding
- First, the goal is that we want to inject into the raw embedding vectors some **information** about position of the particular word. The way it was done here was that a positional embedding vector of the same size of the words embedding was **added** to the embedding
$$\mathbf{w}_{t}\leftarrow \mathbf{w}_{t} +\vec{p}_{t}$$
- For the positional encoding to actually work, all it need to satisfy is that it should be different for different position. That is $$t\neq s\to \mathbf{p}_{t}\neq \mathbf{p}_{s}$$
- The sine-cosine positional encoding works as follow. Given a position in the sequence $t$, 
$$\begin{align}
\mathbf{p}_{t}^{(i)}=\begin{cases}
\sin(w_{k}t)\quad \text{if }i=2k \\
\cos(w_{k}t)\quad \text{if }i=2k+1 \\
\end{cases} \\
\text{where } w_{k}=\frac{1}{10000^{2k/d}}
\end{align}$$
- Structurally, this means that the position encoding for a given position is a vector of alternating sine and cosine with geometrically decreasing frequency. On the other hand, across every vector, a particular dimension of the encoding is the sine/cosine wave (sinusoid) relative to the position.
$$\mathbf{p}_{t}=\begin{bmatrix}
\sin(w_{1}t) \\
\cos(w_{1}t) \\
 \\
\sin(w_{2}t) \\
\cos(w_{2}t) \\  
\vdots \\
\sin(w_{d/2}t) \\
\cos(w_{d/2}t) \\
\end{bmatrix}$$
- As to why we need to have $\frac{d}{2}$ different pairs of dimension instead of using a scalar value, it’s to decrease the chance that **2 position might have the same value**. If we only have 1 sine wave, 2 different position might share same value. However, changing the frequency will shift the value in a **non-linear manner**, so that there will be a lot of positions where 2 position don’t overlap.
- As to why we choose trigonometric function for the job, we can see it as analogous to alternating bits in binary number. To represent different numbers in binary, we can see that a pattern of alternating bit occurs in each bit with different frequencies. Bits alternate across different number just as same-dimension value alternate across different position
![[Screenshot 2025-08-13 at 11.33.37.png]]
- We have at our disposal a fixed number of **bits** (encoding dimension) and we want to represent an arbitrary length of sequence, so to optimize space, we use a floating point representation to alternate each 
- And as to why we need to use an alternating sine-cosine instead of just sine, basically it has to do with how relative positioning can be attended to by the model. For every position $t$ and a relative offset $\phi$, we can achieve the encoding for $t+\phi$ from the encoding for $t$ via a linear transformation, more specifically a rotation
$$\begin{align}
\begin{bmatrix}
\cos(w_{k}\phi)&\sin(w_{k}\phi) \\
-\sin(w_{k}\phi)&\cos(w_{k}\phi)
\end{bmatrix}\begin{bmatrix}
\sin(w_{k}t) \\
\cos(w_{k}t)
\end{bmatrix}&=\begin{bmatrix}
\sin(w_{k}t)\cos(w_{k}\phi)+\cos(w_{k}t)\sin(w_{k}\phi) \\
-\sin(w_{k}t)\sin(w_{k}\phi)+\cos(w_{k}t)\cos(w_{k}\phi)
\end{bmatrix} \\
M_{\phi}\begin{bmatrix}
\sin(w_{k}t) \\
\cos(w_{k}t)
\end{bmatrix}&=\begin{bmatrix}
\sin(w_{k}(t+\phi)) \\
\cos(w_{k}(t+\phi))
\end{bmatrix}
\end{align}$$
- While the model doesn’t specifically do this transformation, given the resulting vector and the fact that all transformation are linear up until softmax attention weight are computed, the attention weight can implicitly pick up on the positional relative linear transformation used and use it as a clue to relative position.
# The Why
The main benefits of using Self-attention instead of recurrent or convolutional layer is 
- Training with it is much more efficient due to parallelism (constant number of sequentially executed operations)
- Its abilities to capture long-range dependencies without losing performance at all (constant maximum length of travel of forward and backward signal) 
- Interpretability, since attention heads seems to clearly learn to perform different tasks
However, it is computationally expensive. It has quadratic complexity because it has to compute dot product for each pair of input queries and keys.

Other questions
- Why use FFN?
- Explain the mask part again
- The specification of every parameter. Why?
- Why QKV instead of traditional attention?

# RoPE scaling



