# Original paper
Context
- Task description: language modeling
- Transformer architecture
- Autoregressive self-supervised pre-training
- Downstream conditional text generation
Finetuning
- Full finetuning
- Parameter efficient fine tuning
- Adapter PEFT
- Prefix fine tuning

LoRA
- Freeze full rank matrix $W_{0}\in \mathbb{R}^{d\times k}$
- Create trainable parameter (initially 0) $\Delta W\in\mathbb{R}^{d\times k}$ → finetune $W_{0}+\Delta W$ means only changing $\Delta W$
- Low rank decomposition matrix $\Delta W=BA$ where $B\in\mathbb{R}^{d\times r},A\in\mathbb{R}^{r\times k},r\ll \min(d,k)$
- Forward pass is done as $(W_{0}+\Delta W)x=W_{0}x+B(Ax)$, so $BA$ is never actually computed and stored
- Backward pass store gradient on B and A separately → reduce compute and space complexity $O(r(d+k))$ 
$$r\ll \min(d,k)\iff(d-r)(k-r)\gg 0\iff dr+kr\ll dk+r^2\approx dk$$
- $\Delta W$ is scaled by $\displaystyle\frac{\alpha}{r}$. Tuning $\alpha$ has the same effect as tuning learning rate → leave constant after first setting. QLoRA paper suggest setting $\alpha=2r$
- On inference add $BA$ to $W_{0}$. If adapted for another task, subtract $BA$ from $W$ and add in a different $B'A'$
- Transformer LoRA: can choose to apply LoRA wherever there is matrices. In Transformer, there is QKVO in self-attention modules and MLP modules
- Which weight matrices should be adapted: Among QKVO, adapting only 1 types with r = 8 is equivalent to 2 types with r = 4, and 4 types with r = 2. Adapting all 4 types shows better performance
- Optimal rank for LoRA: performs competently with small r, suggesting $\Delta W$ have very low intrinsic rank #wtf. By measuring the Grassman distance between the right singular subspace (or the input space) from the SVD of $\Delta W$ on different rank, it shows that **top singular (intrinsic) directions overlap significantly more**, suggesting that the **“important” effect most likely reside in only a few top directions**. Other directions likely contains noise more than useful information.
- Relationship between $W$ and $\Delta W$: LoRA potentially amplifies important features for specific downstream task that were learned but not emphasized during pretraining

# QLoRA
Configuration recommendation
