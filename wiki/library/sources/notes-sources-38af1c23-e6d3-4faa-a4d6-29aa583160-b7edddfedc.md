# Archify: Interactive Architecture Diagram and Codebase Visualization Agent Skill

[Saved source](../../../notes/sources/38af1c23-e6d3-4faa-a4d6-29aa5831603c.md) · [Original link](<https://github.com/tt-a1i/archify>)

Research brief generated with gemini-flash-latest.

## Summary

Archify is an open-source JavaScript tool and AI agent skill that translates natural language descriptions or codebases into interactive diagrams and single-page technical explainers. It integrates with AI coding environments including Cursor, Claude Code, Codex, and DeepSeek Harness, relying on a typed JSON intermediate representation and automated pre-delivery validation. The tool produces self-contained HTML files capable of interactive path tracing, static code analysis, and story video exports.

## Main contribution

A JavaScript CLI tool and agent skill for generating interactive system diagrams, codebase visual diagnoses, and single-page technical explainers from text prompts or repository analysis.

## Why keep it

Archify eliminates the fragility of unvalidated diagram scripts and static image exports by rendering interactive, self-contained HTML artifacts directly inside developer workflows. It enforces correctness through atomic validation checks that return structured repair receipts instead of unguided model retries, while supporting features like 3D codebase dependency mapping and PR diff walkthroughs.

## Takeaways

- Utilizes a typed JSON intermediate representation (IR) subject to atomic schema, layout, and route clearance validation prior to delivery.
- Outputs completely self-contained offline HTML/SVG files supporting upstream/downstream reach tracing, route inspection, and role comparisons.
- Features built-in multi-language static analysis ('Architecture Diagnosis') for JS/TS, Python, Java, Go, Rust, C, and C++ to map circular dependencies and hotspots into 2D star maps and 3D visual models.
- Provides dedicated review mechanisms including Architecture Delta comparisons, PR walkthrough annotations, and 1080p 60fps guided story video exports.

## Evidence

- Supports 10 distinct diagram types: Architecture, Workflow, Sequence, Data Flow, Lifecycle, ERD, Class, Tree, Timeline, and Waterfall.
- Performs static code analysis across JS/TS, Python, Java, Go, Rust, C, and C++ to identify dependency cycles and complexity hotspots.
- Exports interactive self-contained HTML files, 1200x630 share cards, and 1080p 60 fps video in WebM or MP4 formats.
- Integrates across five major agent interfaces: Cursor, Codex, Claude Code, OpenCode, and GitHub Copilot, alongside a DeepSeek Harness plugin.

## Limitations

- Does not inspect live runtime environments or cloud infrastructure; visual models are strictly derived from authored facts or static dependency parsing.
- Architecture Delta explicitly avoids calculating merge safety, operational impact, or execution risk.
- Mermaid script parsing, WYSIWYG editing, and cloud-hosted collaboration are intentionally out of project scope.

## Problem

Software developers and AI agents lack deterministic, validated tools to translate codebase structures and technical flows into interactive, shareable diagrams without relying on brittle diagram syntax or static image rendering.

## Approach

Translates natural language or code structure into a typed JSON intermediate representation, runs layout and collision validation rules, provides machine-readable repair instructions on failure, and compiles the result into an offline HTML viewer.

## Added value

Provides validated, interactive single-file HTML visualizations with built-in dependency diagnostics and automated PR review flows over static syntax-based formats like Mermaid.

## Try next

- Install the skill via npx into a local agent environment such as Cursor or Claude Code and verify setup using the 'node bin/archify.mjs doctor' command.
- Execute Architecture Diagnosis against a target multi-module repository to inspect static dependency cycles and evaluate the generated 3D Atlas view.

## Open questions

- How does the automatic layout engine scale when handling deeply nested architectures or repositories with thousands of inter-module dependencies?
- What is the automated recovery success rate when LLM agents iteratively repair invalid JSON IR using the machine-readable diagnostic receipts?

## Topics

[agents](../topics/agents-8c70b25cbb.md) · [ai agents](../topics/ai-agents-e748f87506.md) · [code analysis](../topics/code-analysis-a66f278502.md) · [developer tools](../topics/developer-tools-47c213598e.md) · [diagrams as code](../topics/diagrams-as-code-3b3f68cbc2.md) · [software architecture](../topics/software-architecture-5e9136a95e.md)

## Related sources

- [GitHub - CopilotKit/canvas-with-mastra](notes-code-repositories-2025-11-01-557434c7-gith-9970378baf.md) · agents
- [GitHub - raj-maharajwala/AI\_Agent\_Chatbot\_Synapse](notes-code-repositories-2025-11-03-7a1a81b8-gith-2a288c2556.md) · agents
- [GitHub - deepnote/deepnote: Deepnote is a drop-in replacement for Jupyter with an AI-first design, s](notes-code-repositories-2025-11-04-6ceb3072-gith-9a7726c8b5.md) · agents
- [GitHub - 1Panel-dev/MaxKB: 🔥 MaxKB is an open-source platform for building enterprise-grade agents.](notes-code-repositories-2025-11-04-940f70db-gith-04eeee4684.md) · agents
- [GitHub - microsoft/agent-lightning: The absolute trainer to light up AI agents.](notes-code-repositories-2025-11-07-9584a77f-gith-d4c7bba8cc.md) · agents
- [GitHub - sagar-n/deepagents](notes-code-repositories-2025-11-07-e95a6e7e-gith-c017a2fbde.md) · agents
