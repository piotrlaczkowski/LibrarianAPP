# Massive Supervised Fine-tuning Experiments Reveal How Data, Layer, and Training Factors Shape LLM Alignment Quality

[Saved source](../../../notes/research-papers/2026-05-02-C2C0BE51-massive-supervised-fine-tuning-experiments-reveal-.md) · [Original link](<https://arxiv.org/abs/2506.14681v2>)

## Summary

Supervised fine-tuning (SFT) is a critical step in aligning large language models (LLMs) with human instructions and values, yet many aspects of SFT remain poorly understood. We trained a wide range of base models on a variety of datasets including code generation, mathematical reasoning, and general-domain tasks, resulting in 1,000+ SFT models under controlled conditions. We then identified the dataset properties that matter most and examined the layer-wise modifications introduced by SFT. Our findings reveal that some training-task synergies persist across all models while others vary substantially, emphasizing the importance of model-specific strategies. Moreover, we demonstrate that perplexity consistently predicts SFT effectiveness, often surpassing superficial similarity between the training data and the benchmark, and that mid-layer weight changes correlate most strongly with performance gains. We release these 1,000+ SFT models and benchmark results to accelerate further research. All resources are available at https://github.com/llm-jp/massive-sft.

## Topics

[fine tuning](../topics/fine-tuning-e9d7ac6584.md) · [language models](../topics/language-models-442e56863b.md) · [reasoning](../topics/reasoning-0c4d01e81b.md)

## Related sources

- [Towards Mechanistically Understanding Why Memorized Knowledge Fails to Generalize in Large Language Model Finetuning](notes-research-papers-2026-07-24-36009905-toward-1565501e9e.md) · fine tuning, language models, reasoning
- [Glyph: Scaling Context Windows via Visual-Text Compression](notes-articles-2025-11-01-c4c9c8ab-glyph-scaling-b23dbca430.md) · language models, reasoning
- [Solving a Million-Step LLM Task with Zero Errors](notes-research-papers-2025-11-21-5d2adf6e-solvin-801c3e91fb.md) · language models, reasoning
- [VibeThinker-3B: Exploring the Frontier of Verifiable Reasoning in Small Language Models](notes-research-papers-2026-06-18-45058221-vibeth-f0246fa9b8.md) · language models, reasoning
- [Physics of Language Models: Part 1, Learning Hierarchical Language Structures](notes-research-papers-2026-07-24-ce49c46f-physic-450210c4a2.md) · language models, reasoning
- [How to Deploy an SLM on Cloud Run and Scale to Zero](notes-articles-2025-10-31-eaa149ad-how-to-deploy-684f7e669d.md) · language models
