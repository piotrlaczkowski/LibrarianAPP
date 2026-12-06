# Archify: Interactive Architecture Diagram and Codebase Visualization Agent Skill

[Saved source](../../../notes/sources/38af1c23-e6d3-4faa-a4d6-29aa5831603c.md) · [Original link](<https://github.com/tt-a1i/archify>)

Research brief generated with gemini-flash-latest.

## Summary

Archify is an open-source JavaScript tool and AI agent skill that translates natural language prompts or codebases into interactive diagrams and single-page summaries. It compiles visual assets into self-contained HTML files and integrates directly with coding environments like Claude Code, Cursor, and Codex CLI to support repository mapping and PR walkthroughs.

## Main contribution

A JavaScript agent skill and visualization tool for generating interactive diagrams, codebase architecture maps, and pull request walkthroughs as self-contained HTML files.

## Why keep it

Archify replaces manual drafting and external hosted diagramming tools by generating portable HTML files that function offline with embedded interactive path exploration. It allows developers to inspect, modify, and document complex architectures directly within existing AI coding agent workflows via conversational prompts.

## Takeaways

- Compiles diagrams and architectural overviews into dependency-free, self-contained HTML artifacts that preserve interactive node cards and route tracing without requiring an external viewer installation.
- Integrates into agent environments including Claude Code, Cursor, Codex CLI, OpenCode, and DeepSeek Harness via the skills ecosystem.
- Provides automated code analysis features, including an architecture diagnosis mode, companion PR walkthroughs ('archify-pr'), and export pipelines for 1080p video and 1200x630 share cards.
- Intentionally leaves automated Mermaid translation, hosted cloud diagram sharing, and WYSIWYG drag-and-drop editing out of scope in favor of programmatic schema and prompt-driven rendering.

## Evidence

- Supports 10 diagram types, one-page visual summaries across 4 styles, and exports including 1200x630 PNG route share cards and 1080p video walkthroughs.
- Packages as an agent skill installable via npx skills package manager across targets including Cursor, Claude Code, Codex, and OpenCode.
- Reported over 104,000 GitHub stars and 130,000+ installs on skills.sh as of stable release v3.3.4.

## Limitations

- Mermaid parsing, hosted sharing infrastructure, and WYSIWYG canvas editing are intentionally unsupported.
- Reach and route diagrams reflect authored or statically identified code relationships rather than verified dynamic runtime impacts.
- Sandboxed web implementations (such as Claude.ai project skills) depend on environment-specific Node.js runtime access to function.

## Problem

Software engineers and technical planners lack lightweight, automated ways to turn codebase structures or plans into interactive, shareable diagrams without manual drawing or reliance on SaaS visual tooling.

## Approach

AI agents invoke the Archify skill to parse text or repository structures, applying schema-based layout rules to compile self-contained interactive HTML documents that support URL-hash-based routing and node inspection.

## Added value

Delivers self-contained, offline-operable HTML diagrams directly from AI agent interactions, eliminating external diagram platform dependencies.

## Try next

- Suggested: Install the skill via 'npx -y skills@latest add https://archify.si --skill archify --agent cursor' to evaluate local prompt generation.
- Suggested: Execute the repository architecture command on a sample project to measure the accuracy of node clustering and dependency boundaries.

## Open questions

- How reliably does the agent skill detect deep implicit architectural boundaries versus explicit directory/import hierarchies in polyglot codebases?
- What is the maximum graph density and node threshold before the single-file HTML viewer experiences canvas performance degradation?

## Topics

[agents](../topics/agents-8c70b25cbb.md) · [ai agent skills](../topics/ai-agent-skills-13c307a84e.md) · [code analysis](../topics/code-analysis-a66f278502.md) · [developer tools](../topics/developer-tools-47c213598e.md) · [diagrams as code](../topics/diagrams-as-code-3b3f68cbc2.md) · [software architecture](../topics/software-architecture-5e9136a95e.md)

## Related sources

- [GitHub - CopilotKit/canvas-with-mastra](notes-code-repositories-2025-11-01-557434c7-gith-9970378baf.md) · agents
- [GitHub - raj-maharajwala/AI\_Agent\_Chatbot\_Synapse](notes-code-repositories-2025-11-03-7a1a81b8-gith-2a288c2556.md) · agents
- [GitHub - deepnote/deepnote: Deepnote is a drop-in replacement for Jupyter with an AI-first design, s](notes-code-repositories-2025-11-04-6ceb3072-gith-9a7726c8b5.md) · agents
- [GitHub - 1Panel-dev/MaxKB: 🔥 MaxKB is an open-source platform for building enterprise-grade agents.](notes-code-repositories-2025-11-04-940f70db-gith-04eeee4684.md) · agents
- [GitHub - microsoft/agent-lightning: The absolute trainer to light up AI agents.](notes-code-repositories-2025-11-07-9584a77f-gith-d4c7bba8cc.md) · agents
- [GitHub - sagar-n/deepagents](notes-code-repositories-2025-11-07-e95a6e7e-gith-c017a2fbde.md) · agents
