# No-Human in the Loop: Agentic Evaluation at Scale for Recommendation

[Saved source](../../../notes/research-papers/2025-11-10-A8AFAB7E-no-human-in-the-loop-agentic-evaluation-at-scale-f.md) · [Original link](<https://arxiv.org/abs/2511.03051>)

## Summary

The paper shows how LLMs can judge product recommendations at scale without humans while staying reliable. It introduces ScalingEval, a multi agent setup that audits pairs, flags issues, and writes reports. Agents check complement patterns and tag problems like wrong size or too similar for each pair. Many different models judge the same pairs, and a majority vote creates ground truth labels. This reduces bias from any single model and shows where they disagree. They tested 36 models on 1,745 pairs across common retail categories. Gemini-1.5-Pro led overall, GPT-4o had the best speed cost mix, and Claude-3.5-Sonnet had the highest confidence near 99%. GPT-OSS-20B led the open source group. Electronics and Sports showed strong agreement, while Clothing and Food were harder. The system outputs counts, issues, conf

## Topics

[agents](../topics/agents-8c70b25cbb.md) · [ai ml](../topics/ai-ml-8a42b11325.md) · [framework](../topics/framework-06a61df042.md) · [language models](../topics/language-models-442e56863b.md)

## Related sources

- [GitHub - GibsonAI/Memori: Open-Source Memory Engine for LLMs, AI Agents &amp;amp; Multi-Agent Systems](notes-code-repositories-2025-11-24-05c16c8a-gith-b0a43d24cb.md) · agents, ai ml, framework, language models
- [GitHub - mozilla-ai/any-llm: Communicate with an LLM provider using a single interface](notes-code-repositories-2025-11-08-68c4a4be-gith-6a12f4cfc3.md) · ai ml, framework, language models
- [GitHub - google/adk-go: An open-source, code-first Go toolkit for building, evaluating, and deployin](notes-code-repositories-2025-11-11-b1d6eed4-gith-61f54d92b4.md) · agents, ai ml, framework
- [GitHub - infiniflow/ragflow: RAGFlow is a leading open-source Retrieval-Augmented Generation (RAG) e](notes-code-repositories-2025-11-19-4bdbc935-gith-a88a29d2fe.md) · agents, ai ml, language models
- [GitHub - getnao/nao: 👾 nao is an open source analytics agent. (1) Create context with nao-core cli,](notes-code-repositories-2026-02-10-f823f5cd-gith-08a3b0b9aa.md) · agents, ai ml, framework
- [GitHub - sickn33/antigravity-awesome-skills: The Ultimate Collection of 800+ Agentic Skills for Clau](notes-code-repositories-2026-02-17-065f330f-gith-f14d659ebb.md) · agents, ai ml, framework
