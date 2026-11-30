# Towards Mechanistically Understanding Why Memorized Knowledge Fails to Generalize in Large Language Model Finetuning

[Saved source](../../../notes/research-papers/2026-07-24-36009905-towards-mechanistically-understanding-why-memorize.md) · [Original link](<https://arxiv.org/abs/2607.08393>)

## Summary

Fine-tuning LLMs to inject new knowledge faces a critical challenge: LLMs can quickly memorize new facts, yet fail to use them for downstream reasoning tasks. We formalize this failure as the \\textit{\\textbf{Knowing--Using Gap}}, characterized by an accuracy gap and a temporal lag between memorization and generalization. To understand this phenomenon, we fine-tune LLMs with unseen knowledge and monitor the spatial permeation dynamics of the knowledge internally using a novel intervention technique called self-patching. Self-patching identifies activation locations where relocating representations substantially improves failed generalization cases. These results are consistent with a knowledge-circuit misalignment hypothesis: memorized representations can exist internally but may not be routed to computation-effective layers. To demonstrate the practicality of this diagnostic finding, we design a simple heuristic strategy which recovers 58--75\\% of the oracle headroom in generalization failure. Experiments are done cross-domain for the robustness of this finding.

## Topics

[fine tuning](../topics/fine-tuning-e9d7ac6584.md) · [language models](../topics/language-models-442e56863b.md) · [reasoning](../topics/reasoning-0c4d01e81b.md)

## Related sources

- [Massive Supervised Fine-tuning Experiments Reveal How Data, Layer, and Training Factors Shape LLM Alignment Quality](notes-research-papers-2026-05-02-c2c0be51-massiv-1c614885dc.md) · fine tuning, language models, reasoning
- [Glyph: Scaling Context Windows via Visual-Text Compression](notes-articles-2025-11-01-c4c9c8ab-glyph-scaling-b23dbca430.md) · language models, reasoning
- [Solving a Million-Step LLM Task with Zero Errors](notes-research-papers-2025-11-21-5d2adf6e-solvin-801c3e91fb.md) · language models, reasoning
- [VibeThinker-3B: Exploring the Frontier of Verifiable Reasoning in Small Language Models](notes-research-papers-2026-06-18-45058221-vibeth-f0246fa9b8.md) · language models, reasoning
- [Physics of Language Models: Part 1, Learning Hierarchical Language Structures](notes-research-papers-2026-07-24-ce49c46f-physic-450210c4a2.md) · language models, reasoning
- [How to Deploy an SLM on Cloud Run and Scale to Zero](notes-articles-2025-10-31-eaa149ad-how-to-deploy-684f7e669d.md) · language models
