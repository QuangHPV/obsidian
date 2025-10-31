# Loss in the middle
- Long context LM: being used to process long documents. Processing long context in Transformer result in quadratic complexity but recent advance enable LCLM
- How well LCLM use context is unclear
→ Multiple parts. Only 1 part has answer. Vary position of answer and length
- Needle in a haystack

Multi-Document QA
- Gather document. Each example multiple documents, exactly one contains the answer, other are distractors that is highly relevant. 
- Position document, vary number of distractor documents.
- Results: Use accuracy, open and closed model with short and long context. All did poorly at middle (even worse than closed book sometimes), great at start/end → U-shaped, primacy/recency bias
- Longer context doesn’t necessarily mean better (identical performance with smaller context counterpart)

Key-value retrieval
- Before QA involves both retrieval and answering. Now remove semantic and ask to only retrieve → might be potential confounders
- Retrieval only: puts collection of key value which are both random UUID, then a target key to retrieve the value
- Results: some did okay, others degrades in the middle

Factors affecting degradation
- Model architecture: encoder-decoder vs decoder. Decoder can only attend to prior token while encoder can attend in both direction (future) → improve relative importance estimation
- Query-aware contextualization: put query at the beginning. Since decoder can only look at before, give at beginning so when meet right document in the middle can relate to beginning query (contextualized) → only improve key-retrieval task
- Instruction fine tuning: Hypothesize that instruction tuning put emphasis at the start → turns out similar effect, but disparity is mitigated

Case study with Open Domain QA
- Use separate retriever along with LCLM as reader. Increase the number of retrieved document
- Reader accuracy saturate long before retriever recall → when retriever is still doing better, reader become stagnant → reader struggle to leverage the long context retrieved
- Use reranking or truncation to mitigate

→ There is 2 separate challenge. Almost all seem be to lost in the middle for retrieval AND reason after retrieval.
# Chain of Agents
Goal: Effectively process long context
## Context
Common strategies for handling long context
- Reducing input length (chunking, RAG) → Has no guarantee in retrieving relevant information
- Expanding context window (finetuning on *pretrained LLM* #wtf ) → Struggles with focusing on key information for solving the task, i.e. inefficient context utilization (loss in the middle)
Related works
- Multi-agent LLM: popular topic, focus on *social simulation*. Application in: games, RecSys, problem solving, reasoning, paper review, etc. → Closest to CoA is a tree structure to do single-hop QA over long context
- Complex Task Reasoning: decompose complex questions into subquestions. Chain of Thought, etc. → limited to single agent’s context. 

## Chain of Agent
Overview
- Multi-agent collaboration → information aggregation and context reasoning #wtf 
- Consist of multiple worker agent (handle different segmented portions) and 1 manager agent (synthesize)
- Interleave reading and reasoning. Mitigate long context by assigning each agent a short context
→ Idea is that based on a common goal, eventually passing through multiple agent worker will allow a thorough retrieval and reasoning process for all context chunks.
- Receptive field: rather than RAG which just process a limited portion of chunks, CoA process entire context (receptive field) → can read again after process
- By keeping context short, mitigate focusing issue with long context

**Workers agent**
- Each worker $W_{i}$ inputs chunk $c_{i}$ from source text $x$, instruction for specific task for worker agent $I_{W}$ and the message passed from previous agent $CU_{i-1}$, called *communication unit*
$$CU_{i}=LLM_{W_{i}}(I_{W},CU_{i-1},c_{i},q)$$
- CUs from worker agent varies for different task. For QA, it’s previous evidence. For summarization, it’s a summary of all previous chunks → flexibility
- CoA expand model context to full receptive field. No matter how long input is, can adjust number of worker of agent.
**Manager agent**
- Produces final solution. Relevant information is accumulated at the end of the worker chain → Synthesize and generate answer
- Input a *manager instruction*, the accumulated knowledge $CU_{l}$, and query $q$
$$Response=LLM_{W_{M}}(I_{W},CU_{l},q)$$
**Time complexity** #wtf 
- Less encoding time and same decoding time

## Results and analysis
- Multi-agent LLM outperform RAG
- CoA can also be applied in non-query tasks
- CoA achieve much higher performance than Long Context Model
- CoA benefits from stronger model more
- CoA is more consistent than RAG (when RAG fails CoA still performs)
- CoA’s improvement over Window extension is more significant for longer and longer input lengths
- CoA mitigate “lost in the middle” by restricting a shorter context for each agent to focus on #wtf 
- CoA enables complex reasonings over long context (in contrast to RAG which fails because it cannot retrieve preliminaries information that has little relevance to actual question, like how a lemma might not feel related to the theorem)
- Manager is effective and naturally reading order (first chunk to last chunk) has an advantages
- Multipath CoA: Sample an ensemble of multiple chain paths and use a selection mechanism to guess the best one (since we don’t know performance unless we evaluate). Ensemble strategy includes Bi-direction, Self-consistency and Permutation. All improves performance over single path CoA. Selection mechanism include majority voting or use LLM as judge, which has a large gap compared to the oracle (actual path with best performance). 

**Future direction**
- Communication effectiveness can be improved (rather than just passing previous evidence with an instruction prompt)
- Communication approaches like debate or discussion has not been explored
- Cost and latency can be further reduced

# In-Context Retrieval and Reasoning
In Context Retrieval and Reasoning = $ICR^2$ 
LCML benchmark: LOFT → $ICR^2$
Enhance LCML performance
- Retrieve - generte finetuning
- Retrieval attention probing
- Joint retrieval head training

## Context
 - LLM’s ability to process long context enables various complex applications. These models are called Long-Context Language-Model (LCLM). Examples include LongFormer
 - In particular, LCLM may be able to reshape RAG because it reduce reliance on complex pipelines required by short context and it allows knowledge updates via context modification #wtf 
 - We assess LCLM **in context retrieval and reasoning capability** because instead of retrieving relevant chunk, we expect the LCLM to do it by stuffing entire corpus in the the context and then use its innate ability to extract relevant information and derive answer through reasoning.
 - Existing benchmark (e.g. LOFT) rely on a technique called “*needle-in-a-haystack*”, where a key piece of information (needle) is inserted randomly into a corpus (haystack). It’s LCLM job to identify and harness this needle to perform well on the task
 - Existing benchmark on this capability is too easy, so LCLM might rank high because they weren’t given a challenging enough task. This means that the benchmark *overestimate* LCLM’s capability.

## $ICR^2$ - a more challenging benchmark with more realistic conditions
**LLMs are sensitive to confounders**
- Current LCLM struggles on $ICR^2$ compared to on current benchmarks like LOFT. LOFT integrate a large-scale knowledge base directly in LCLM context (named Corpus-in-Context Prompting, see Deepmind’s LOFT paper for more detail). 
- It still operate under the assumption that there is no confounders in the context. A confounder, meaning something potentially related to the query but can lead to wrong answer.
- To validate this hypothesis they constructed a test with varying *confounding ratios*, which denotes how many of the current retrieved context are potentially related but is actually misleading. The rest is randomly sampled context.
- Results shows that performance decrease when confounding ratios decrease. This means that confounding context are more challenging than randomly sampled one
$ICR^2$ **benchmark**: meant to be more realistic and challenging by including confounding passages
- Based on KILT, a comprehensive benchmark for knowledge intensive NLP tasks. Each example consist of a query q, answer a and provenance $P^+$. Provenance is replaced with a **Contextual knowledge base** C is a list of several relevant document. 
- C is put through a prompt template and combined with query and answer for LCLM to generate final answer. 
- C is constructed by combining provenance $P^+$ with a collection of confounders $P^-$ and then shuffled.
- $P^-$ is constructed by running 5 strong retrievers on queries (q + a) to select top-k results as confounding passage. For all retrievers, documents are chunked and passages overlapping with answer (exact match with a) are filtered out. #wtf
- RAG << Oracle: meaning a large amount of confounding context remains a challenge to overcome
- RAG >> Closed-book: meaning external knowledge is still crucial despite the large parametric capacity
- $ICR^2$ vs LOFT: performance on all models lags notably behind on $ICR^2$, meaning that $ICR^2$ is more complex

## Improving LCLM in $ICR^2$
Retrieve-then-generate
- Since LLM can be adapted for retrieval task → joint optimization. Retrieve-then-generate fine-tuning as a two-hop reasoning chain (it’s like original RAG but in context)
- Model first retrieves relevant passages from context. Then it conditions on the additional context to generate the final answer 
$$p(y|q,c)=\sum_{z_{i}\in Z}p(y|z_{i},q,c)P(z_{i}|q,c)$$
- 2 variant of answer is implemented: Retrieve-Then-Answer and Cite-Context-ID
Attention probing
- On inference, probe attention heads to filter out *confounders from length context* 
→ This means to extract from attention heads an indicator of whether a part of the input is seemingly relevant but is actually misleading information.
- Based on an observation that specific attention heads are highly active during retrieval tasks
- Hit rate is calculated as below. This means that given a query q, we consider all relevant context $Z^*(q)$ and we find the messages (top M) that activates the attention head. Among those, we want to consider **only the messages that are actually useful** instead of being confounders #wtf.
$$\text{HitRate}_{h}=\frac{1}{N}\sum_{i=1}^{N}\frac{|C_{h}^M(q)\cap Z^*(q)|}{|Z^*(q)|}$$
- Then we sum it over all validation sample for a given attention head and select Q heads with the top hit rate
$$\mathcal{H}_{ret}=\underset{\mathcal{H}\subseteq \{ 1,\dots,H \},|\mathcal{H}|=Q}{\arg\max}\sum_{h\in \mathcal{H}}\text{HitRate}_{h}$$
- Finally, we union all passages selected by the “**retrieval-focused heads**” to form a much smaller filtered contextual knowledge base. For each retrieval heads h, take M passages with the highest attention score, and union them for all heads.
$$C^*=\bigcup_{h\in\mathcal{H}_{ret}}\underset{c\in C}{\text{Top-}M}{\alpha_{h}(c)}$$
Joint-Retrieval training
- Different from the retrieval-focused attention heads, a dedicated retrieval head is proposed here. During inference the retrieval head is used to identify relevant passages, then the generation head will decode a response conditioned on those passages. 
![[Screenshot 2025-07-21 at 13.55.26.png]]
- During training, both retrieval and generation head are jointly optimized using **Gumbel-TopK** trick, where the retrieval head generate a binary mask that the generation head use to filter out irrelevant passages. 
- The retrieval head consist of an **encoder layer** which encode the query and passage using the LCLM hidden state. The encoded vectors are concatenate and passed through a **scoring layer** to generate a relevance score. 
$$\begin{align}
\mathbf{h}_{q}=enc_{q}(q);\quad &\mathbf{h}_{{c}_{i}}=enc_{c}(c_{i});\quad \mathbf{v}_{i}=[\mathbf{h}_{q};\mathbf{h}_{c_{i}}] \\
&s_{i}=f(\mathbf{v}_{i})
\end{align}$$
- Finally the passage indices with the Top-K relevance score is selected and the masked M is formed accordingly. This also creates the $C^*$ 
- All these are differentiable and end-to-end, therefore jointly optimized
## Analysis of result
- SFT (retrieve then generate) - RTA - RAP is strongest
- Performance improve with larger training set, while retrieve-then-generate struggle with smaller training set size
- Blocking context attention in retrieve-then-generate model doesn’t hinder performance, suggesting little use of original context and more reliance on retrieval predictions
- Small group of attention heads receives more hit-rate than the others. SFT has higher peak hit rates, SFT-RTA achieve even higher peak hit rates. Thus fine tuning does affect focus of attention heads.
- M and Q is test in different settings and increasing them increase the recall rate. This does not necessarily mean increased performance, since confounders might still be introduced
- RAP does not increase latency during inference, possibly due to the much shorter context after filtering. **Can be further reduced**


# WildLong
Basically the idea of generating a **instruction finetuning long-context** dataset from conversation dataset.
→ Realistic and diverse tasks is what it is aiming for since most current methods focuses only on precise fact extraction or high level summarization

Meta information
- WildChat: conversation dataset between user and chatbot. 
- Handpicked features called *meta information* and collect value from each conversation → reflect realistic scenario for **long context conversations**

Graph construction
- Instruction are specific to document types → each type gets one separate graphs
- Identify a free form type for each conversation → K-mean clustering into 10 cluster, rewrite cluster to get final type
- For each type, identify nodes as **uniques values of meta information fields**, edges as co-occurrence of these **values** within a single conversation 
- There are also **interconnection** between meta information in a single conversation, forming a fully connected bipartite subgraph #wtf 
- Edge weight is log of total co-occurrence across conversations. Log mitigate influence of high frequency edge
→ Meta information values **of different field type** can appear together (co-occur) across different conversation. By discovering these overlap between conversation, one hopes to try different combinations to synthesize new instruction path

Path Sampling
- Sample combinations of meta information values (of different fields) → need meaningful combinations
- Use weighted random walk: Start from random initial node → Iteratively randomly sample a neighboring node whose category has not been visited
- Transition probability use the softmax distribution on the weight of the edge between current node and all such neighboring node
- Random walk continues for N steps. Choose N = 6 to avoid being too restrictive (allow flexibility) while providing sufficient criteria to guide instruction generation

Instruction Generation
- Input meta information values collected during random walk into GPT-4, with one shot example
- Lead to diverse instruction capturing realistic co-occurrence pattern

Instruction-Document Pairing/Instruction-Response Generation
- Classify SlimPajama documents into 10 types. Resample long document to align with distribution in WildChat
- Pair document with instruction generated according to type. Input pair of instruction and document to create **adapted instruction** more contextually grounded, and a **response**

Multi-document adaptation
- Adapt “tasks/requests” meta information field to reflect multi document requirement
- After that, construct graph → sample path → generate instruction as above
- Sample document **pairs** of the same type, concatenate, then pair again with adapted instruction of same type
- Finally instruction response generation as above

Result
- Model finetuned on WildLong does not need to be finetuned on short context to prevent degradation
- RoPE scaling

# LCIRC
Long Context Injection Recurrent Compression 
- Chunk the truncated context then pass it to Perceiver as input
- Perceiver output hidden state which is inputted with chunks of context again (recurrence)
- All hidden states are concatenated into compressed context
- Compressed context injected into LLM with non-truncated context using gated cross attention (basically learnable scalar to adjust what to remember)
Query Dependent LCIRC
- Add a Gated Cross Attention block to inject query into hidden state before consuming context chunk
- Use randomly selective back propagation through time because normal BPTT scales linearly with context length

# ColoR Compression
Basically
- CoLoR target LCLM retrieval (IR) which is different from summarization or answering
- CoLoR is a LCLM compression model, trained using preference optimization (ORPO), meaning that it can gain the ability to rank passage during retrieval without ever being given ground-truth “gold passage”
- Data is generated by creating multiple compressed passage and evaluate them as chosen or rejected
- To ensure the length of retrieved passage is indeed compressed, they use a regularization term that encourage shorter passage based on chosen’s length

# ACRE
https://aclanthology.org/2025.acl-long.465.pdf
Bi-layer KV Cache: first layer for global information, second layer for localized information
# LongRAG
For Long Context QA using RAG
- Retriever → Global Extractor + Detail Filter → Generator
- Hybrid retriever for coarse grained and fine grained information
- Instruction finetuning for all 3 extractor, filter and generator
- Extract with chunks to paragraphs mapping
- CoT guided filtering: first generate CoT to recognize global cues → filtering is done with global cues as guidance
→ Basically strategic prompt tuning
# AgenticLU - CoC
[[Drawing 2025-08-18 16.41.31.excalidraw]]

Use Chain-of-Clarification to generate chains of clarification questions, retrieving relevant context to answer those questions
- CoC: generate clarifying questions → highlight critical context paragraphs → answering clarifying questions → answering original question (each question require one round of iteration through chunks for highlighting, then there might be multiple question iteratively)
- Path construction: data collection by generating chains as tree search, each CoC node represent a CoC step
- Path distillation: use data collected to train the model to generate clarifications in one go, effectively distilling paths through SFT and DPO and amortizing cost from inference to training

# Adaptive-k retrieval
Retrieval mechanism, not structural representation
- Observation: aggregation QA require variable size context, vanilla RAG use fixed top-k matching
- Select k by identifying position of steepest drop in similarity score distribution

# Sparse Attention
Sparse Transformer: Use sparse factorization of attention matrix (sparse attention) to reduce time complexity from quadratic to $O(n\sqrt{ n })$

A review of self-attention
- Note that each row vector correspond to a single token. And the column vector correspond to features, so along a row vector are features of a token and along a column vector is a single feature across all tokens. The notation $X_{i}=x_{i}$ correspond to the $i^{th}$ **row** of the matrix. 
- Define n to be the sequence length, $d_{\text{model}}$ to be dimension of token embeddings.
- Given $X=\begin{bmatrix}x_{1} \\ x_{2} \\ \dots \\ x_{n}\end{bmatrix}\in \mathbb{R}^{n\times d_{\text{model}}}$, where $x_{i}\in \mathbb{R}^{1\times d_{\text{model}}}$ are the tokens and the input sequence length is n. $X$ is then the input feature
- First the features are transformed into corresponding query, key and value matrix $Q=XW_{q},K=XW_{k},V=XW_{v}$. And the multiplication is in this order because we want to transform row vectors into row vectors thus $x_{i}W_{q}=q_{i}$ and so on. 
- The weight matrices for these transformation have specific dimensions. First, because dot product of query vector and key vector is taken, $Q,K\in \mathbb{R}^{n\times d}$ and thus $W_{q},W_{k}\in \mathbb{R}^{d_{\text{model}}\times d}$, with $d_{q}=d_{k}=d$. Then $V$’s dimension will dictate the attention’s dimension, which is separately $d_{v}$. Thus $V\in \mathbb{R}^{n\times d_{v}},W_{v}\in \mathbb{R}_{d_{\text{model}}\times d_{v}}$
- The self-attention formula is then
$$A=\text{softmax}\left( \frac{QK^T}{\sqrt{ d }} \right)V$$
- Explanation: First $QK^T(i,j)=q_{i}\cdot k_{j}$ takes the dot product of each query vector with each key vector, which is scaled down by $\sqrt{ d }$. This is because it was argued that for large value of $d$ the dot product on query-key vector pairs can result in large value, which leads to extremely small gradient. Scaling it down based on $d$ mitigate this effect. Then the softmax is taken over each row of the scaled matrix product. This means each rows is a probability distribution that tells how much a token (corresponding to query) attends to each of every other token (corresponding to document, including itself). This probability distribution is multiplied by the value matrix, resulting in a weighted sum of all value vectors. Say $P=\text{softmax}\left( \frac{QK^T}{\sqrt{ d }} \right)$. Then 
$$\begin{align}
P_{i}&=\begin{bmatrix}
p_{11} & p_{12} & \dots & p_{1n}
\end{bmatrix} \\
A_{i}&=\begin{bmatrix}
p_{i1} & p_{i2} & \dots & p_{in}
\end{bmatrix}\begin{bmatrix}
v_{1} \\
v_{2} \\
\vdots \\
v_{n}
\end{bmatrix}=\sum_{j=1}^n p_{ij}v_{j}\in \mathbb{R}^{1\times d_{v}}
\end{align}$$
- The resulting attention matrix has a dimension of $A\in \mathbb{R}^{n\times d_{v}}$.
- Additionally, before performing the scaled dot product attention with softmax distribution over value vectors, we first mask the set of tokens each token **can** attend to. Formally, for each $i\in \{ 1,2,\dots n \}$, define $S_{i}$ as such set. Thus KV transformation becomes devectorized since such set is different per token and 