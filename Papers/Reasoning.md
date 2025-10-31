# ReAct
Background
- Reasoning as Chain-of-Thought
- Action for environment interaction

ReAct
- Language models are policy models. Environment interaction is inferred from textual outputs
- **Thought as action**: Goal is to reason over prior context. Language space (for thought) is augmented into action space. In the end, both updates the context.
- Diverse thought type: decomposition, action planning, extracting observation, track progress, handle exception and adjust plan
- Flow: Dynamic flow, at any point, the next action can either be environment interaction (Search, Move) or thought. Policy is “learned” in-context (few-shot prompting)
- Notion of **though-action-observation loop**

Why it works
- Easy to design. Flexible for diverse tasks. Robust generalization. Support monitoring and control
- More importantly: solve the problem of hallucinated reasoning and low performance action policy

Follow-up work
- Adoption: libraries with “tool call/use” is basically the environment interaction, coupled with Chain-of-Thought → ReAct in disguised.
- Evolution: agentic framework, self-reflection/self-improvement, memory, multi-agent system






