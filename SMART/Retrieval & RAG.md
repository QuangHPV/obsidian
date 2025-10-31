# GraphRAG
## Context
- RAG allows LLMs to answer question about private/unseen (during training) document. It also enables to answer queries based on information that cannot fit into the LLM context windows.
- RAG fails at **global sensemaking questions** which has a QFS nature because its chunking technique are more fitted for localized information extraction. 
- Methods/models with high performance in QFS task in turn do not scales to long external document yet.
- GraphRAG addresses this particular gap, using a graph-based approach that scales with increasing generality questions and length of document → QFS for long document
Advanced RAG
- Vector RAG split long documents into records, embed them. Then retrieval is done by top-K similarity matching
- Advanced RAG approach use summaries as “self-memory”. Some also use hierarchical indexing, but does not incorporate automatic community detection
Knowledge Graph
- New knowledge graph extract approaches harness LLM in extraction
- Some incorporate the graph in the prompt
- Some use the graph to enhance retrieval, with nodes being document parts
→ GraphRAG use the inherent modularity in these knowledge graph to create connected components (communities) and form a summarized hierarchy

## GraphRAG
Overview
- It works by first using LLM construct a knowledge graph of key entities and relationships within the corpus
- Then graph is partitioned into a **hierarchy of communities** of related entities. LLM is then used to recursively generate summaries for each of these communities in a bottom up manner (exactly like EXTRACT tree)
- The summaries gives global descriptions and insights over the corpus
- Finally, upon a requested query, GraphRAG answer through **map-reduce** processing of community summaries. Mapping involves using communities summaries to provide partial answer to query in parallel independently. Reduction involves combining these partial answer into a final global answer.

Workflow
Chunking
- Chunk size
- Degraded recall on early information
Entities recognition (NER)
- Prompted (prompt how)
- Domain appropriate few-shot exemplars for ICL
- Claims about entities
Knowledge graph construction
- Recognition create multiple instance
- Aggregate and summarize description
- Entity matching
Communities detection
- Leiden community detection. 
- Recursively detect sub communities within a community
Communities summaries
- Element summaries
- Community summaries (each community still consist of just individual element)
Global answer
- Choose a level
- Shuffle summaries
- Answer each summaries
- Combine till full context window

## Question Generation & Evaluation
Question generation
- Generate personas
- For each persona generate tasks
- For each personas - tasks generate high level question

Evaluation
- Make LLM compare 2 answer in terms of stated criteria
- Comprehensiveness, diversity, empowerment

## LightRAG
What it does
- Incorporate graph structure
- Improve efficiency and accuracy

Overall features
- Not Flat data representation
- Contextual awareness
- Integrate graph-based index → capture dependencies
- Reduce retrieval times (after indexing), rapid incremental update → Light/Efficient
- Dual-level retrieval

Graph-based text indexing
- Use LLM to identify entities and relationships (probably force it to write json or triples)
- Profiling: generate key-value pairs for each entities/relationship, where key is short and concise for retrieval and value is more detailed summarization. 
- For entities key is the name, for relationship there might be multiple (e.g.?)
- Deduplication: merging identical entities, minimizing graph sizes
- Incremental adaptation: make graph from new data, union with existing data (entities and relationship may collapse)

Dual-level retrieval
- To anticipate both low level and high level queries
- For each query, derive a local key and global key
- Match local key with entities and global key with relationship in a vector database (indexed when?)
- Further search for nodes neighboring the entities and relationship found to incorporate high-order relatedness

After searching for entities/relationships 
→ context the value (summarized) profiled from text indexing step into a context in answering the query

Faster
- Each chunk involve one call → complexity = number of chunk
- Retrieval is on keyword instead of entire chunk → reduce overhead

## FG-RAG
### Context
- Query-Focused Summarization (QFS) task: provide a summary of a document that is relevant to a given query. Different from Question Answering, QFS focus on a larger scale, comprehensive and contextually relevant summary of all related passage, with the synthesis that emphasize the query. Think of QA as like Search while QFS is like Deep Research.
- GraphRAG  enhanced comprehensiveness and diversity of responses on QFS. They transform external knowledge into a graph and simplify relationships analysis using graph structure. More specifically, they identify entities within the text and form interrelation between them.
- However, they mostly focus on coarse grained information without being aware of specific query. What this actually means is that these existing methods often focus too much on graph structure as a whole and on the query but only on a **surface level** #wtf. It might identify entities in the query but still use these generic similarity to retrieve information
- This leads to 2 problems. One is that the retrieved context is no where near sufficient (nor relevant enough) for the specificity of the query. Two is that during summarization, noise can be added towards the final result because the RAG system failed to consider the query meaningfully at its deeper intent, both during retrieval and summarization stage.

### FG-RAG
- Propose Context-Aware Fine Grained Graph RAG. Employ **Context-Aware Entity Expansion** and **Query-Level Fine-Grained Summarization**
- Overall, there are 3 parts. First the graph index transform the external knowledge into a graph structure, and encode entity into a vector database. Then graph retrieval allows for retrieval of entities with more contextual information to improve comprehensiveness. Finally, summarization consolidate coarse-grained into fine-grained information
**Graph Index**
- A source document is segmented into chunks, LLM will identify entities within each chunk #wtf (how?). Then we merge the entities with identical names to minimize graph size.
$$\begin{align}
\mathcal{V},\mathcal{E}&=\cup_{\mathcal{D}_{i}\in \mathcal{D}}\text{Extract}(\mathcal{D}_{i}) \\
\mathcal{V}'&=\text{Merge}(\mathcal{V}) \\
\mathcal{G}&=(\mathcal{V}',\mathcal{E})
\end{align}$$
- The entity collection is embedded into a vector database. 
**Graph Retrieval with Context-Enhanced Entity Expansion**
- To provide more contextual information and enhance domain-specific understanding. Difficult to comprehensively solve QFS with **fragmented information**
- Given an input entity $E$ (maybe a noun from query) and a graph $\mathcal{G}$. Graph retrieval is to identify a subgraph $\mathcal{G}'=(\mathcal{V}',\mathcal{E}')$ relevant to $E$. A simple way is to match the top-k entities and relationships from $\mathcal{G}$ with a similarity metric
$$\begin{align}
\mathcal{G}'&=\text{Ret}(E,\mathcal{G}) \\
(\mathcal{V'},\mathcal{E'})&=\text{Match}(E,\mathcal{G})
\end{align}$$
- Despite high similarity, retrieved subgraph lacks contextual information mainly because graph structure transformed from external knowledge is **fragmented**. 
→ Incorporate Context-Enhanced Entity Expansion
- First, match top-n similar entities to $E$ to obtain entity set $\mathcal{E}_{w}$ (weak-context/direct entities). Then further match similar entities to $\mathcal{E}_{w}$ itself to obtain secondary entity set $\mathcal{E}_{s}$ (strong-context/indirect)
$$\mathcal{E}_{w}=\text{Match}(E,\mathcal{V})\to \mathcal{E}_{s}=\text{Match}(\mathcal{E}_{w},\mathcal{V})$$
- To further improve comprehensiveness, perform BFS on both $\mathcal{E}_{w},\mathcal{E}_{s}$ to discover neighboring context nodes (connected components) to support these standalone nodes, enriching contextual information. 
- Final result is achieved by merging and removing duplicates from BFS results
**Query-Level Fine-Grained Summarization**
- Summaries that focus on LLM’s overall understanding of retrieved information is considered coarse-grained information. They focus more on organizing information than applying it (reason?). Furthermore, some information may not be relevant
→ Employ Query-Level Fine-Grained Summarization
- First, extract query entities inside the query. Given a query $\mathcal{Q}$
$$\text{Decompose}(\mathcal{Q})=\{ E_{1},E_{2},\dots,E_{n} \}$$
- Then, for each query entity $E_{i}$ retrieve subgraphs containing relevant description with Context-Enhanced Entity Expansion. This serves as basis for subsequent summary $\mathcal{S}_{i}$
$$\mathcal{G}'_{i}=\text{Ret}(E_{i},\mathcal{G})$$
- Since breaking down complex problem into managable subproblem improve precision of resolution, we allow the model to play the role of user - asking relevant questions about query entities around the queries. A question $q_{i}$ is asked for each query entity $E_{i}$
$$\text{Ask}(E_{i},\mathcal{Q})=\{ q_{i_1},q_{i_2},\dots,q_{i_n} \}$$
- Then for each query entity $E_{i}$, we **instruct** LLM to **consolidate** relevant description into a summary $\mathcal{S}_{i}$, ensuring maximal relevance #wtf and taking into account all question posed in previous steps (basically ICL prompting with more questions)
$$\mathcal{S}_{i}=\text{Summarize}(\mathcal{G}'_{i},\{ q_{i_{1}},q_{i_{2}},\dots,q_{i_{n}} \})$$
- Finally, we use all summaries to generate final answer for the query 
$$\mathcal{S}=\text{Summarize}(\mathcal{Q},\{\mathcal{S}_{1},\mathcal{S}_{2},\dots,\mathcal{S}_{n}  \})$$
### Analysis of Results
- FG-RAG outperform all other baseline on all evaluation metrics average across datasets, including diversity. This is due to a wide range of context retrieved. (Table 1 is confusing)
- FG-RAG reduces reliance of LLM comprehension capabilities: smaller model might even achieve better performance, while too small model doesn’t cause a significant degradation. This can be attributed to the consolidation of knowledge from coarse-grained to fine-grained. 
- Ablation studies (removing a component to understand its impact): removing CAEE yield reduction in all metrics, especially diversity → demonstrate that it enhance contextual relevance. Removing QLFGS degrades performance even more, suggesting that it is the core component of FG-RAG, producing fine-grained summarization.


# Chain of RAG
Normal RAG
- Relies on the quality of retrieved information
- Is sequential
- Use of nearest neighbor search constrains the capacity of retriever model on complex queries
→ CoRAG

Dynamically retrieve information and plan subsequent retrieval steps based on current state
- Can explore query and query rewriting while the retriever does not yield useful result
- Basically: After generating answer, it use previous answers, sub-queries and original queries to prompt for a next subquery. Then the subqueries generated are used to retrieved documents and then used in generating a sub-answer and so on. When the answer matches the correct answer or exceed maximum chain length, stop
- This stage is not for training, it’s for dataset augmentation. That’s why we have the correct answer, to choose the best retrieval chain that would go in the augmented dataset. Before the dataset only have query, document, key, now it has query, subqueries, document for each subqueries, sub-answers and final answer
- Rejection sampling → augment RAG datasets: They are technically not doing any rejection sampling. Rejections sampling is where you have a proposal distribution, and target one, then you accept/reject samples based on a scaled probability criterion from the two distribution.
- Here the only thing that is remotely relevant is the fact that they have candidates and they are accepting one and rejecting the rest, which is far from actual rejection sampling

Avoid ICL/distillation → train model to retrieve
- To train we need a loss to optimize over and the loss need to bring the model’s prediction as close to the chain as possible
- The loss is just the negative log likelihood (the multiplicative conditional language modeling one) and **is computed only for target output tokens**
- Now what this is basically saying is that since model's output with intermediate chain of retrieval/reasoning is higher in quality compared to just single retrieval, in penalizing the target output tokens, we do steer the model to get that kind of intrinsic intermediate retrieval ability.
- Another important point is that after training whether they stop using this intermediate retrieval is completely independent of this training process. 

Scaling test-time compute
- Decoding strategies: to **control** the trade off between performance and compute cost
- Cost is measured as **token consumption**. Prompt token and generated token is treated equally
- Greedy: Just pick the one most probable token each time into 1 single chain, sequentially
- Best-of-N: Generate N separate chains in parallel using **temperature sampling**, choose the best one. Best is evaluated using a “No relevant information found” as a penalty score. The more likely a chain is to produce that final answer, the worse it is → pick the one with lowest
- Tree Search: BFS (not really). Each level, there is one current state, and it is expanded by sampling several sub-queries. The expanded states are **rolled out all the way till the end** to get final results. Now again based on the penalty score, it chooses one state that rollouts best to expand further and discard the rest (which is why it’s not really BFS). 

https://github.com/langchain-ai/langchain-experimental/blob/main/libs/experimental/langchain_experimental/graph_transformers/llm.py

# MemoRAG
Basically, inspired by the human cognition process for reading comprehension
- First, skim the text and get high level idea → global memory. Then when posed with question, use memory to realize clues that points to specific parts of the document to reread
- Similarly, MemoRAG implement a **memory module** that is lightweight and long-range and a more heavy and expressive system that’s probably used for explicit retrieval. When presented with a task, prompt memory to generate *draft answers*, which reveals to information needs (clues) which is then used for explicit retrieval
- Memory module is realized in KV-compressible LLM. Then it’s **reinforced** from generation quality → RLGF (reinforcement learning with generation feedback)
→ Memory module help decompose unstructured knowledge and **decode search intent**
# ColBERTv2
## Context
- Information retrieval has advanced search and **knowledge intensive task**. Many neural IR methods follow a **single-vector similarity paradigm**, where each **document**/query is encoded using a pretrained LM into a single **high-dimensional vector**
- An alternative is **late interaction**, queries/document are encoded at finer granularity into multi-vector representation, and relevance is estimated using rich but scalable interaction between **2 sets of vectors**. 
- In ColBERT, relevance is modeled as the sum of maximum similarities between each query vector and all vectors in the document. Late interactions alleviate the burden from the encoder model to capture complex relationship by encoding meaning at token level
$$S_{q,d}:=\sum_{i=1}^N\max_{j=1}^MQ_{i}\cdot D_{j}$$
- However, this result in space footprint orders of magnitude larger than single vector approach. So instead, people have focused on addressing fragility of single-vector models using **new supervision paradigms** and achieve performance on-par with late interactions model

What they did
- Introduce ColBERTv2: combining late interaction retriever that produce lightweight token representation that can benefit from denoised supervision. Then a residual compression algorithm is used to reduce space footprint while preserving quality
## ColBERTv2
### 1. ColBERT Base: Late Interaction with MaxSim
- **Encoding**: Queries and documents are tokenized and encoded independently using a transformer encoder (e.g., BERT).
- **Token-level embeddings**: Instead of pooling into a single vector, all token embeddings are retained.
- **Matching**: For a given query, each token finds the most similar document token via **MaxSim** (maximum inner product).
- **Score aggregation**: The relevance score is the sum of these maximum similarities.
→ ✅ Enables fast, expressive retrieval with precomputed document embeddings and lightweight query-time scoring.
### 2. Improved Supervision: Reranker-Guided Contrastive Learning
- **Goal**: Train the retriever using **weak labels** (e.g., BM25 or heuristic positives) while reducing noise.
- **Setup**:
    - Construct training triplets: (query, positive doc, hard negative doc).
    - Apply a **pretrained reranker** (e.g., MonoT5) to score documents.
- **Denoising by distillation**: (basically it’s by using a strong teacher + spreading contrastive learning across multiple documents to reduce effect of mislabelling)
    - Use the reranker to decide which documents are truly relevant (as opposed to negative example which can be deemed highly relevant, i.e. hard negatives)
    - Optimize the retriever to **prefer documents favored by the reranker**.
    - This is effectively **contrastive learning** with soft supervision.
→ ✅ Produces more reliable training signals than raw heuristics, improving generalization.
### 3. Compression: Clustering with Residual Quantization
- **Motivation**: Storing all token embeddings for billions of documents is memory-intensive.
- **Technique**:
    - Apply **k-means clustering** to token embeddings. 
    - Represent each token by the **quantized residual** from its nearest cluster centroid.
    - Store only the **cluster indices and residual codes**.
- ✅ Reduces memory footprint significantly while preserving retrieval accuracy.

# HyDE
Dense retrieval: instead of sparse retrieval (e.g. BM25) which use keyword matching, frequency, dense retrieval use vector embedding for semantic understanding of meaning and context

Challenge: Difficult in zero-shot context, meaning there’s no “relevant/irrelevant” labelling of document to train the retriever
→ HyDE, use contrastive unsupervised learning consist of 2 phase
- Generate hypothetical document relevant to the query (InstructGPT)
- Use unsupervised contrastive encoder to encode them into vectors → document-document search

Clarify on “zero-shot without relevance label”
- On one hand, retriever are often “supervised” on explicit relabelling, where the modified parameter is in the embedding model (SBERT, Contriever)
- This is to shift/finetune the embedding space that previously encodes semantic representation into more specific “relevance retrieval”
- Take ColBERTv2 for example, it uses a strong reranker with contrastive loss to distill relevance/irrelevance understanding onto the embedding model (BERT)
- Here, zero-shot means that there is no such training or relabelling at all. By decomposing the query-document retrieval task into query → document generation (InstructGPT) + document - document matching (Contriever)
- The training is delegated to InstructGPT and Contriever. Zero-shot doesn’t mean no training whatsoever, but rather no training on query-document relevance labelling. 

Procedure
- The culprit of the method lies in the fact that they used an unsupervised contrastive **document encoder**. This means that the encoder wasn’t trained on something like MS MARCO, which is a dataset with relevance labelling.
- The **novelty of HyDE** is in the fact that they used an Instruction-following LM to generate hypothetical document. The intuition behind why this improve performance is that there is a mismatch between queries and documents linguistically. 
- By generating document, the encoder is restricted to the embedding space that documents tends to go to. Thus HyDE defines encoding of a query as the estimated mean encoding of a sampled set of N hypothetical documents
- Finally, inner product (cosine similarity) is used to retrieve top-K documents by matching the query encoding (of hypothetical documents) with real documents encoding

Note: Some other works
- BEIR: zero shot benchmark
- Contriever: unsupervised contrastive IR
# SelfRAG
Probably similar to CoRAG/AgenticLU → obsolete
# HippoRAG
## HippoRAG
Human’s long-term memory → hippocampus index theory
- Rely on interaction between neocortex and hippocampal index that stores associate between neocortex
- Model neocortex’s perceptual ability by using LLM to transform corpus into knowledge graph. Graph is the hippocampal index
- Given a query, identify concepts in the query and run Personalized PageRank on KG to explore paths and identify subgraphs → multi-hop reasoning
![[Screenshot 2025-08-26 at 11.23.10.png]]
More details
- Use LLM as the neocortex. Extract noun phrase through 1-shot prompting (OpenIE). Then use encoder (PHR) to link “synonymy relation” (relation that suggest they can refer to the same thing) between noun phrases
- Indexing process produces a matrix containing number of times each noun phrase appear in each passage
- Retrieval: extract concept from query using 1-shot prompting (NER). Each concept activates a **query nodes** that is then run through PPR using personalized probability distribution (meaning that all query nodes receives same probability while other receive none). 
- PPR output a modified probability distribution that additionally involve (joint) neighborhood to query nodes. 
- Node specificity: localized IDF
→ Graph index and continual update

## HippoRAG2
The gist of it: 
- Enhance robustness to ensure consistent performance across factual, sense-making and associativity → **contextualization through passage and triple integration**
- Towards continual non-parametric memory: avoid parametric weakness like catastrophic forgetting, study how temporal settings affect performance

Improvements
- Inspired by concept-context tradeoff and dense-sparse coding theories, treat old phrase node (entities) as sparse conceptual coding. Introduce new **passage node** that are essentially original passages from which the sparse coding originate → the relationship is called **context edge**.
- Again with the goal to contextualize retrieval, at the similarity matching phase, explore more meaningful matching than just NER-to-Node → Notably, **Query-to-Triple**, which simultaneously preserve context of query (by not breaking it down) and leverage KG inherently contextualized triples (instead of isolated nodes) at the same time
- Inspired by recall → recognition process (where one first recall without external stimuli then incorporating it for relevant identification): recognition memory simply mean using LLM to further filter out irrelevant (likely confounder that get away with similarity matching) triples

Combined flow
- Offline indexing: Triples are extracted from passage → phrase node and relation edge. Use encoder to recognize similar phrase node to form synonym edge (inter-passage connection). Finally, add dense passage node with context edge linking to phrase node that is in the passage
- Online retrieval: As passage node are now directly integrated into the graph (instead of having score being an aggregation of occurrence and PPR distribution), the process is a little different. First **query-to-triple** matching is done still using the encoder and the recognition memory. Then the triple is used to find phrase node by averaging ranking score (possibly occurrence) across all triple for a single node → find top-k average scored node. 
- PPR: Reset probabilities (basically initial distribution weights) are set based on phrase node ranking score (as computed where?) and passage node similarity (to what?). PPR is executed to expand to further nodes, **including more passage nodes** that are given ranks themselves → passage nodes with top-k PPR ranks are retrieved (no index matrix required)

Future direction
- Continual learning: episodic memory in long conversation, which is an evolving context scenario. Look back into the past to retrieve episodic memory can gets hard as conversation length increase

# M3-Agent
The idea of long-term memory
- An agent forms “memory” of entities it perceive through time
- Knowledge of entities accumulate and reinforce through perception and recognition
- Such knowledge must be stored somewhere → memorization
- Finally, memory is used in action, reasoning is used to perform task

Specifically in memorization
- An interesting idea of episodic vs semantic memory. Episodic is about the event happening upfront while semantic is more generic and less current. It’s more useful in the long run
- About representation of memory: entities graph → Entities features are recognized and identified as either existing or new entities. Conflict is resolved through weighted voting mechanism
- Then continue to generate episodic and semantic memory as text entires → text nodes/edges added to graph
→ Basically the challenge is to correctly identify entities across modalities. Their solution was a **consistent structure** that allows multimodal **identification** coupled with textual memory

# ArchRAG
The selling point: smarter hierarchical representation and more efficient traversal

Weaknesses of GraphRAG and how ArchRAG addresses it
- Low community quality: Leiden only rely on graph structure and ignore rich node/edge semantics
→ Exploit both link connectivity and nodes attributes to create attributed communities (ACs). Design custom hierarchical AC detection
- Limited compatibility: cannot do question mixing sense-making and factual answering
→ Create an index (C-HNSW) to retrieve inter-level elements to support questions of any granularity
- High LLM token use: all communities summaries are processed
→ Hierarchical search with adaptive filtering: be selective before processing with LLM

Flow: KG construction → Hierarchical clustering → C-HNSW index → Hierarchical Search → Adaptive Filtering-based Generation

Hierarchical AC clustering
- Augment KG, linking nodes with high similarity by a weight. So semantic attributes turns into link connectivity which can be interpreted by community detection algorithms
- Iteratively run community detection algorithm → hierarchical clustering

C-HNSW index
- Intra layer link are kNN, inter layer are closest of the lower layer (precomputed)

Hierarchical search (HNSW search)
- Actually it’s pretty damn close to the idea of our present expansion 
- Basically, at each level, do KNN (or ANN), then absolute nearest neighbor is used to search for a nearest neighbor of the next layer below (precomputed), then iterate, merging all found neighbors at every level

Adaptive filtering: use LLM to scored retrieved summaries, include most relevant ones

# REFRAG
Long context for RAG is a special case
Selected context can be pre-compressed and re-expanded
→ Approach: instead of retrieving text chunk or embedding → integrate light chunk embedding directly into the decoder 
- Align encoder and decoder using CPT: train encoder on reconstruction task + curriculum learning with increasing number of chunks
- Selective (de)compression: use RL policy with reward based on next-paragraph prediction perplexity to select chunks to expand to original form
→ Faster TTFT (Time to first token), No loss in performance
→ Intuition: RAG retrieval result is less meaningful, one only need part of it so compression is possible.

# Cartridges
KV Cache. Training. ICL as competitor. Dataset not same → Not relevant

# $T^2$ RAG
Intuition: Simplicity. Avoid compression loss and retain multi-hop capability
→ Aimed at Multihop Factoid QA
How: Extract triplet from chunks → Extract incomplete triplets from query → Iteratively search stored triplets with query incomplete triplets 
Why: simpler, more predictable behaviour. More implicit which is better contextually

# RAPTOR
Basically Knowledge Tree but
- Use GMM top down clustering with overlapping cluster 
- Have multiple ancestors
- Search all the way to the bottom

Also they did a comparison of RAPTOR with essentially the Knowledge Tree itself → comparable but inferior performance

# Sufficient Context
Part of the paper
- Notion of sufficient context
- Method to classify instance with sufficient context
- Find that model hallucinate rather than abstain when presented with insufficient context
- New selective generation method with guided abstention

Highlights
- Relevant information is hard to define
- Models can perform without sufficiency and can be incorrect with sufficiency
- Model abstain less with RAG → provide information makes it overconfident
- Abstention can lead to lower coverage (abstaining from insufficient context that the model can still correctly answer with). But it can also mean question which were not abstained from has higher accuracy

# Speculative Coreset Selection
Coreset selection for LLM finetuning
- Consist of importance-driven selection and diversity-driven selection
- Problem: trade off between the two
- Solution: observe that small and large LM in the same family are trained on the same data, and thus use the small LM to speculatively approximate the coreset that would be used and evaluate on the large LM

Precursor: Speculative execution
- Sequential execution of instructions in CPU is inefficient because at any given time, only one resource is used while there could be more being in use for different instruction
- Pipelines were introduced to break instruction into stage that requires different resources, so that multiple instruction can be executed at the same time, given that they have executing stages using different resources → Instruction-level parallelism
- Problem arise: when a program’s logic depends on the outcome of an instruction that is still executing in the pipeline, meaning that even though a later instruction can be executing in the pipeline, it still have to wait for the result of another instruction before it (possible far)
- Observation: often times, these conditions can be checked many times in a loop, and after multiple iteration it may seems that the condition tends to turn out to be one over the other. 
- **Speculative execution** tries to predict the value of the condition before the actual outcome returns and execute it beforehand. If the condition is correct the program runs faster. Otherwise, the speculative execution is discarded

Precursor: Coreset selection/pruning. The difficulty-diversity trade-off
- Neural scaling laws suggest that error of neural network decrease in a power law relationship with the size of model, training dataset, etc.
- It has also been suggest that data pruning improve scaling behaviour, such that if less important and redundant data can be filtered out without compromising performance → lower dataset size for same performance mean more efficient scaling
- Coreset selection is a related and specialized method to select a subset of the most informative sample from a large training set - coreset - without compromising performance
- There has been 2 main paradigms of methods. The first one is based on the observation that several data points closed together tends to be redundant. Thus, these methods identify geometric clusters/regions, which is then pruned separately to decrease density. These are called diversity-based methods, since similar redundant data points are filtered out and diversity is still captured together by various cluster 
- The second trend in coreset selection basically use a scoring function to measure the difficulty of an example. The intuition is that more difficult sample carries more information. 
- However, the difficulty distribution is significantly skewed, and high density area often carries easier examples. So only selecting high difficulty sample risk losing easier sample that still well represent those high density area, reducing diversity
- How is difficulty measured? Ironically, through training: by training the model on the dataset, one get probe the training behaviour for cues about how importance/difficulty a sample is to the model. One such cues is the effort score, which measures the euclidean distance the model’s parameter travel to fit a single example.


Back to STAFF
- Borrowing the idea of speculation → verification, STAFF employs 2 stages. First it finetunes the smaller variant of the target model to create speculative scores. Then it use the target model to verify those scores, without having to finetune the larger target model.
- Speculative scoring: use effort score on smaller model
- Verification: this one is sketchy, where did they get the effort score for the target model

Lesson learned: coreset as a compression techniques focuses on difficult and diverse examples, but it seems that this will almost definitely loses information. It is unfit for retrieval when you actually want the original data to be preserved, and has to be used in conjunction with a knowledge base.
→ It operates under the assumption that data is redundant, which is not guaranteed in the world of retrieval. Redundancy means that to learn language modeling capabilities one does not need to retain information, whereas information recall is a completely different topic.


# Clustering
Types of clustering
- Centroid-based clustering: sensitive to start condition and outliers
- Density-based clustering: sensitive to high dimensionality
- Distribution-based clustering: need assumption of distribution
- Hierarchical clustering: 

In RAPTOR: Hierarchical distribution-based clustering
- Gaussian mixture model assumes that data is composed of a mixture of Gaussian distributions
- Formulation in clustering: Given a multivariate Gaussian distribution that indicates how likely a point belongs to a distribution among the mixture
- Soft clustering: for each point find likelihood of point belonging to each cluster. 
- Use some sophisticated mechanism with UMAP dimensionality reduction and Bayesian Information Criterion to determine optimal number of clusters k
- Then use Expectation-Maximization of GMM (a latent variable model) to perform clustering
- Recursive clustering: 2 level or arbitrary?

Simpler hierarchical clustering method: Agglomerative clustering, i.e. HAC
- The simple HAC algorithm first compute a matrix of similarities between single point clusters, then successively merge clusters with the highest similarities (bottom-up, greedy) and update the matrix until there is one root cluster.
- The choice of similarities between cluster matters: single-linkage measures the smallest similarities between any 2 element from each cluster, complete-linkage measure largest similarities between 2 element from each cluster, GAAC measure the average similarities between any 2 element from the union of the 2 cluster, ward measure the changes in error sum of squares when merging 2 cluster.
- Use scikit-learn for HAC: but HAC doesn’t have branching factor larger than 2. It’s rigid in a way that it follows this merge 1 by 1 process
→ Even GMM is more fitting at this point

Recursive clustering: apply k-mean recursively

# Memory
It seems a different kind of tasks/formulation/problem

# LOCOMO

# IRCoT

# DeepEval

# GNN-RAG
Key insight: weight matrix in GNN doesn’t depend on the graph representation
![[Drawing 2025-10-15 20.20.05.excalidraw]]
Key equation
$$\mathbf{h}_{v}^{(l+1)}=\psi\left( \mathbf{h}_{v}^{(l)},||^K_{k=1}\sum_{(v,r,v')\in \mathcal{N}_{v}}p_{v'}^{(l)}\cdot \sigma(q^{k}\odot r) \right)$$

Notes
- KG is different from normal graph
- Relation also have features, here features of relation are aggregated instead of nodes
- Recall: aggregation is done for each node by taking a weighted average of some “message” passed from neighbors. In this case the messages are the non-linear similarity between query embedding and relation embedding
- Even though in GCN we have the $\mathbf{H}^{(l+1)}=\sigma(\hat{\mathbf{A}}\mathbf{H}^{(l)}\mathbf{W})$, this is not the only way to form feature vectors for the next layers
- For GNN-RAG,  the message passed is $\sigma(q^{k}\odot r)$. On the other hand, GCN’s message is simply the previous node features layer. 
- Moreover, the adjacency matrix is replaced with the pairs of neighboring triplets, where the aggregation mechanism revolves around these importance score $p_{v'}^{(l)}$, which is a probability vector learned through a parameterized softmax layer $\mathbf{p}^{(l+1)}=\text{softmax}(\mathbf{H}^{(l)}\mathbf{w})$ over the last layer feature vector.
- Then aggregation is done multiple times in each layer, each uses a different sub-queries decomposed from the original query. The output are K heads, concatenated and combined with the self-node vector from previous layer. It is finally passed through an MLP $\psi$ to give the final output feature of the layer.
- Now 2 obviously necessary adaptation from conventional GCN was to change adjacency matrix into this relational embedding scheme, and then to also introduce query-dependent “messages” with a node probability representing the features from previous layers.
- The intuition over the rest, is that the probability parameter $\mathbf{w}$ learns a mapping from feature vectors to *transition probabilities*. And $\psi$ learn aggregated heads into feature vectors. 
- Optimization: Trained via node classification. Labelling of nodes: for each example, if a node is in the answer, then it is a candidate answer node, thus labelled 1, and vice versa. This means there’s still a need for training set, i.e. training is supervised. KL divergence loss is applied to fit the probability distribution to occurrence distribution.
- Inference: When only query is seen, candidate answer are **predicted** with the final layer probability scores. A threshold is applied to filter out most relevant candidate answer. Then question entities are identified in the graph, and shortest paths between each question-answer entities are resolved into **reasoning paths**. 










