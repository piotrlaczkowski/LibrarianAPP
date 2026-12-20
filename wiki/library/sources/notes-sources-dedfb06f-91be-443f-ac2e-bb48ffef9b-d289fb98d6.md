# blender-anything: Agent-Assisted Metric 3D Scene Reconstruction for Blender

[Saved source](../../../notes/sources/dedfb06f-91be-443f-ac2e-bb48ffef9b5a.md) · [Original link](<https://github.com/TiElixir/blender-anything>)

Research brief generated with gemini-flash-latest.

## Summary

blender-anything is an agent skill and Python toolkit that reconstructs metric 3D Blender scenes from standard smartphone videos. It works iteratively by having an AI coding agent mark feature points, calculate camera poses, match exposure and lighting, and explicitly label reconstructed dimensions as measured, estimated, or guessed.

## Main contribution

A Python-based agent skill and script toolkit for reconstructing editable, real-world metric 3D scenes in Blender from smartphone video.

## Why keep it

Unlike unscaled photogrammetry point clouds or opaque neural radiance fields, blender-anything generates native, editable Blender geometry scaled in meters using visual cues, tile dimensions, or robot vacuum maps. It automates lighting and exposure matching while explicitly flagging measurement uncertainties and distinguishing confirmed geometry from speculative guesses.

## Takeaways

- Operates via an iterative solve-and-critique loop where an AI agent extracts frames, tracks points, executes optimization scripts, and refines models against rendered comparisons.
- Integrates multimodal geometric priors, allowing phone LiDAR scans or robot vacuum floor plans to calibrate scale and verify wall angles.
- Maintains an explicit audit trail of spatial confidence, categorizing every generated object as measured, estimated, or guessed with metric error margins.
- Produces standard, editable Blender geometry, materials, and camera paths rather than static dense point meshes.

## Evidence

- On synthetic benchmark footage with simulated human error, solved 24 of 24 camera poses with a 0.8 cm position error in a night room and 1.6 cm error in an outdoor courtyard.
- On a real 33-second smartphone clip, 32 of 38 frames solved from initial guesses with a median marking error of 1.6 pixels, matching room dimensions from a hand-tuned solve within roughly 5%.
- A robot vacuum 2D floor map scale aligned with measured floor tiles within approximately 5%.

## Limitations

- Reconstruction is not real-time or one-click; an agent can take an hour or more cycling through marking, error logs, and re-renders for a detailed room.
- The showcase demonstration room required multiple rounds of manual corrections and hand-refined camera path alignment.
- Performance degrades severely on specular, transparent, or non-rigid surfaces like mirrors, glass walls, water, foliage, and crowds.
- Tested and verified only with Claude Code running Claude Opus 5.5; alternate agent harnesses and third-party phone LiDAR exports remain untested.

## Problem

3D animators and developers face complex, labor-intensive workflows when attempting to convert standard smartphone video into metric-accurate, editable 3D scenes.

## Approach

An AI coding agent coordinates Python utility scripts to extract frames, solve multi-view camera poses and planes against reference sizes (or vacuum maps), fit camera exposure and lens glow, and iteratively reduce visual discrepancies between rendered views and original video frames.

## Added value

Converts consumer handheld video directly into native, editable Blender assets with explicit tracking of metric uncertainty, rather than generating fixed, uneditable point clouds or NeRF volumes.

## Try next

- Install the plugin in Claude Code and test on a simple indoor video containing a known reference object to evaluate solver convergence.
- Evaluate cross-compatibility with alternative LLM agent frameworks using the standalone skills and Python script interfaces.

## Open questions

- Can the iterative agent loop converge reliably on cluttered real-world environments without requiring manual user corrections?
- How accurately can the solver maintain metric scale when relying solely on visual cues without secondary vacuum maps or LiDAR scans?

## Topics

[3d reconstruction](../topics/3d-reconstruction-4895a0766c.md) · [agents](../topics/agents-8c70b25cbb.md) · [ai agent skills](../topics/ai-agent-skills-13c307a84e.md) · [blender](../topics/blender-5a80e4ba8e.md) · [camera tracking](../topics/camera-tracking-636eaab7c2.md) · [photogrammetry](../topics/photogrammetry-a6f939d6e9.md)

## Related sources

- [GitHub - CopilotKit/canvas-with-mastra](notes-code-repositories-2025-11-01-557434c7-gith-9970378baf.md) · agents
- [GitHub - raj-maharajwala/AI\_Agent\_Chatbot\_Synapse](notes-code-repositories-2025-11-03-7a1a81b8-gith-2a288c2556.md) · agents
- [GitHub - deepnote/deepnote: Deepnote is a drop-in replacement for Jupyter with an AI-first design, s](notes-code-repositories-2025-11-04-6ceb3072-gith-9a7726c8b5.md) · agents
- [GitHub - 1Panel-dev/MaxKB: 🔥 MaxKB is an open-source platform for building enterprise-grade agents.](notes-code-repositories-2025-11-04-940f70db-gith-04eeee4684.md) · agents
- [GitHub - microsoft/agent-lightning: The absolute trainer to light up AI agents.](notes-code-repositories-2025-11-07-9584a77f-gith-d4c7bba8cc.md) · agents
- [GitHub - sagar-n/deepagents](notes-code-repositories-2025-11-07-e95a6e7e-gith-c017a2fbde.md) · agents
