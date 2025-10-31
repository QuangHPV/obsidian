# Previous pipeline
`main.py`
- Open YAML config to extract hyperparameters
- Boot up vLLM with chat template and GPUs settings
- Load data from .jsonl file (LongBenchv2)
- Setup multi-GPU processing: in particular dataset is **likely** split equally over available GPUs and a subprocess in the shape of a pipeline is run in each GPU.
- The pipeline includes: constructing KB, querying KB and aligning answers
- Construct KB: from `construct_KB`
- Query KB: from `query_KB`
- Align answers: from `utils.get_align`
`construct_KB/tree/build_tree.py`
- Chunking document: split into sentences, then 
- Build summary tree: Recursively build the tree by **dividing the leaf nodes** (chunks) into groups. **Process each group** recursively, until reaching the base case where 5 nodes or less is summarized directly into a node. After calling, **recursive function calls itself** again to summarized the roots of the groups into 1 final summary.
- Thus there is 2 kinds of summarization, summary of leaf nodes and summary of group roots (like merge sort).
- Actual summarizing: summarize text using `get_completion_local` from `construct_KB.tree.tree_utils`. `get_completion_local` use an OpenAI client to perform inference in vLLM (read docs)
- Each node is structured with a `'raw_text'` and `'embedding'` key
- Finally, the tree, represented in dictionary format is dumped into a json file.
`query_KB/tree/query_tree.py`
- Since tree building is done per example, identifiable by id, query is also done by example.
- First, retrieve context with tree traversal. This is the core algorithm. Starting from the root node, we traverse down the KB tree, at each node, we make the decision of whether to **expand the node using a significance score**. We then take the cosine similarity of the query with the child node to compute a softmax distribution, and the significance score is a portion of the parent’s significance score. 
- Since the children’s significance core is distributed from its parent, the root node is given a 1 (100%) significance score. Additionally, traversal path is saved (backlinks) for later examining and depth is also tracked for temperature scaling #wtf 
- All this means that for all children that has a low significance score, we deem it “specific enough” or that going more specific would not likely be relevant to the query. Thus **all the node we collect actually has low significance score**, while higher significance score is a sign for us to expand - go deeper because something more specific might be needed.  
- Optionally, top-k nodes are filtered for relevance before all nodes’ text is concatenated.
- Then perform clean up on context (such as markdown formatting and whitespace) and answer question with LLM. 
- Results + chosen context is dumped into a json file (per example)
`utils.get_align`
- Since answers are still raw text, we want to align it with the choices presented in LongBenchv2. We do this by using the model itself, using a prompt to force it to choose a choice (A to D) and nothing else
- We dump the raw text answer, the choice aligned and the ground_truth into a separate json (each example) for easier validation
`construct_KB/rag/build_rag.py`
- Guess: chunk then embed chunk in Chroma
- Chunking: usual suspect, split sentence then chunk by grouping sentence with overlap. 
- About Chroma: the way it works is you initialize a persistent client, specify the path to the database. You then create a collection and start to add data to it. You can add data in batch, you can let Chroma handle embedding, specify an embedding function, or pass in raw embeddings yourself.
- How RAG is built: here collections are grouped in batches. For some reason, they decided to build multiple database, each with one collection rather than just use different collections in a database directly.
- Also, it appears that they are using the concatenated context from all example, then chunk it and add to the single collection in batches. 
`query_KB/rag/query_rag.py`
- Get categorical collections, pass in collection, LLM, query, encoder to process each entry
- For each entry, encoder query, retrieve top K context from collection, answer question

`test.py`
- Use command line argument instead of config file, provide path to answer **directory** saved in align answer steps
- Load json in, count the total number of times answers are correct and divide by total number of example.
- Change to perform filtered test: domain and difficulty

#wtf 
- vLLM tutorial: try when have GPU (basically it’s just serve on local host then initialize OpenAI client to pass in text and get output). Begs the question of why we need vLLM in the first place (is it because of how unusable HF transformer is?)
- Chunking techniques: sliding window, punctuation-based, character-based
- Temperature scaling, similarity scores
- Need to find how effective is current approach handling long document, 
- Need to download ntlk punkt_tab


## Code structure improvement
Problems right now
- Hard to swap in and out datasets
- Preprocess pipeline non existent
- Parallel processing is dangerously and naively handled
- Hard to distribute global parameters down

# Bug fixes
- Added in notice about downloading nltk data and login to huggingface to get access to gated model
- Fixed unspecified global constant OVERLAP, SENTENCE_PER_LEAF, PER_SUMMARY
- Added an utility function to automatically pull chat template instead of manually downloading
- Used Qwen inplace of Llama/Mistral while access request is pending approval
- Added separate logging for each process for easier tracking
- Fixed GPU limit exceeded on memory hungry LLM by moving the process that initialize SentenceTransformer to their respective GPUs
- Can it be fast (the inference?)
- Fixed unbound variable
- Added config driven automated data preprocessing
- Wait until after vLLM can serve to start running other things (async optimization?)
- Fix id bug in RAG
- Fix multiprocessing bug in RAG: Chroma cannot handle parallel writes → don’t do parallel write
# Results
Single document QA
- Easy, 
	- Tree: 14/64 → 21.875%
	- RAG: 18/64 → 28.125%
- Hard
	- Tree: 29/111 → 26.1261%
	- RAG: 28/111 → 25.2252%
- RAG is much faster in building KB, possibly due to the simple encoding model by sentence transformer. Tree on the other rely on autoregressive generation by LLM, which takes a long time per summarization. 
Preprocessed, Single document QA
- Easy
	- Tree: 33/64 → 51.5625%
	- RAG: 26/64 → 40.6250%
- Hard
	- Tree: 40-44/111 → 36.0360%
	- RAG: 47/111 → 42.3423%
10 sentence per leaf
- Easy:
	- Tree: 
- Hard:
	- Tree: 47/111 → 42.3423%

MCQ
- Hard, multi-document
	- Tree: 19/91: 20.8791%
	- RAG: 
- Easy, single-document
	- Tree: 14/64 → 21.875%



```python
from src.hipporag.utils.config_utils import BaseConfig
config = BaseConfig(
save_dir="outputs",
llm_base_url="http://localhost:8000/v1",
llm_name="meta-llama/Llama-3.1-8B-Instruct",
dataset="musique",
embedding_model_name="all-MiniLM-L6-v2",
force_index_from_scratch=True,  # ignore previously stored index, set it to False if you want to use the previously stored index and embeddings
force_openie_from_scratch=True,
rerank_dspy_file_path="src/hipporag/prompts/dspy_prompts/filter_llama3.3-70B-Instruct.json",
retrieval_top_k=200,
linking_top_k=5,
max_qa_steps=3,
qa_top_k=5,
graph_type="facts_and_sim_passage_node_unidirectional",
embedding_batch_size=8,
max_new_tokens=None,
corpus_len=len(corpus),
openie_mode="online",
max_retry_attempts=2,
)
```

```python
import json
with open("reproduce/dataset/musique_corpus.json", "r") as fc:
    corpus = json.load(fc)

docs = [f"{doc['title']}\n{doc['text']}" for doc in corpus]
```

```python
from src.hipporag.llm.openai_gpt import CacheOpenAI
client = CacheOpenAI.from_experiment_config(config)

```
```python
from src.hipporag.prompts import PromptTemplateManager
template = PromptTemplateManager(role_mapping={"system": "system", "user": "user", "assistant": "assistant"})
ner_input_message = template.render(name='ner', passage=docs[-1])
```

chunk-8833fbdef0885e5bb6dd98230e459556
chunk-cbefecab61be89312e22838b47886673

```python
{'hash_id': 'chunk-8833fbdef0885e5bb6dd98230e459556', 'content': "Economy of Greece\nWorld War II (1939-1945) devastated the country's economy, but the high levels of economic growth that followed from 1950 to 1980 have been called the Greek economic miracle. From 2000 Greece saw high levels of GDP growth above the Eurozone average, peaking at 5.8% in 2003 and 5.7% in 2006. The subsequent Great Recession and Greek government-debt crisis, a central focus of the wider European debt crisis, plunged the economy into a sharp downturn, with real GDP growth rates of −0.3% in 2008, −4.3% in 2009, −5.5% in 2010, −9.1% in 2011, −7.3% in 2012 and −3.2% in 2013. In 2011, the country's public debt reached €356 billion (172% of nominal GDP). After negotiating the biggest debt restructuring in history with the private sector, Greece reduced its sovereign debt burden to €280 billion (137% of GDP) in the first quarter of 2012. Greece achieved a real GDP growth rate of 0.7% in 2014 after 6 years of economic decline, but fell back into recession in 2015."}
{'hash_id': 'chunk-cbefecab61be89312e22838b47886673', 'content': "Gene\nOrganisms inherit their genes from their parents. Asexual organisms simply inherit a complete copy of their parent's genome. Sexual organisms have two copies of each chromosome because they inherit one complete set from each parent.:1"}
```

```sh
CUDA_VISIBLE_DEVICES=5 python3 -m vllm.entrypoints.openai.api_server \
	--model meta-llama/Llama-3.1-8B-Instruct \
	--chat-template ../EXTRACT/chat_template/chat_template_llama.jinja \
	--port 8000 \
	--guided-decoding-backend lm-format-enforcer



meta-llama/Llama-4-Scout-17B-16E-Instruct
CUDA_VISIBLE_DEVICES=0,2 python3 -m vllm.entrypoints.openai.api_server \
	--model Qwen/Qwen3-30B-A3B-Instruct-2507-FP8 \
	--port 8000 \
	--tensor-parallel-size 2 \
	--guided-decoding-backend lm-format-enforcer
	--max-model-len 2048 \
	
```

```sh
CUDA_VISIBLE_DEVICES=2 python3 -m vllm.entrypoints.openai.api_server \
	--model nomic-ai/nomic-embed-text-v1 \
	--trust-remote-code \
	--port 8001 
	
CUDA_VISIBLE_DEVICES=8 python3 -m vllm.entrypoints.openai.api_server \
	--model nomic-ai/nomic-embed-text-v1 \
	--trust-remote-code \
	--hf-overrides '{"rope_theta": 1000, "rope_scaling": {"rope_type": "yarn", "factor": 4.0, "original_max_position_embeddings": 2048}, "model_max_length": 8192}' \
	--port 8001
```

```bash
curl http://localhost:8000/v1/completions \
    -H "Content-Type: application/json" \
    -d '{
        "model": "meta-llama/Llama-4-Maverick-17B-128E-Instruct",
        "prompt": "San Francisco is a",
        "max_tokens": 7,
        "temperature": 0
    }'
```

```ollama
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIPS64V9TYeFxZJnwY9YBZyGj6Gpu/wkTzycSmpgdocHA
```

# Update 9/9
Problems and refactoring
- To adapt to both ODQA and Regular QA, define an ID that specify the unique data source to index to/retrieve from. For regular QA, use example ID for index/retrieve. For ODQA, use a single shared ID `odqa`
- JSON parsing: multi-tier salvage loop. Raw load → Regex salvage → Re-prompt fix → Guided decoding
- Runtime: quite long at the moment
- Multithreading
- Multi-GPU

# Update 23/9
Solved for HippoRAG
- Brittle extraction of entities and triples: added robust JSON validation and repair with constrained decoding as a fallback
- Brittle QA prompting with incomplete cutoff and varying response format: added a single answer-only retry as a fallback 
New problems
- Answer quality depends heavily on quality of LLM used to extract Knowledge Graph, as well as embedding model used for fact search
- Transparency: As a result, at times, retrieved fact will not be relevant, resulting in all fact being filtered out (post recall recognition memory) and DPR result being used instead → some successful/unsuccessful answer can be attributed to fact, while some to DPR
→ Decision: give up and accept lower quality because of weaker model, meaning lower baseline for everyone so only comparison matters.

Tree pipeline
- Added Tree/RAG class, pipeline class, LLM class, Method interface, EM/F1 metrics, preprocessed dataset (HotpotQA, NarrativeQA) 
- TODO: Unify config loading, complete bootstrapping, add wrapper for HippoRAG and RAPTOR, asyncio, make a robust graph extraction and representation pipeline/class.

# Update 25/9
Done
- Adapted all method to Method Protocol
- Set up Docker and bootstrapping
- Config loading: support for multirun and crossrun paramters
- Add wandb logging
- Update README.md
- Align Tree’s component
- Decided not to use asyncio for control flow reasons
- Resolve the shared parameter dilemma: including output path that’s supposed to be different for different dataset/method
- Maybe support isolate pipeline for shorter run
- Preprocess MuSiQue
- Fix mistaking dictionary and object, touch up on stages/workflow orientation

TODO:
- Test run on NarrativeQA → HotpotQA → MuSiQue isolate


```sh
CUDA_VISIBLE_DEVICES=1,2 python3 -m vllm.entrypoints.openai.api_server \
	--model Qwen/Qwen3-30B-A3B-Instruct-2507-FP8 \
	--port 8000 \
	--tensor-parallel-size 2 \
	--guided-decoding-backend lm-format-enforcer
	--max-model-len 2048 \
```


Pseudocode for mergesort

```
function mergesort(a)
	Base case: if len(a) == 1 then return a
	Recursive case:
	- Split a in 2 parts -> b, c
	- b, c <- mergesort(b), mergesort(c)
	- d <- merge(b, c)
	return d
end
```

Pseudocode for split and summarize
```pseudocode
function split_summarize(a)
	Base case: if len(a) < cps return summarized(a)
	Recursive case
	- Split a into cps parts -> parts[cps], each element a subarray
	- For part in parts
		  summarized_partition = split_summarize(part)
	  end
	return summarized(summarized_partition)
end
```

# Some tree issues

Tree is not uniform
- Split pattern results in leaves of different depth: for example, if split factor is 9 and there are $9\times9 + 1$ nodes, then there will be 8 split with 9 nodes and 1 split with 10 nodes. So the 8 split is summarized immediately while the other one is split further
- So as long as there are differences in the number of children between siblings, there’s a potential for uneven splitting/summarizing
- This is not necessarily bad, but 

![[Drawing 2025-10-27 15.30.27.excalidraw]]
![[Drawing 2025-10-27 16.36.23.excalidraw]]
