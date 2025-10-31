TODO (Read, Think, Do)
- Track dependencies using a separate graph from the tree
- Test if chunking strategies affect performance of Tree greatly
- Find more long context datasets, possibly with a better suited format than MCQ
- Explore other task that is related like QFS or conversational 
- Try a different way to build trees: rely on how crude the thing is chunking technique

Reading/Coding
- [[Random stuff]]
- [[Eliciting In-context Retrieval and Reasoning for Long Context LLMs]]
- [[FG-RAG. Enhancing Query-Focused Summarization with Context-Aware Fine-Grained Graph RAG]]
- **Graph RAG** → Implement → Integrate → Ablation
- Light RAG
- Chain of RAG
- Knowledge graph extraction
- [LOFT](https://github.com/google-deepmind/loft)
- Chunking: Read
- Multi-hop Question Answering

Reminder
- Read fast. Read a lot. Find the right one to read.
- Think about how you can come up with ideas
- Seek feedback. Reiterate.
- Think about more specific questions to ask

Might do
- Use more models and compare the gains
- To find out how crude it is, need to use different settings to show if there’s a gain/loss when changing the size, find out if there is a trade off between current architecture and others. It should not be limited to chunking size (not guaranteed)
- Try a different relevancy measure (least priority)
- Multimodal capability: multimedia (low priority)

# Current Workflow
- Construct a knowledge tree where each parent node is a summarization of child nodes
- Given a query, traverse the tree and based on similarity between query and nodes. Each siblings node are scored and selected
- Why? In CoA, workers agent processes chunks in a sequential manner, this had several problems. Chunking the documents this way risk losing the global context, which means that things that are scattered across different chunks might not get a chance to consolidate useful to serve the query?

Limitations/Question (leave out for now)
- Clean up code: makedirs exist ok, consolidate functional modularization into class for contextual objects
- What is wrong with the current tree building process? How does different tree structure affect the effectiveness of traversal? Tree building process is current crude, fixed length
- Beam search/Temperature???
- If low significance score blocks further exploration, is there a risk that setting a threshold will prevent the traversal from ever diving deep enough, i.e. through layers of summarization, would we lose that laser focused level of details needed for precise answer? Setting a low threshold gives more opportunity for specific relevant nodes to be collected, but risk retrieving irrelevant documents. Furthermore, if deeper node can have more relevance to the query to their summarized ancestors, they are still limited by the score passed down by the ancestor. 
- Cosine similarity measures between 2 vectors, which are the embedded “sentence” formed by sentence transformer. Is it better to embed in the sentence level or at the token level then use a dataset-wise similarity?
- Multimodal capability: multimedia

Problem with LongBench (or more precisely the current formulation)
- Alignment might need to involve use of context
- Some questions provide context but the task given is hard to be answered without being given the choices
- Some questions do not provide context at all
- It’s uncertain how will the LLM deal with aligning the answer with the choices, since some question require the choice and some do not.
→ If we have to change the dataset to suits our framework, does that turn LongBench into something easier because we did that preprocessing which alleviated some responsibility in answering the question from our framework? How truthful and transparent/dismissable will our result be?
→ Begs the question if we need alignment at all, since choice are so oftenly crucial to answering the question
# Update 6/8
- Arun says that the problem is about long context. Since long context has implications on memory inefficiency/lost in the middle/etc. we want to keep it short
- From this problem of optimizing retrieval for better performance and efficiency, we face the challenge of global context and dependencies
- Knowledge Tree seems to provide more global context but doesn’t yet solve the problem of **dependencies**. Furthermore, there is no way this structure can effectively represent dependencies
- Zhijian says that we need to clearly define the motivations behind this Knowledge Tree and that it is difficult to maintain this structure online or continually
- Zhijian mentions something about **indexing** in the sense of making a text database, which leads to a data structure that support indexing, insertion and query. Additionally, there is this idea of **categorizing** use case.
- Arun mentioned 2 distinct domain of fixed long context and **evolving long context**. The latter has something to do with multi turn conversation or reasoning
- Search for **knowledge graph in LLM** result in GraphRAG which is different from the Local to Global GraphRAG. But GraphRAG already mitigate global context so Knowledge Tree becomes less viable
- Then turn to compression of knowledge, because we realized the problem is that since the document is long, indexing it in some kind of data structure will result in loss of data → compression. Compression likely means summarization but there might be more than that
- Arun search for **compression** and found LongKey along with some other papers (ask him later)
- Zhijian had the idea of matching distribution from one without compression context to one of compressed context. When proposed to Armando, he had a different idea of using a small Transformer and train it to repeat what it inputs to mimic the mechanism of long term memory

→ Investigate the literature in indexing, knowledge graph, evolving long context, compression for retrieval, etc. Papers Arun found
- WildLong
- LCIRC
- LongMagpie
Datasets
- [InfiniteBench](https://github.com/OpenBMB/InfiniteBench)
- [RULER](https://github.com/NVIDIA/RULER)
- [HELMET](https://github.com/princeton-nlp/HELMET)
- Multi document on LongBench
→ More importantly, ask if we are ditching the Knowledge Tree idea entirely, if so what are the directions ahead.
→ Most importantly, think about where we are, what problems we are facing and how we can go about solving those problems (or go about finding better problems to solve)

Lingering task
- Code: try datasets

# Update 15/6 
- Arun explain that we want to **keep the scope broad**. So question answering is better than just retrieval because it also test at reading comprehension and reasoning
- Zhijian express frustration with RAG and suggest that we instead **internalize the knowledge** using finetuning. This is possible via use of a **Coreset**, compressed representation of the long context but still enough to recall precise information.
- Arun devised a plan to think of the **high level problem** from there identify different **use case** to motivate the research problem, then find **dataset** that would evaluate the performance according to those use cases
- Arun suggest that global dependencies should be a focus. He then briefly describe an idea of realizing **relationship between chunks**. If noticed investigate further
- One of the most important thing that wasn’t mentioned until the end was to find out **what are other people’s doing** about these specific problems → plan to read even more papers, but need better strategy for more recent, relevant papers
- Zhaoxuan note that we have all these problems with the Knowledge Tree, so why are we finding datasets instead of **solving those problems**? He also suggested **merging all the context** into one. I reply saying that an Open Domain QA dataset would be a better fit, thus the reason I’m testing datasets
- How to read paper by Arun: Search from Google Scholar using keyword, check for **forward citation**, limit to more recent works (by years) and ignore survey. Repeat to find most relevant and recent works
- Zhijian also pointed out that **inefficient** is different from **expensive**. Basically, this means that it is inefficient but it can still be inexpensive, just that there’s room for optimization → now we are both inefficient and expensive

TODO
- Fill up the slides with 2 found dataset and 2 found paper that are most relevant
- Read more papers

# Preparation for 19/8 meeting
3 main part
- Recent methods: LongRAG, ALR^2, Adaptive-k, FG-RAG/MKRAG/ArchRAG, Search-in-Context, ICR2, CoLoR, AgenticLU (Compact)
- Recent datasets: HELMET, LOFT, RULER, HotpotQA, LongBenchv2
- Problem with Knowledge Tree
Meeting recap
- Prof Alok showed little interest in the “other methods” that doesn’t require a Knowledge Graph. He also said that Knowledge Tree is a **specific form of knowledge graph** and the big difference is in how we are managing **chunk** relationship instead of **entities**
- Datasets finding were “frowned upon”, when mentioned the messy preprocessing pipeline, people questioned why not sticking to LongBench. Need to persuade them further with results
→ Get the dataset thing done quickly, start generating more (useful) ideas, focus on Knowledge Graph instead of wandering off
# Update 25/8
Done
- Ideas: AGM → BigClam. Hierarchical clustering/community detection
- Code: refactor tree for easier modification, preprocessed HotpotQA

Now
- Data-efficient: Read more on indexing → as alternative to binary search
- Code: write pipeline for ODQA/basic metrics for QA (EM, F1)
- Integrate more dataset (NIAH test for extraction capability)
- Find use case, find out if they are really coupled with tasks from datasets or just scenarios/settings that requires a different strategy but same format
- Read TreeV2 and TreeV3

Discussion
- HippoRAG2 is direct competitor → Read
- We focus on efficiency, that’s why test time method is being avoided
- Memory might be the end goal. Look into how human remember things
- Our goal is different, it’s for long context.  → reproduce HippoRAG2 result then align it with long context
- HotpotQA/NarrativeQA might be a better choice for IR system
- Focus on the why might be better than the how
- RAG rather than LCLM: 

For discussion
- ArchRAG addresses: 



