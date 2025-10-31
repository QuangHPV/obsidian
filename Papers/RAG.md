# Survey
RAG consist of 3 parts: retrieval, augmentation, generation
## Overview of RAG
Model’s reliance on outdated training data → lacks capability to provide updates on recent information
RAG: retrieve data from external knowledge base
**Naive RAG**: follow traditional process of *indexing, retrieval and generation*
- Indexing: cleaning and extracting raw data from diverse format → segment into chunks due to context limitation → encoded into vector representations using embedding model, stored in vector database
- Retrieval: use same embedding model to encode user’s query → compute similarity scores between query encoding and chunk encoding → retrieve top K chunks with greatest similarity → use as expanded context
- Generation: synthesize into coherent prompt. Model’s approach can use its inherent parametric knowledge or restrict to information contained within document
**Advanced RAG**: enhance retrieval quality through pre-retrieval and post-retrieval
- Pre-retrieval: indexing optimization (data granularity, index structure, metadata, alignment, mixed retrieval), query optimization (transformation, expansion)
- Post-retrieval: effective integration of context → rerank chunks, context compression 
**Modular RAG**: enhance adaptability and versatility #wtf
New modules: introduce to enhance retrieval and processing capabilities. 
- Search  enable direct search across various source using query languages. 
- Fusion employ multi-query strategy to expand various perspective, using parallel search and intelligent reranking. 
- Memory leverage memory to guide retrieval, aligns text more closely with data distribution through iterative self-enhancement 
- Routing: select optimal pathway (summarization vs searches vs merging streams)
- Predict: reduce redundancy and noise by generating context directly through LLM
- Task Adapter: tailors to downstream task, prompt retrieval for zero-shot input, task-specific retrieval through few-shot query generation
New patterns: not limited to Retrieve - Read of Naive and Advanced RAG

**Finetuning vs RAG**: both LLM adaptation
- RAG excel in dynamic environment, consistently outperform in knowledge intensive tasks
- FT: internalize structure, enable deep customization of model’s behavior/style (?)

