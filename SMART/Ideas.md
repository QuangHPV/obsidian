Idea 1
Instead of a crude Tree, build a separate (file system/TOC like) index that records how chunks are organized (too little information)
- Each entry in the index belongs to a bunch of groups and subgroups and relationship of it to other chunk elsewhere
- Question: How to realize relationship? (maybe when building index have a global keyword dictionary that activates when it’s mention in other paragraphs)
- Question: How then to leverage relationships (hops, retrieval chains)
- Question: Can it be integrated with the Tree?
- Question: Why? Benefits is that the structure support multi-hop reasoning

Idea 2
Attention based on chunks summarization/encoding
→ Benefits?
- Compare to Recurrent Compression approaches

Idea 3: Try to consider all original chunks
→ Contextualization and precise retrieval: addressed in HippoRAG2

Long context many aspects
- **Retrieval quality** → prioritize
- Reasoning and understanding
- Lost in the middle

Problems
- Dependencies
- What’s the benefits of tree structure?
- Why traverse that way? Why can’t we consider all chunks in bottom up manner?
- Online update is not priority 
- Constraint: want to amortize upfront KB cost over low cost inference 
- Hard negatives: RAG might still get stuff that seems similar but is not of use, which are especially harmful and noisy for LLM

Gaps in Knowledge Graph
- Global themes: overlapping themes, evolving themes, 
- Dependencies: directed edges?
- What is missing from original RAG and how does GraphRAG enhance it: RAG chunks are segmented which lack contextualization and 

# Themes
Overlapping themes
- If there are themes, then they likely won’t be query dependent → can pre-index
- Themes overlap, how do human understand high level idea - abstraction?
- Summarization is not necessarily abstraction!! But abstraction/inheritance does not necessarily represent a theme. 
- Summarization is only a theme when the there are multiple related instances of the theme. 
- Repeated summarization risk losing the theme over time, and thus theme should be realize for 1 level at best
- But then the benefit of hierarchical structure is?
- Themes: doesn’t matter if the theme overlap, we just need a way to detect theme that can overlap
- Then: similarity search for chunk, then have an index where chunk and themes are related (matrix). Subsequently, either summarize the chunks within a theme to contextualize the queried chunk or allow expansion onto other chunks that have the same theme as this chunk → chunk level connection
- Themes can also be themselves nodes, nodes are connected to documents. Workflow can be query → themes → chunks → themes → chunks. But will be separated from high level ideas. 
→ Pattern recognition for dynamic overlapping theme clustering
- Problem: how can you say that there are 2 themes if this vector is close to both other vectors that’s supposedly different → vector is not good for chunk representation
- Why clustering might be better than chronological grouping
Community detection
- New knowledge: is there is a graph structure, the theming can be modeled as **community detection** instead of clustering, which work on a flat structure
- Indeed, clustering works on flat structure because vectors cluster together simply because they are close to to each other (distance metrics). Thus, if there is an overlapping clustering mechanism, it can only model partial distribution of clustering. This means that there is a probability distribution that dictates how much a node belongs to a cluster, it is simply softening the boundaries between cluster, not detecting actual multidimensional clustering.
- Whereas in chunks, since there are discrete entities in chunks that can signal equal similarity over different dimension (A, B might share concept x but A, C might share concept y with the same level of importance). Therefore it is importance that overlapping happens without divided importance
- This is where a graph structure can help, since overlap in graph structure just means that there are edges coming out of a certain nodes in more diverse directions. Community detection can detect overlapping communities using what is called **Affiliation Generative Modeling**
- Via this mechanism a community detection structure can be used to generate back the graph, and by maximum likelihood estimation we can optimize the structure to generate the graph back as close as possible. The closer it can generate, the more correct the community detection is.
- In the end what we hope to achieve is this learned community detection structure that well represent the diverse, multidimensional and overlapping themes that is present in the corpus. This also has implication on online learning since this structure can also be **fine-tuned** as a generative model.
Graphs of chunks
- To create the graphs of chunks, we need a mechanism to link chunks together. We suggest the notion of **concepts** which basically mean entities and relationships that exist within a chunk of text
- For each chunk, generate **concepts** and add it to knowledge graph. If one chunk generate concepts that has been previously mentioned by another chunk then t
- When a concept is added to the KG, a backlink is formed from the node back to the chunk. Basically now a node forms a relationship between all chunks that reference it.
- From here form a bipartite graph between chunks and nodes, we need somehow to consolidate this bipartite graph into a graph between chunks such that the edge between chunks are weighted and meaningful. One simple way is to just form an edge between every two chunk that share the same node. 
- What we haven’t figured out yet: how to turn this bipartite into something that we can perform community detection on. One way is to make this bipartite graph an affiliation generative modeling in and of itself. So then we can make a network of chunks that already has these communities as **concept nodes**, and we don’t need . Traversal becomes probabilistic, since edges are formed probabilistically. Nevertheless, the community structure is used can guide chunks retrieval (how?)
- Problem: these communities are not semantic. How will we know what a community represent if we have formed one? Since communities are supposed to support traversal and capture themes? If it’s based on mere occurrence what if there are synonyms that refers to the same things
- Important question: how is this better than GraphRAG which only uses entities and relationship graph with summarization, or HippoRAG which uses KG also with backlink to chunks.
Traversal of graphs
- Given a well formed graph of chunks, the goal of traversal is to gather as much precise and relevant information from including entire chunks as possible, while also collecting themes that is related to the query

Entities vs chunk level connection
- KG entities and relationship is prevalent. But there’s a risk over
- Idea: delegate traversal cost to indexing cost. If dependencies are present in the document and independent of the query, why not realize it beforehand? 
- Why do we have the graph structure, only to do one or 2 hops? Can we 

Continual update (since efficient is one big factor)
- Evolving theme: Clustering is average. New centroid in (when to have new centroid in?)
- Active theme recognition
- Theme is better recognized during retrieval time? → Structure to facilitate faster theme recognition? → but theme should be external, query is contextualized by theme.
- For continual update, dynamic learned structure might be better.

What’s great about the Tree
- Reduced search time: Basically the Tree is like a Binary Search Tree
- But if we really want for it to work well, observe that: Binary Search is often based on some ordering, and so the **similarity matching** used for node expansion will need to adhere to that ordering. Either we can use a different **ordered** matching or we can alter the ordering of the chunks → second way we can order them based on semantic cluster → community detection
- But if we really think about it, that should only work well when chunks can be grouped discretely together
- Other search/indexing techniques: 

Dependencies
- If we can have a way to link chunks together → AGM/BigCLAM can generate the communities for us
- If we can have a way to contextualize the communities (e.g. summarization), we can provide context to either aid generation or guide retrieval
- If we can have a way to traverse the graph based on these overlapping communities → goal is to capture overlapping theme on indexing, then choose the right theme on traversal

# Competition
Reflection of the above ideas after having read HippoRAG2
- HippoRAG2 both address themes and dependencies recognition. They phrase it as sense-making and associativity task → we have to target both if we want to compete
- They address the fine-grained level of details that is loss when constructing graph, posing a solution by integrating the passage in the graph as kind of “reference nodes” → the concept-context tradeoff is real
- Chunk-based graph would go onto the other side of the tradeoff → sacrificing concept for context. Balance between both is likely better → HippoRAG2 already is doing it
- How they simulate chunk-to-chunk relationship: since chunk relates to each other via entities that they share, if 2 chunks link to the same entities, the KG would represent it has 2 synonym connecting to those 2 chunks (passage). In PPR, even if those 2 entities were never matched with the query, associativity mechanism

Scratch all of it
- One way is to improve existing HippoRAG (which would be challenging and hard to be novel)
- The other is to find problems HippoRAG didn’t solve → the why? Efficiency is certainly one thing. Multimodal capabilities is another

Friction point
- Why does GraphRAG even work? Did it retrieved for relevant info, did it add information? How did changing (“improving”) the retrieval output that way help improve QA performance
- Quantifying performance: Ablation studies are done to assess components’s effectiveness, use that to open the blackbox
- Query to triple???
- Associativity is not dependencies. If it only use previous entities to derive new entities, that’s just aggregating evidence (though might still be useful, how useful is another question). At the same time, we don’t really know how PPR work so that’s hard to tell.
- What is memory? Long-term memory specifically. 

# Update 12th Sep
Raw performance
- Multi dimension and adaptive entities relationships (how about chunks relationship)
- Revert from graph connectivity to embeddings. Will only ever need chunks
- 

Efficient retrieval → literature review
- REFRAG
- Cartridges
- KV cache and KV compression
- Smaller representation: LoRA, floating point precision, pruning
- Data efficiency: less data, performance retained → not so applicable in this case
- 

Continual learning
- Support for continuous integration → rigid structure hard to change
- Parametric: numbers can be dial → fix size but risk catastrophic forgetting
- Non-parametric: dynamic structure like graph can be hard to build/maintain efficiently


Some ideas
- Skip connections between tree levels
- Flatten tree into overlapping parents: traverse by 2-level flat search → vote
- Cache a pruned tree/graph
- Compress parent into token level representation
- Train a small model to learn how to expand

Some interesting questions and directions
- About the Tree: Too many overlapping work
- About graphs: The entity graph feels weak, why?
- About multi-hop retrieval: What about question that pops up upon receiving a chunk that is not semantically similar to query (secondary relationship)?

# Scratch note 29 Sep
Where are we?
- Knowledge Graph approach with triples → associativity/reasoning
- Hierarchy/Summarization/Compression → contextualization/granularity
- Real challenge: sufficient context, hallucination, reasoning, retrieval accuracy

Knowledge graph: why exactly? The thing that did worked
- Similarity between query and document is sloppy so increase the granularity to search entities/triples instead → improve accuracy
- Associativity for multi-hop reasoning: traversal of graph must involve some starting point, which are supposedly primary nodes. Resolving/following the path from/between those nodes realize secondary nodes/relationships. → a form of rigid multi-hop reasoning that might not be adaptable to every situation

Compression
- Purpose: improve efficiency, but also if we’re only keeping general ideas, we might be filtering out irrelevant details → reduce hallucination. Another potential benefit is providing a higher level view of the information → global contextualization
- Methods: summarization, compression, Coreset

What’s wrong?
- Is Knowledge Graph a good representation of information? 
- Are entities/relationships/triples enough to capture the complexity of the information?
- Compression induce loss of information: how can we be sure we are not losing the information we don’t want to lose?
- What does sufficient context look like?
- How much reasoning, of what kind is required?
- Are we under the assumption that there exist a subset of gold documents, with which the LLM is guaranteed to answer the question correctly?
- If not, then why so and how are to accommodate such ambiguous requirement? → memory module: semi parameterized

To tackle problem
- Bridge the graph-chunks representation gap
- Uncertainty in response to measure retrieval abstention/confidence
- Discriminative model for noise filtering 

# 6 Oct - Reflection

On the nature of reasoning
- Reasoning is a process, not an outcome. 

Improving embedding contextually
- Graph of chunks
- Aggregate implicit relationship from neighboring chunks, somehow to generate better embeddings
- Matrix representing cross chunk relationship. Measure their relationship using the original text, not embeddings. 

Traversing a knowledge graph
- In PageRank, hops forms uniformly random walks that converges into a stationary distribution, basically the global importance of nodes based solely on the graph topology
- In Personalized PageRank, some source nodes are selected so that the output score is the relative importance of nodes to the source nodes, but still based solely on the graph topology, and assume complete uniform random walks
- Graphs are Markov chains with non-uniform transition probability distribution. For Knowledge Graph, not only the edges between nodes are difference and multidimensional, but the nodes also have properties themselves
- Graph Neural Networks create a framework for message passing and node features propagation/aggregation. For GCN, a normalized adjacency matrix aggregate neighboring node features and propagates through a learnable weight matrix to form intermediate node features. 

# 10 Oct
The tree could be really good for conversation when there is a need for summary
- Keeping global context under limited context window
- Most conversation exhibit temporal recency more than unified setting
Making it adaptive
- Grow sequentially, summarization is **detached/batched/queued**
- Maybe can have query as a unfilled node linked to every other node, and message passing is done query dependent


Graphs
- Explore KGQA reason reveals that 

# After 16 Oct meeting
What’s good (I guess)
- Pipeline implemented
- Found GNN-RAG

Now back to the tree :)
- Clustering is eventually beneficial in the end because binary search formulation assumes order, which is hard to do in multivariate samples
- After all, if 1 query is going to matched more than 1 k subtree anyway, then is there really any benefits when deciding which parent node to match?


Results: And instead of raw numbers and tables, why not do a hyperparameter search to tuned it to the best setting (efficient greedy) and then show the variant in each method

Summarization incur significant information loss and obscurity. Best to use a simple but effective summarization techniques that does not have this property.

Techniques for dealing with Long Context
- Decomposition: process short chunks sequentially → Benefits: can consume all text dynamically
- Data synthesis: align LCLM with complex task by training them on data synthesized to encapsulate such task → Benefits: basically internalized reasoning
- Compression: compress to filter out irrelevant details → data efficiency, but in the end it’s done on demand
→ Implication on scalability: Given a model with fixed capacity, decomposition means increase compute thus scale performance. Data synthesis is finetuning, which improve task-specific performance but has no guarantee over long context scalability. Compression means to improve data efficiency.

→ Implication on offline indexing: Offline indexing offload inference time compute to online indexing. But since it needs to stay fixed, it might not be fit for dynamic reasoning
→ Conclusion: nothing


# Stuck

The fact of the matter: one can pour as much intuition over what will help the model perform better, but in experiment there are other concerns
- Does it still perform good on simpler dataset?
- Are there actually those instances of challenges in the chosen dataset?

The better way forward
- Look at the difficulty people are actually facing, and target it
- Focus on overfitting to the benchmark, which is not an easy task for non-parametric methods

Graphs
- There is a mismatch between the way graph represent information and the way LLM use information
- LLM expect documents, or tokens organization that easily match pattern learned during training
- What graphs give back are either fixed documents (which is some case is not enough because one might need the entire context or giving the key information alone might not help), or reasoning paths that doesn’t well represent original information (an immediately obvious problem when )
- Unsupervised graph representation learning: use a contrastive loss to combine node features and graph topology to create output nodes. 
- What the graph’s role should be in RAG system: not data augmentation mechanism, but network of relations to be used. 
- Incorporate summarization nodes in the graph, and somehow let it guide traversal and then be collected

A generic view
- Sometimes we don’t know when there’s enough information for LLM to adequately generate solution
- We might be able to tell when we need more information, and allow LLM to increase its capacity (entropy)
- If the method prevents flexible adaptation, it might not be very scalable

Tree
- If we care about temporal similarity, encoding is to capture that somehow, before clustering, yet future integration will be even more difficult
- Multi-level summarization destroy information: find efficient long context summarization techniques
