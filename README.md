# Madtricks | 2D Action Platformer

A Matrix-inspired 2D action platformer developed in C++ using SFML, with a component-based game architecture, real-time collision handling, combat mechanics and an integrated Dear ImGui level editor.

`C++20` · `SFML` · `Dear ImGui` · `OpenGL` · `Make` · `Git`

**Memorial University of Newfoundland · COMP 4300 (Game Programming) · December 2023 · Four-person team project**

## Gameplay demonstrations

[Watch the original game trailer](https://www.youtube.com/watch?v=uxyY3slVz1I) · [Final project presentation](https://www.youtube.com/watch?v=gv8F2ma3BDQ) · [Development demo](https://www.youtube.com/watch?v=PO31i5wJRQc)

| Feature | Original trailer |
| --- | --- |
| Overworld level selection | [0:11](https://www.youtube.com/watch?v=uxyY3slVz1I&t=11s) |
| Tutorial controls | [0:17](https://www.youtube.com/watch?v=uxyY3slVz1I&t=17s) |
| Combat and impact effects | [0:22](https://www.youtube.com/watch?v=uxyY3slVz1I&t=22s) |
| Custom level editor | [0:29](https://www.youtube.com/watch?v=uxyY3slVz1I&t=29s) |
| Inventory and shop | [0:40](https://www.youtube.com/watch?v=uxyY3slVz1I&t=40s) |
| Platforming and layered backgrounds | [0:47](https://www.youtube.com/watch?v=uxyY3slVz1I&t=47s) |
| Level geometry | [0:50](https://www.youtube.com/watch?v=uxyY3slVz1I&t=50s) |
| Game-over screen | [0:55](https://www.youtube.com/watch?v=uxyY3slVz1I&t=55s) |

## Full presentation — engineering walkthrough

The original 29-minute presentation shows gameplay and the developer tools in action. The following timestamps correspond to verified frames from the presentation.

| Feature | Video timestamp |
| --- | --- |
| Main menu | [2:55](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=175s) |
| Overworld level selection | [3:15](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=195s) |
| Options and control scheme | [3:40](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=220s) |
| Editor level selection | [6:05](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=365s) |
| Editor properties panel | [5:00](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=300s) |
| Editor asset palette | [5:10](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=310s) |
| Vertical platform layout | [0:05](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=5s) |
| Stairs and level traversal | [0:35](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=35s) |
| Visible debug bounding boxes | [8:00](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=480s) |
| In-game debug panel | [9:00](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=540s) |
| Upper platform traversal | [12:40](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=760s) |
| Layered city environment | [14:30](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=870s) |
| Staircase and platform geometry | [21:30](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=1290s) |
| Editor asset selection | [23:10](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=1390s) |
| Editor settings panel | [24:10](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=1450s) |
| Game-over screen | [1:40](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=100s) |

## Project overview

Players navigate a dystopian world, fight enemies, collect power-ups and unlock new levels. The project combines a custom gameplay framework with developer-facing editing tools to support interactive level design and game progression.

The engineering objective was to build a complete game around a reusable, component-based framework rather than relying on a prebuilt game engine such as Unity or Unreal.

## Technical highlights

| Area | Implementation |
| --- | --- |
| Game architecture | Entity manager, typed components, scene management, input actions and an asset manager |
| Physics | Axis-aligned bounding-box overlap, gravity, acceleration, moving platforms and collision handling |
| Graphics | Sprite animation, layered backgrounds, camera movement and visual feedback for gameplay states |
| Enemy behavior | Patrol and combat behavior, line-of-sight intersection checks and enemy projectiles |
| Gameplay | Double jump, dash, multiple weapons, health, invincibility frames, ammunition and status effects |
| Level editor | Dear ImGui asset selection, grid-based placement, draggable entities and editable properties |
| Game state | Level files, overworld progression and file-based save/load functionality |
| User interface | HUD, inventory, shop, tutorial, options and game-over scenes |

## Engineering architecture

The framework separates core responsibilities into dedicated modules. The gameplay and editing scenes share reusable entity, asset and physics utilities.

```mermaid
flowchart TD
    A[Game engine and event loop] --> B[Scene management]
    A --> C[Asset manager]
    B --> D[Gameplay and overworld]
    B --> E[Level editor]
    B --> F[Menus and tutorial]
    D --> G[Entity manager and components]
    E --> G
    D --> H[Physics and collision utilities]
    E --> H
    D --> I[SFML rendering and audio]
    E --> J[Dear ImGui interface]
```

*Conceptual architecture based on the original project modules.*

For implementation details, see the [engineering notes](docs/ENGINEERING.md).

## Team and attribution

Developed collaboratively by **Mashrur Rashid**, Tozamel Hossin Tamal, Jubaer Ahmed Bhuiyan and Mohammad Afridi as a course project at Memorial University.

This portfolio documents team-level features; it does not claim sole authorship of the engine or gameplay systems. The project builds on the course framework provided by David Churchill and uses third-party libraries and artwork.

## Source code and availability

This repository is a portfolio showcase, not a redistributable game build. The original coursework contains restricted course-framework code and assets whose redistribution permissions have not been established. Source, standalone game artwork and game binaries are therefore not included.

The original development workflow used a C++20 compiler, SFML, OpenGL and Make on Linux. The original build has not been independently recompiled for this showcase.

See [development and limitations](docs/DEVELOPMENT.md) for build context and known limitations.
