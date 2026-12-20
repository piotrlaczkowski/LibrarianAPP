---
notesapp: 2
id: "DEDFB06F-91BE-443F-AC2E-BB48FFEF9B5A"
title: "blender-anything: Agent-Assisted Metric 3D Scene Reconstruction for Blender"
url: "https://github.com/TiElixir/blender-anything"
tags: ["3d-reconstruction","camera-tracking","blender","agent-skills","computer-vision"]
category: "Code Repository"
date: "2026-12-20"
created: "2026-12-20T11:29:44Z"
modified: "2026-12-20T11:29:55Z"
summary: "blender-anything is a Python-based coding agent skill and toolkit designed to reconstruct real-world metric 3D scenes in Blender from smartphone videos. By pairing visual tracking with user-provided reference measurements, robot vacuum floor plans, or LiDAR scans, it reconstructs editable scene geometry, matches camera paths, and estimates lighting while maintaining an explicit log of measured versus guessed features."
whatIsIt: "A Python and Claude Code agent skill and toolset for reconstructing metric 3D scenes in Blender from smartphone video footage."
whyAdvantageous: "It addresses the lack of structured, editable geometry in standard novel-view synthesis by generating native Blender assets (meshes, matched cameras, lighting) scaled to real units (meters). It improves transparency by tagging dimensions as measured, estimated, or guessed with associated error margins, and supports external cross-checks like LiDAR scans and robot vacuum floor plans."
keyInsights: ["Uses an iterative mark-solve-build-match-compare loop to compute camera trajectories, adjust exposure, and construct native Blender geometry.","Derives real-world scale using minimal reference inputs, such as a single known dimension (e.g., a 60 cm floor tile), LiDAR scans, or 2D robot vacuum maps.","Separates verified spatial data from generative approximations, explicitly labelling objects with centimeter-level confidence or marking unobserved geometry as guesses.","Includes standalone utility scripts (e.g., frames.py, solve_scene.py, fit_look.py) that operate independently of an LLM agent."]
potentialApplications: "VFX set extension, matchmoving, architectural visualization from mobile video, room-scale game environment generation, and interior design planning."
impactStatement: "Demonstrates how LLM coding agents can automate tedious camera tracking and metric scene layout in Blender, though processing is iterative, time-intensive (up to an hour or more per room), and prone to failure on non-rigid or reflective environments."
annotation: null
captureStage: "enriched"
archived: false
manualTags: []
project: null
projectID: null
citations: null
researchSlot: null
researchRequest: null
isPinned: null
assessment: {"date":819458995.112676,"evidence":["Evaluated on two synthetic benchmarks (night room and courtyard), solving 24 of 24 cameras with typical position errors of 0.8 cm and 1.6 cm, and focal lengths within 4–2 pixels of ground truth (true 640 px).","Exposure matching on synthetic scenes recovered true values within 0.2 stops (night room) and 0.01 stops (courtyard).","On a real 33-second video clip, solved 32 of 38 frames from rough initial guesses with median mark errors of 1.6 pixels and room dimensions within ~5% of a hand-tuned solve."],"guide":{"addedValue":"Unlike raw photogrammetry or neural radiance fields, outputs native editable Blender geometry, matches illumination and camera moves, and explicitly labels measurement uncertainty instead of silently hallucinating occluded geometry.","method":"Extracts keyframes from video, marks key visual features across frames, solves joint camera poses and geometry, cross-references external geometric constraints (known sizes, 2D floor plans, or LiDAR scans), and iteratively builds Blender geometry with fitted lighting and error labels.","nextSteps":["Clone the repository and run the courtyard benchmark example via Claude Code using the provided sample script and video.","Evaluate cross-agent compatibility by executing the skill using an alternative agent platform that supports SKILL.md."],"openQuestions":["How reliably can the solver converge without human correction when input videos contain high motion blur or rapid camera rotations?","Can third-party photogrammetry exports and varying iOS LiDAR implementations integrate reliably across diverse mobile device models?"],"problem":"3D artists and developers lack an easy way to convert casual phone videos into cleanly structured, editable, and metrically accurate 3D scenes in Blender without manual tracking or uneditable neural point clouds."},"limitations":["Fails or performs poorly on organic or unstructured geometry (trees, terrain), water, crowds, mirrors, and glass walls.","Not an automated one-click system; runs an iterative loop that can take an hour or more per complex room and often requires human intervention or render refinement.","Only tested with Claude Code running Claude Opus 5.5; support for other agent runners remains unverified."],"model":"gemini-flash-latest"}
---

# blender-anything: Agent-Assisted Metric 3D Scene Reconstruction for Blender

<https://github.com/TiElixir/blender-anything>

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
- Includes standalone utility scripts (e.g., frames.py, solve_scene.py, fit_look.py) that operate independently of an LLM agent.

## Applications

VFX set extension, matchmoving, architectural visualization from mobile video, room-scale game environment generation, and interior design planning.

## Impact

Demonstrates how LLM coding agents can automate tedious camera tracking and metric scene layout in Blender, though processing is iterative, time-intensive (up to an hour or more per room), and prone to failure on non-rigid or reflective environments.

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

Clone the repository and run the courtyard benchmark example via Claude Code using the provided sample script and video.
Evaluate cross-agent compatibility by executing the skill using an alternative agent platform that supports SKILL.md.

## Open questions

How reliably can the solver converge without human correction when input videos contain high motion blur or rapid camera rotations?
Can third-party photogrammetry exports and varying iOS LiDAR implementations integrate reliably across diverse mobile device models?

## Content

<!-- notesapp:source -->
Repository: TiElixir/blender-anything
Description: Film a place on your phone, get it back in Blender at real size. An agent skill that measures first and labels its guesses.

Topics: 3d-reconstruction, agent-skills, blender, camera-tracking, claude-code, python

⭐ Stars: 1279
Language: Python

README:

<p align="center">
  <img src="docs/assets/hero.svg" width="100%" alt="BLENDER-ANYTHING. Film a place on your phone, get it back in Blender at real size. A small room is drawn half as a wireframe and half solid, with labels: clock, plus or minus 4 cm; floor tiles, 60 cm; box depth, guess." />
</p>

<p align="center">
  <a href="https://discord.gg/NrqmXJup49"><img src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white" alt="Join the Discord server" /></a>
  <br /><a href="https://discord.gg/NrqmXJup49"><b>Join the Discord</b></a>
</p>

<p align="center">
  <a href="https://github.com/TiElixir/blender-anything/actions/workflows/test.yml"><img src="https://github.com/TiElixir/blender-anything/actions/workflows/test.yml/badge.svg" alt="Test status" /></a>
  <a href="https://www.blender.org/download/"><img src="https://img.shields.io/badge/Blender-5-f0a33a?logo=blender&logoColor=white" alt="Blender 5" /></a>
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/Python-3.10%2B-3776ab?logo=python&logoColor=white" alt="Python 3.10 or newer" /></a>
  <a href="#quick-start"><img src="https://img.shields.io/badge/Claude_Code-plugin-d97757?logo=claude&logoColor=white" alt="Claude Code plugin" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3fb950" alt="MIT license" /></a>
</p>

<p align="center">
  <a href="#quick-start"><b>Quick start</b></a> ·
  <a href="#what-to-give-it"><b>What to give it</b></a> ·
  <a href="#how-it-works"><b>How it works</b></a> ·
  <a href="#how-well-it-works"><b>Accuracy</b></a> ·
  <a href="#documentation"><b>Docs</b></a>
</p>

**Give your coding agent a video of a real place. It works out where the camera was, measures the scene, rebuilds it in Blender, matches the light, and tells you what it measured and what it guessed.**

<p align="center">
  <img src="docs/assets/hero.gif" width="626" alt="Four square views of one camera move, playing in step. Top left: a phone pans across a room with a hanging egg chair, patterned curtains, a red wardrobe and a cuckoo clock. Top right: the same shot made in Blender. Bottom left: the scene as a white wireframe on black. Bottom right: the scene in plain grey Workbench shading." />
  <br /><sub>Four views of the same moment: the phone video, the Blender scene rebuilt from it, its wireframe, and the model in Workbench.<br />It is ordinary geometry that you can select, edit and light again. This room was made with Claude Opus 5.5 at xhigh effort.</sub>
</p>

## What you get

| | |
|---|---|
| **A solved camera** | The phone's position for each marked frame, worked out together with the walls, ground, roofs and objects. |
| **Real sizes** | Everything in metres, scaled from floor tiles, bricks or one known door height. |
| **Matched light** | The phone's changing exposure and lens glow are fitted, then colours are corrected against the footage. |
| **The same shot** | A camera in the scene follows your phone's path. |
| **The evidence** | Every object is listed as measured, estimated or guessed, with an error in centimetres where there is one. |

It is an agent skill plus ordinary Python scripts, and the scripts run on your computer. Your agent does see the frames it looks at, so its provider's privacy terms apply to them.

## Quick start

You need [Blender 5](https://www.blender.org/download/), [ffmpeg](https://ffmpeg.org/download.html) and Python 3.10 or newer.

**1. Install the plugin** in Claude Code:

```
/plugin marketplace add TiElixir/blender-anything
/plugin install blender-anything@blender-anything
```

**2. Ask:**

> Rebuild this room in Blender from D:\videos\living-room.mp4. The floor tiles are 60 cm, and floorplan.jpg is my robot vacuum's map.

Your agent installs the Python packages it needs into a `.venv` folder inside your project. Your other Python installs are left alone.

Other agents that read `SKILL.md` folders can use `skills/blender-anything` directly. Only Claude Code has been tried so far, with Claude Opus 5.5.

> [!TIP]
> No video to hand? Clone the repository and try a sample: *"Rebuild examples/courtyard/clip.mp4 in Blender. The paving slabs are 80 by 50 cm."*

## What to give it

| input | | what it is for |
|---|---|---|
| A phone video | required | Camera path, shapes, colours and light |
| One known size | recommended | Sets the scale: a tile, a brick, a door. Without it, sizes are only relative |
| A robot vacuum's floor plan | optional | A second opinion on the room's outline, wall angles and scale |
| A phone LiDAR scan | optional | Real size with nothing to measure in the video, and a check on walls and heights |
| A RealityScan or other photogrammetry model | optional | A check on the shape, or the camera solve itself with no marking |

### The robot vacuum trick

If you own a robot vacuum that maps your home, it has already drawn your floor plan. Take a screenshot of the map in its app and hand it over with the video.

The room at the top of this page was made that way. Its floor tiles set the scale, and the vacuum's map was the check:

- **Walls.** One wall looked slanted in the solve, by about 19°. The map shows the same wall at about 18°.
- **Scale.** The map is built from 5 cm squares, which gives it a scale of its own. It agreed with the tiles to within about 5%.

Treat the map as a check and not as the plan. It shows where the robot could drive, so furniture against a wall looks like wall. It also knows nothing about heights.

### With a 3D scan

Hand over a scan along with the video. A PLY export is best; OBJ and LAS work too, and Blender converts GLB, FBX and USDZ. The scan can check the solve, give a video its size, or (with RealityScan) supply the cameras. [How to](skills/blender-anything/references/scans.md).

> *"Rebuild this room from living-room.mp4. living-room.ply is a LiDAR scan of it."*

How far to trust one, measured against a survey laser scanner on public data: iPad LiDAR was 2.2 cm out on a typical wall-to-wall distance and within 5 cm for 95%. RealityScan from good stills and one known distance was 1.3 cm out in the one scene tried. Phone video is harder: on a mirrored, glossy bathroom RealityScan placed only a third of the frames. iPhone and third-party app exports are not tested yet.

## Film it well

Five minutes of care here matters more than anything later.

- **Walk, don't just turn.** Depth comes from seeing a thing from two places.
- Move slowly, and keep the lights on. Blurred frames cannot be measured.
- Overlap. Each part of the scene should stay in view for a few seconds.
- Include the floor, and something of known size.
- Finish where you started.

## How it works

```mermaid
flowchart LR
    V[Phone video] --> M[Mark]
    M --> S[Solve]
    K[Known size] --> S
    R[Vacuum floor plan] -. checks .-> S
    N[3D scan] -. checks or sizes .-> S
    S --> B[Build]
    B --> L[Match light]
    L --> C[Compare]
    C -. fix and repeat .-> B
```

1. **Look.** Pull frames, find out when it was filmed and what lights it.
2. **Mark.** Note where corners, screws and tile joints appear in each frame.
3. **Solve.** Find the cameras and surfaces that explain all the marks at once. Check them against the floor plan, if there is one.
4. **Build.** A Python script makes the scene from those measurements.
5. **Match.** Fit exposure and glow, then correct colours.
6. **Compare.** Put renders beside frames, fix what differs, repeat.

<details>
<summary><b>The scripts</b>, which also work without an agent</summary>

To run them yourself, [set up Python](CONTRIBUTING.md#set-up) first.

| script | what it does |
|---|---|
| `frames.py` | extract frames, contact sheets, pixel grids for marking |
| `solve_scene.py` | cameras, surfaces and points, with standard errors |
| `measure.py` | turn a pixel into a position; find the sun from a shadow |
| `flatten.py` | look straight at any floor or wall |
| `scan.py` | clean a 3D scan, find its walls, compare it with the solve |
| `realityscan.py` | run RealityScan on the frames without its window |
| `blender/convert_scan.py` | GLB, FBX, USDZ or STL to PLY |
| `fit_look.py` | the phone's exposure and lens glow |
| `compare.py` | side-by-side sheets and colour ratios |
| `blender/kit.py` | build surfaces, objects, cloth, cushions, fur, light, cameras |
| `blender/render_views.py` | render from the solved cameras |
| `blender/snapshot.py` | see what someone changed in a .blend before replacing it |

</details>

## How well it works

<img src="docs/assets/examples.jpg" alt="Six pairs of pictures, each with the original film frame on the left and the rebuilt Blender render on the right: three of a room lit by an LED strip and three of a sunny courtyard. Walls, furniture, shadows and the glow of the lamp line up." width="900" />

<sub>The two sample scenes, film frame on the left and rebuilt scene on the right. They are made up, so their true dimensions are known and every error below is a real measurement.</sub>

| | night room | courtyard |
|---|---|---|
| cameras solved | 24 of 24 | 24 of 24 |
| typical position error | 0.8 cm | 1.6 cm |
| focal length | 636 px, true 640 | 642 px, true 640 |
| exposure, against the true value | within 0.2 stops | within 0.01 stops |

These are clean test films where a script places the marks, with human-sized slips added. Real footage has blur and clutter. On the real 33-second clip at the top of this page, 32 of 38 frames solved from rough guesses, with marks 1.6 px off at the median. Room sizes came out within about 5% of a careful hand-tuned solve of the same clip.

**Works well:** rooms, shops, facades, streets, courtyards, furniture, boxy objects.

**Works badly:** trees, terrain, water, crowds, mirrors and glass walls. Use photogrammetry or Gaussian splatting for those.

**Stays approximate:** cloth folds, small clutter and patterns are made to resemble the original, not copied. Anything the video never shows is a guess, and is labelled as one.

The room at the top also went through several rounds of corrections by hand, and its frame-by-frame path was refined for the demo by aligning renders to the video.

> [!NOTE]
> It is not one-click. The agent marks points, reads error reports and goes round several times. A detailed room can take an hour or more.

## Documentation

- [The workflow](skills/blender-anything/SKILL.md), as your agent reads it
- [scene.json](skills/blender-anything/references/scene-config.md): the solver's input, and how to mark points well
- [Light, materials and soft things](skills/blender-anything/references/light-and-materials.md): what reads as real and what does not
- [3D scans](skills/blender-anything/references/scans.md): phone LiDAR and RealityScan, and how far to trust them

## Please film kindly

A video of a home shows how someone lives. Film places you are allowed to film, and ask before sharing a model of someone else's. The skill tells your agent to leave people out and to replace readable screens, letters and number plates.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). New kinds of test scene are especially welcome.

## Thanks

The shape of this project, an agent that looks inside something, shows its evidence and then rebuilds it, is inspired by [REA: Reverse Engineer Anything](https://github.com/morluto/rea). No code is shared, and the projects are not affiliated. This project is also not affiliated with or endorsed by the Blender Foundation.

## License

[MIT](LICENSE)