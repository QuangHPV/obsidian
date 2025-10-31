# PyTorch
How much can you still do?
## Tensors manipulation
**Creating a tensor**
- From list, tuples, numpy array
Common constructor
- ones, zeros, empty
Random tensors and tensor like other tensors
- Uniform distribution, normal distribution
- `_like`
Number ranges: arange and linspace
- Difference?

**Pytorch operations**
Tensor - tensor
- +, -, `*`,... -> point-wise
- Matrix multiplication, dot product
Tensor method
- sum of columns? rows? all? move through row -> sum columns

**Tensor manipulation**
Indexing: 
- Negative index
Flatten and reshape
- Play around if dimension and order
Squeeze and singleton
- did you had to index 0 before you can access the dimension you want?
Permutation
- 0, 1, 2 -> 1, 2, 0
Concatenation
- along which axis?
torch - np conversion
**GPU**
CUDA
- device, specify the device, test if available
- change using to, move using cpu/cuda
## Data Loaders
- torchvision datasets, transform data to tensors
- Cross-validation?, train and set, shared properties can create over confidence, small data size can cause overfitting
- Transform data to create more data → success
- Dataloaders: split data into mini batches, transform and compose
## nn.Module
- Train MNIST with softmax
- CNN - CIFARM-10
- Basic: Multilayer perception
- RNN
- Transformer
- Attention
- GANs
- Transfer Learning
## autograd, backpropagation
Model architecture
- Pytorch way
Model diagnosis
Model comparisons
Performance evaluation

## Training loop

TODO
- Watch the entire 24H 
- Store most in Colab notebook
- Question how they do things? How we would do it ourselves?
→ Here is a more succinct summary of what happened

Concepts
- Autograd

Tensor
Dataset, DataLoaders
nn.Module
Training loop

## Domain libraries
Computer Vision: torchvision
- transform
- Datasets
- Pretrained models
- Object detection: bounding boxes
- Image segmentation: U-Net
- Vision Transformer

Natural Language Processing (without torchtext)
- Preprocess corpus
- Word embeddings
- RNN, LSTM, Attention
- Transformer

# Transformer
## Transformer & Dataset
## TRL
## PEFT & axolotl
# Concurrency & Parallelism
TL;DR: Concurrency and Parallelism is not the same. Nowadays, concurrency is preferred unless you have reliable parallelism. Choice of method comes down to whether you have I/O-bound or CPU-bound task
- For I/O-bound task (where code have to wait for I/O response longer than other execution) → Concurrency: asynchronous programming/multithreading
- For CPU-bound task
In Python there is confusingly many choices for concurrency & parallelism
- For multiprocessing: either use `multiprocessing` or `concurrent.futures.ProcessPoolExecutor`
- For concurrency: either use `asyncio` or `concurrent.futures.ThreadPoolExecutor`
## Multithreading

Recall
- A process is a program in execution, whose memory layout consist of code, data, stack and heap
- A process have states: New, Running, Waiting, Ready, Terminated. Since only one process can be running on a processor at any time, to allow for multiprocessing other processes need to be switched to other states.
![[Screenshot 2025-09-03 at 15.37.25.png]]
- Scheduling of multiple processes on a single processor requires swapping in and out processes, changing their states. When a process is interrupted for kernel routine or for another process, a context switch occurs and the current context needs to be saved somewhere (Process Control Block)
- A process can have multiple thread of control that allows for multiple task at the same time. It’s important to distinguish between multithreading and multiprocessing. In multithreading the threads share the same resources like code/data or I/O and thus cannot truly run in parallel at the same time. It can only interleave threads so that their long range execution overlap for better responsiveness in case a thread takes too long, this is called **concurrency**. Multiprocessing is true **parallelism** where 2 process is run on 2 separate processor and they run independently. The 2 ability are **not mutually exclusive**
- The need for multithreading comes from optimization and scalability. If one tries to create a new process to serve an incoming request (parallel or non parallel), even if the request can be promptly served, the action of creating, queue, terminating a request induces overhead. Meanwhile multithreading is typically more efficient, rather than creating a new process a new thread is made in the same process that was to create the new process.

Implicit threading
- It’s also important to note that parallelism doesn’t have to happen on a process level. Thread can also achieve parallelism through the use of “multicore processing”. This is where, though 1 process stills run on 1 processor, a process can contain multiple core that allows parallel execution of threads within the process
- This creates more complexity for the user of threads/developer who are tasked to managed threads themselves, especially when recent technologies have made it possible for the number of thread to reach thousands. 
- Implicit threading is where user only need to specific *tasks* that is to be run in parallel and let the runtimes handle the thread management
- One implicit threading mechanism is the “thread pool” where are pool of idling threads is created on start up. Upon request, idling threads are awaken and assigned request, and if there are no idling threads requests are put to wait in a queue.

Python GIL and concurrency
- Python’s Global Interpreter Lock is a **lock** that a piece of code to acquire to execute. While the lock is being held by a piece of code, no other piece of code can acquire it and execute.
- While this doesn’t prevent multithreading, there can be no true parallelism even if system threads can execute at the same time. Python decided to prevent such behaviour for fast implementation purposes but as it has matured it has plan to abandon the GIL
- Meanwhile, the GIL can be released …
## asyncio
Asynchronous programming is where you have a piece of code that can let other pieces of code execute while that code wait for I/O response.
- This is different from multithreading because `asyncio` works on a single thread and still achieve concurrency through a mechanism called **cooperative multitasking**
- It can often be more efficient than multithreading because of the overhead thread management incur
- For heavily I/O-bound task, asynchronous programming (via `asyncio`) is often the better approach

How it works
- `async def` defines a coroutine
- `await` in a coroutine allows the event loop to give control to other coroutines
- `gather` escape the async/await loop, collect all awaited coroutines
- For `tqdm`, use its specialized `tqdm.asyncio.gather`
# vLLM
Used for LLM inference
- Even though this is a research project, we are using vLLM, which is meant for production because it **facilitate inference**, which is **all this post training pipeline really need** from the model (no finetuning)
→ It’s a realistic and optimized way to perform inference

## How it works
- The actual benefits in production is **efficiency** which comes from the PageAttention mechanism (v in vLLM as in virtual)

Recall that in OS memory management
- **Virtual memory** creates an illusion of a logical address space much bigger than the size of physical memory. This is implemented as **demand paging**, where we swap out a page in memory to make space for a demanded page when there is a **page fault**.
- The **page replacement algorithm** ensures the minimum number of page faults. For example, Least Recently Used (LRU) replace the page that hasn’t been used for the longest period of time, since recently access pages are more likely to be accessed soon.

Similarly, vLLM implement PagedAttention. The context that necessitate memory virtualization is the **KV cache**. 
- In the Transformer architecture, the Key and Value are cached during autoregressive generation in a cache called KV cache
- Previously, the entire KV cache is kept in the GPU’s memory. PagedAttention divides the KV cache into separate **blocks**, allowing for a contiguous local block to be allocated non-contiguous block in physical KV cache
→ This eliminate memory fragmentation, allowing KV cache to be reserved only if necessary
- Moreover, vLLM implement scheduling, which is analogous to OS’s swapping, so that when KV cache demand surpass GPU’s physical limit, KV cache of some request is swapped out to CPU’s memory

Another advantage of vLLM comes from **continuous batching**. 
- Due to significant variability in user prompt, traditional batching might wait for all sequences in a batch to finish before processing a new batch, which creates frustrating delay.
→ Continuous batching dynamically replace completed sequence with new one at each iteration, resulting higher GPU utilization

Additionally, vLLM also optimize CUDA kernels and hardware, which result in high throughput and reduce latency.
## How to use it
vLLM can be deployed as a server that implement OpenAI API. Thus we can use an OpenAI client to generate response from the vLLM server
- As to how a server is booted up, we want a multi-GPU setup mainly for **horizontal scaling**, meaning that we want higher throughput by running multiple LLM instances
- This can be achieved through either `subprocess.Popen` or using tmux. With `subprocess.Popen` you get to programmatically control the GPUs, and the server terminates after the `main.py` scripts is done
```python
import subprocess

for gpu_id in range(8):
    subprocess.Popen([
        "python", "-m", "vllm.entrypoints.openai.api_server",
        "--model", "/path/to/model",
        "--port", str(8000 + gpu_id),
        # ... other args ...
    ], env=(**os.environ, "CUDA_VISIBLE_DEVICES": str(gpu_id)))
```
- For tmux however, tmux session persist after running the scripts, as long as it was booted up. That’s why there needs to be a `BOOT_UP_VLLM` parameter in the config file, so that we do not pile up our sessions/clash them on the endpoints
```python
if params['BOOT_UP_VLLM']:
	chat_template = params['CHAT_TEMPLATE']
	gpus = params['AVAILABLE_GPUS']
	for i, gpu in enumerate(gpus):
		os.system(f'tmux new-session -d -s vllm_{i}')
		os.system(f'tmux send-keys -t vllm_{i} "CUDA_VISIBLE_DEVICES={gpu} python3 -m vllm.entrypoints.openai.api_server   --model {model_name} --chat-template {chat_template} --port 800{i}" C-m')
		print(f"Successfully set up vllm_{i}")
```

After booting up the server, we can perform inference, given that we access the right endpoint
- That’s why we pass the server endpoint as the vLLM to different pipes in the pipeline

```python
from openai import OpenAI
client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="token-abc123", # should be vllm
)

completion = client.chat.completions.create(
    model="NousResearch/Meta-Llama-3-8B-Instruct",
    messages=[
        {"role": "user", "content": "Hello!"}
    ]
)

print(completion.choices[0].message)
```

Run vLLM manually
```sh
tmux send-keys -t vllm_0 "CUDA_VISIBLE_DEVICES=1 python3 -m vllm.entrypoints.openai.api_server --model meta-llama/Llama-3.1-8B-Instruct --chat-template chat_template/chat_template_llama.jinja --port 8000" C-m
```

```sh
CUDA_VISIBLE_DEVICES=9 python3 -m vllm.entrypoints.openai.api_server \
	--model meta-llama/Llama-3.1-8B-Instruct \
	--chat-template ../EXTRACT/chat_template/chat_template_llama.jinja \
	--port 8000 \
	--guided-decoding-backend lm-format-enforcer
```

```sh
curl -v http://localhost:8000/v1/chat/completions \
    -H "Content-Type: application/json" \
    -d '{"model": "meta-llama/Llama-3.1-8B-Instruct", "messages": [{"role": "user", "content": "Hello"}]}'
```
# Low level
## Triton
## Deepspeed


