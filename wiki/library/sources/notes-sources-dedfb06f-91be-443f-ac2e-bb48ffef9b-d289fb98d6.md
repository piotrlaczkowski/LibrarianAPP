# blender-anything: Agent-Assisted Metric 3D Scene Reconstruction for Blender

[Saved source](../../../notes/sources/dedfb06f-91be-443f-ac2e-bb48ffef9b5a.md) · [Original link](<https://github.com/TiElixir/blender-anything>)

Research brief generated with gemini-flash-latest.

## Summary

blender-anything is a Python-based coding agent skill and toolkit designed to reconstruct real-world metric 3D scenes in Blender from smartphone videos. By pairing visual tracking with user-provided reference measurements, robot vacuum floor plans, or LiDAR scans, it reconstructs editable scene geometry, matches camera paths, and estimates lighting while maintaining an explicit log of measured versus guessed features.

## Main contribution

A Python and Claude Code agent skill and toolset for reconstructing metric 3D scenes in Blender from smartphone video footage.

## Why keep it

It addresses the lack of structured, editable geometry in standard novel-view synthesis by generating native Blender assets (meshes, matched cameras, lighting) scaled to real units (meters). It improves transparency by tagging dimensions as measured, estimated, or guessed with associated error margins, and supports external cross-checks like LiDAR scans and robot vacuum floor plans.

## Takeaways

- Uses an iterative mark-solve-build-match-compare loop to compute camera trajectories, adjust exposure, and construct native Blender geometry.
- Derives real-world scale using minimal reference inputs, such as a single known dimension (e.g., a 60 cm floor tile), LiDAR scans, or 2D robot vacuum maps.
- Separates verified spatial data from generative approximations, explicitly labelling objects with centimeter-level confidence or marking unobserved geometry as guesses.
- Includes standalone utility scripts (e.g., frames.py, solve\_scene.py, fit\_look.py) that operate independently of an LLM agent.

## Evidence

- Evaluated on two synthetic benchmarks (night room and courtyard), solving 24 of 24 cameras with typical position errors of 0.8 cm and 1.6 cm, and focal lengths within 4–2 pixels of ground truth (true 640 px).
- Exposure matching on synthetic scenes recovered true values within 0.2 stops (night room) and 0.01 stops (courtyard).
- On a real 33-second video clip, solved 32 of 38 frames from rough initial guesses with median mark errors of 1.6 pixels and room dimensions within ~5% of a hand-tuned solve.

## Limitations

- Fails or performs poorly on organic or unstructured geometry (trees, terrain), water, crowds, mirrors, and glass walls.
- Not an automated one-click system; runs an iterative loop that can take an hour or more per complex room and often requires human intervention or render refinement.
- Only tested with Claude Code running Claude Opus 5.5; support for other agent runners remains unverified.

## Problem

3D artists and developers lack an easy way to convert casual phone videos into cleanly structured, editable, and metrically accurate 3D scenes in Blender without manual tracking or uneditable neural point clouds.

## Approach

Extracts keyframes from video, marks key visual features across frames, solves joint camera poses and geometry, cross-references external geometric constraints (known sizes, 2D floor plans, or LiDAR scans), and iteratively builds Blender geometry with fitted lighting and error labels.

## Added value

Unlike raw photogrammetry or neural radiance fields, outputs native editable Blender geometry, matches illumination and camera moves, and explicitly labels measurement uncertainty instead of silently hallucinating occluded geometry.

## Try next

- Clone the repository and run the courtyard benchmark example via Claude Code using the provided sample script and video.
- Evaluate cross-agent compatibility by executing the skill using an alternative agent platform that supports SKILL.md.

## Open questions

- How reliably can the solver converge without human correction when input videos contain high motion blur or rapid camera rotations?
- Can third-party photogrammetry exports and varying iOS LiDAR implementations integrate reliably across diverse mobile device models?

## Topics

[3d reconstruction](../topics/3d-reconstruction-4895a0766c.md) · [agent skills](../topics/agent-skills-7189cc442a.md) · [agents](../topics/agents-8c70b25cbb.md) · [blender](../topics/blender-5a80e4ba8e.md) · [camera tracking](../topics/camera-tracking-636eaab7c2.md) · [computer vision](../topics/computer-vision-c1c77e5bab.md)

## Related sources

- [Is Vibe Coding Safe? Benchmarking Vulnerability of Agent-Generated Code in Real-World Tasks](notes-research-papers-2025-12-05-72b173c9-is-vib-467a2fd82b.md) · agents, computer vision
- [AI Image Suite \| Jasper](notes-code-repositories-2025-11-01-2d387810-ai-i-3abe661704.md) · computer vision
- [GitHub - CopilotKit/canvas-with-mastra](notes-code-repositories-2025-11-01-557434c7-gith-9970378baf.md) · agents
- [GitHub - raj-maharajwala/AI\_Agent\_Chatbot\_Synapse](notes-code-repositories-2025-11-03-7a1a81b8-gith-2a288c2556.md) · agents
- [GitHub - deepnote/deepnote: Deepnote is a drop-in replacement for Jupyter with an AI-first design, s](notes-code-repositories-2025-11-04-6ceb3072-gith-9a7726c8b5.md) · agents
- [GitHub - 1Panel-dev/MaxKB: 🔥 MaxKB is an open-source platform for building enterprise-grade agents.](notes-code-repositories-2025-11-04-940f70db-gith-04eeee4684.md) · agents
