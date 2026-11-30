# System One models Are Not Better Rerankers

[Saved source](../../../notes/research-papers/2026-11-01-B35DCA1A-system-one-models-are-not-better-rerankers.md) · [Original link](<https://arxiv.org/abs/2610.32318>)

## Summary

System One models, or decision models, answer a question about an input with a calibrated probability instead of generated text. Within weeks of the first release, in September 2026, they were used as rerankers. We test whether the decision fine-tuning behind them makes a better reranker than plain reranker fine-tuning of the same model. For six Qwen backbones from 0.6B to 27B parameters and ten TREC DL and BEIR collections, we compare the untuned model, asked zero-shot, with its decision fine-tunes and its reranker fine-tunes, two of which we train ourselves. In our work, we draw the conclusion that decision fine-tuning never makes the better reranker. From 0.6B to 9B, reranker fine-tuning wins on every backbone by 5 to 29 points nDCG@10, also on zero-shot collections, and at 27B the two tie. Up to 9B, decision fine-tuning adds nothing over simply asking the untuned model. Moreover, we find that the calibration advantage of decision models depends on the question. Asked whether a passage answers the query, they are better calibrated than the published reranker fine-tunes from 4B on. Asked a slightly different question from prior work, they lose this advantage. Lastly, calibration does not make up for a worse ranking: up to 9B, a reranker fine-tune keeps the better passages at a fixed threshold. If you need a reranker, fine-tune a reranker.

## Topics

[fine tuning](../topics/fine-tuning-e9d7ac6584.md)

## Related sources

- [GitHub - Liquid4All/leap-finetune: A minimal fine-tuning repo for LFM2, fully built on Open Source.](notes-code-repositories-2026-04-27-d2a85f83-gith-1d6f540b3f.md) · fine tuning
- [Massive Supervised Fine-tuning Experiments Reveal How Data, Layer, and Training Factors Shape LLM Alignment Quality](notes-research-papers-2026-05-02-c2c0be51-massiv-1c614885dc.md) · fine tuning
- [Towards Mechanistically Understanding Why Memorized Knowledge Fails to Generalize in Large Language Model Finetuning](notes-research-papers-2026-07-24-36009905-toward-1565501e9e.md) · fine tuning
