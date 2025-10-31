Models: Transformer, Bert, RoBerTa, T5, PaLM, Llama, GPT, DeepSeek
Techniques: MOE, 
Evaluation
Finetuning
Task
- Language Modeling
- Question Answering
# Transformer
Attention Mechanism
Self-attention
Multi-head attention
Positional encoding
Layer normalization + residual connection
Encoder - decoder architecture
Revolution: BERT, T5, PaLM, Llama, GPT
# LoRA paper

# Efficient Transformer
FlashAttention
Xformers

# LLM adaptation
**Pre-training**: training LLM from scratch using trillions of tokens. Trained by self-supervised algorithm. Generally, training (or prediction) is done by predicting next token **auto-regressively** (also called causal language modelling). Requires thousands of hours across lots of GPU → output is **foundation model**
- Continued pre-training: Further training foundation model with new unseen domain data. Still use self-supervised learning. All parameter is updated, some original mix with new data

**Fine-tuning**: adapting pre-trained language model using annotated dataset in **supervised manner** or using **reinforcement learning** techniques. Some differences:
- Supervised training on annotated dataset: contains correct label/ answer/ preferences
- Requires fewer tokens. Primary aim is to enhance abilities like instructon following, human alignment, task performance
2 dimension of finetuning
Percentage of parameter changed: 
- Full finetuning: change all parameters of the model, include legacy finetuning on smallish model
- Parameter efficient finetuning (PEFT): only fine-tune a small number of **additional parameters** or update a **subset of pre-trained parameter**
Capabilities added: Instruction following, human alignment

**Retrieval augmented generation (RAG)**
- Adapt LLM by add a domain specific knowledge base → searched powered LLM generation. Use dynamic prompt **context retrieved using user question**, injected into LLM prompt to steer it to **use retrieved content instead of pre-trained** and possibly outdated knowledge
- LangChain is one popular RAG framework

**In-context Learning (ICL)**
Adapt LLM by **placing prototype examples in the prompt itself**:
- Few-shot learning: place input and output text only (like having a prompt template that demonstrate)
- Reasoning traces: add intermediate reasoning steps (e.g. Chain-of-Thought reasoning)
- Planning and reflection traces: adding information that teaches LLM to plan and reflect on its problem solving strategy (e.g. ReACT)
Choosing the right adaptation method
Consider various factor
- Model capability required for pursued task
- Cost of training
- Cost of inference
- Types of dataset

![[Pasted image 20250523154143.png]]
Post training: Alignment, RLHF, 
Agentic workflow
PEFT
- Finetuning must keep large checkpoint in memory → parameter efficient fine tuning avoid full parameter updates
- LoRA reduce matrix rank to speed up fine tuning then add back to model’s parameter
Flash Attention
- Attention takes a long time to compute (quadratic)
- Flash Attention is IO-aware, use tiling in GPU to speed up attention computation 
Quantization
Tokenization
- Breaking raw string of sentence into smaller tokens that can be inputted to LLM