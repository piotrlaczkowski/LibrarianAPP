# Physics of Language Models: Part 1, Learning Hierarchical Language Structures

[Saved source](../../../notes/research-papers/2026-07-24-CE49C46F-physics-of-language-models-part-1-learning-hierarc.md) · [Original link](<https://arxiv.org/abs/2305.13673>)

## Summary

Transformer-based language models are effective but complex, and understanding their inner workings and reasoning mechanisms is a significant challenge. Previous research has primarily explored how these models handle simple tasks like name copying or selection, and we extend this by investigating how these models perform recursive language structure reasoning defined by context-free grammars (CFGs). We introduce a family of synthetic CFGs that produce hierarchical rules, capable of generating lengthy sentences (e.g., hundreds of tokens) that are locally ambiguous and require dynamic programming to parse. Despite this complexity, we demonstrate that generative models like GPT can accurately learn and reason over CFG-defined hierarchies and generate sentences based on it. We explore the model's internals, revealing that its hidden states precisely capture the structure of CFGs, and its attention patterns resemble the information passing in a dynamic programming algorithm. This paper also presents several corollaries, including showing why absolute positional embeddings is inferior to relative and rotary embeddings; uniform attention alone is surprisingly effective (motivating our follow-up work on Canon layers); encoder-only models (e.g., BERT, DeBERTa) struggle with deep structure reasoning on CFGs compared to autoregressive models (e.g., GPT); and injecting structural or syntactic noise into pretraining data markedly improves robustness to corrupted language prompts.

## Topics

[ai ml](../topics/ai-ml-8a42b11325.md) · [framework](../topics/framework-06a61df042.md) · [language models](../topics/language-models-442e56863b.md) · [reasoning](../topics/reasoning-0c4d01e81b.md) · [transformers](../topics/transformers-ad9b0702bc.md)

## Related sources

- [GitHub - mozilla-ai/any-llm: Communicate with an LLM provider using a single interface](notes-code-repositories-2025-11-08-68c4a4be-gith-6a12f4cfc3.md) · ai ml, framework, language models
- [GitHub - GibsonAI/Memori: Open-Source Memory Engine for LLMs, AI Agents &amp;amp; Multi-Agent Systems](notes-code-repositories-2025-11-24-05c16c8a-gith-b0a43d24cb.md) · ai ml, framework, language models
- [Verbalized Sampling: How to Mitigate Mode Collapse and Unlock LLM Diversity](notes-research-papers-2025-11-08-8204a8d7-verbal-c22e4b8783.md) · ai ml, framework, language models
- [From Five Dimensions to Many: Large Language Models as Precise and Interpretable Psychological Profi](notes-research-papers-2025-11-08-d3f9f071-from-f-a8cd0940d5.md) · ai ml, framework, language models
- [No-Human in the Loop: Agentic Evaluation at Scale for Recommendation](notes-research-papers-2025-11-10-a8afab7e-no-hum-36fe296f98.md) · ai ml, framework, language models
- [LLMs for LLMs: A Structured Prompting Methodology for Long Legal Documents](notes-research-papers-2026-06-03-49122a2f-llms-f-7e87e23041.md) · ai ml, framework, language models
