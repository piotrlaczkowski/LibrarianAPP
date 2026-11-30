# Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?

[Saved source](../../../notes/research-papers/2026-02-23-52FBBB43-evaluating-agentsmd-are-repository-level-context-f.md) · [Original link](<https://arxiv.org/abs/2602.11988>)

## Summary

A widespread practice in software development is to tailor coding agents to repositories using context files, such as AGENTS.md, by either manually or automatically generating them. Although this practice is strongly encouraged by agent developers, there is currently no rigorous investigation into whether such context files are actually effective for real-world tasks. In this work, we study this question and evaluate coding agents&amp;#39; task completion performance in two complementary settings: established SWE-bench tasks from popular repositories, with LLM-generated context files following agent-developer recommendations, and a novel collection of issues from repositories containing developer-committed context files. Across multiple coding agents and LLMs, we find that context files tend to reduce task success rates compared to providing no repository context, while also increasing inference cost by over 20%. Behaviorally, both LLM-generated and developer-provided context files encourage broader exploration (e.g., more thorough testing and file traversal), and coding agents tend to respect their instructions. Ultimately, we conclude that unnecessary requirements from context files make tasks harder, and human-written context files should describe only minimal requirements.

## Topics

[agents](../topics/agents-8c70b25cbb.md)

## Related sources

- [GitHub - CopilotKit/canvas-with-mastra](notes-code-repositories-2025-11-01-557434c7-gith-9970378baf.md) · agents
- [GitHub - raj-maharajwala/AI\_Agent\_Chatbot\_Synapse](notes-code-repositories-2025-11-03-7a1a81b8-gith-2a288c2556.md) · agents
- [GitHub - deepnote/deepnote: Deepnote is a drop-in replacement for Jupyter with an AI-first design, s](notes-code-repositories-2025-11-04-6ceb3072-gith-9a7726c8b5.md) · agents
- [GitHub - 1Panel-dev/MaxKB: 🔥 MaxKB is an open-source platform for building enterprise-grade agents.](notes-code-repositories-2025-11-04-940f70db-gith-04eeee4684.md) · agents
- [GitHub - microsoft/agent-lightning: The absolute trainer to light up AI agents.](notes-code-repositories-2025-11-07-9584a77f-gith-d4c7bba8cc.md) · agents
- [GitHub - sagar-n/deepagents](notes-code-repositories-2025-11-07-e95a6e7e-gith-c017a2fbde.md) · agents
