Problem
- Too many configurations
- One configuration have non-uniform behavior
- Environment incompatibility
- Resource constraints
# 🤗 Transformer
## Models and Tokenizers
- `pipeline` function get raw input string, preprocess, infer them postprocess 
- Tokenizer tokenize text string into IDs (one for each word/subword), not word vectors, while also providing start/end token, and attention mask
- `.from_pretrained()` will pull the pretrained weight from the Hub
- The word **Auto** likely means automatic selection based on model type
- Invoking Models convert input tokens into a ModelOutput object. 
- Using `.generate()` perform **autoregressive inference**, which create an entire output sequence and perform postprocessing into token ids.
- Postprocessing: `model.generate()` returns a list of IDs (tokens). Use `tokenizer.decode()` to convert it back into strings.
- It’s important to understand that **autoregressive generation** predicts the immediate next token based on previous token. However, there are generation (decoding/sampling) strategies that is not strictly greedy search (selecting the most likely token). 
- An example is **beam search** where to beam width is kept constant to select the top-k most likely **pathway** until the end of sequence is met.
## Dataset
There’s different types of dataset

# The configurations
YAML files: a data serialization language, used for writing configuration files. Designed with flexibility and accessibility in mind

YAML syntax
- Mapping: unordered set of key-value pairs, keys are unique
```yml
base-model: llama
```
- Sequences: ordered series of one or more nodes. Sequences can be used as value in mapping
```yml
domain:
- devops
- devsecops
```
- Literals: content of a scalar node, data which can be represented in various form
```yml
tutorial:
	- yaml:
	
```
- Indentation: 1 indentation level over mapping means that a value of a key is itself a mapping. Indentation has to effect on sequences
- Wish: there was tool to convert JSON to YAML

Model
Families of model (open source only)
- llama
- 
Model quantization
# Datasets
Finetuning datasets
HuggingFace dataset
Dataset types
Instruction, completion, chat 
Data curation: web scrapper
# Training configurations
Gradient accumulation

# Checkpoint and Log
Output and save
Logging
# Evaluation

# PEFT & LoRA
Rank
QLoRA
# Miscellaneous
DeepSeed and FlashAttention
