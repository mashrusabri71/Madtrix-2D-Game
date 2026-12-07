# Madtricks | 2D Action Platformer

<p align="center">
  <img src="assets/screenshots/interface/01-main-menu.png" alt="Madtricks main menu from the original game presentation" width="640">
</p>

<p align="center"><strong>C++20 · SFML · Dear ImGui · OpenGL · Make · Git</strong></p>
<p align="center"><a href="https://www.youtube.com/watch?v=uxyY3slVz1I"><strong>Game trailer</strong></a> · <a href="https://www.youtube.com/watch?v=gv8F2ma3BDQ"><strong>Full project presentation</strong></a> · <a href="https://www.youtube.com/watch?v=PO31i5wJRQc">Development demo</a></p>

**Memorial University of Newfoundland · COMP 4300 (Game Programming) · December 2023 · Four-person team project**

## Project overview

Madtricks is a Matrix-inspired 2D action platformer developed in C++ using SFML. Players navigate a dystopian world, fight enemies, collect power-ups and unlock new levels. The project combines a component-based gameplay framework, real-time physics and collision handling, sprite animation, enemy behavior, and a Dear ImGui level editor.

The engineering objective was to build a complete game around a reusable framework rather than relying on a prebuilt game engine such as Unity or Unreal.

## Gameplay showcase

All images below are authentic frames from the original full project presentation, not generated artwork. Click an image to view the full frame or its timestamp to watch the corresponding footage.

<p align="center">
  <a href="assets/screenshots/gameplay/12-city-level.png"><img src="assets/screenshots/gameplay/12-city-level.png" alt="Layered city environment in Madtricks" width="640"></a>
</p>

**Layered city environment** · [14:30](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=870s)

### Platforming and level design

The gameplay scenes demonstrate platform traversal, level geometry and the game's rendering and movement systems.

| | |
| :---: | :---: |
| [![Vertical platforming](assets/screenshots/gameplay/07-vertical-platforming.png)](assets/screenshots/gameplay/07-vertical-platforming.png)<br>**Vertical platforming** · [0:05](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=5s) | [![Level traversal](assets/screenshots/gameplay/08-level-traversal.png)](assets/screenshots/gameplay/08-level-traversal.png)<br>**Level traversal** · [0:35](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=35s) |
| [![Upper platform traversal](assets/screenshots/gameplay/11-upper-platform.png)](assets/screenshots/gameplay/11-upper-platform.png)<br>**Upper platform traversal** · [12:40](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=760s) | [![Staircase and platform geometry](assets/screenshots/gameplay/13-staircase.png)](assets/screenshots/gameplay/13-staircase.png)<br>**Staircase and platform geometry** · [21:30](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=1290s) |


### Custom level editor

The Dear ImGui-based editor supports level selection, asset placement, and configurable entity properties. These screenshots show the original development tools in use.

| | |
| :---: | :---: |
| [![Level selection](assets/screenshots/editor/04-editor-level-select.png)](assets/screenshots/editor/04-editor-level-select.png)<br>**Level selection** · [6:05](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=365s) | [![Entity properties](assets/screenshots/editor/05-editor-properties.png)](assets/screenshots/editor/05-editor-properties.png)<br>**Entity properties** · [5:00](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=300s) |
| [![Asset palette](assets/screenshots/editor/06-editor-asset-palette.png)](assets/screenshots/editor/06-editor-asset-palette.png)<br>**Asset palette** · [5:10](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=310s) | [![Editor settings](assets/screenshots/editor/15-editor-settings.png)](assets/screenshots/editor/15-editor-settings.png)<br>**Editor settings** · [24:10](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=1450s) |


<details>
<summary>Additional editor screenshot</summary>

[![Editor asset selection](assets/screenshots/editor/14-editor-palette.png)](assets/screenshots/editor/14-editor-palette.png)<br>**Editor asset selection** · [23:10](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=1390s)

</details>

### Physics and debugging

Collision-bound visualization and the runtime debug interface provide visibility into gameplay geometry and scene state.

| | |
| :---: | :---: |
| [![Visible collision bounds](assets/screenshots/debugging/09-debug-bounds.png)](assets/screenshots/debugging/09-debug-bounds.png)<br>**Visible collision bounds** · [8:00](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=480s) | [![In-game debug panel](assets/screenshots/debugging/10-debug-panel.png)](assets/screenshots/debugging/10-debug-panel.png)<br>**In-game debug panel** · [9:00](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=540s) |


### Game interface and progression

The game includes an overworld, options and control settings, and game-over state.

| | |
| :---: | :---: |
| [![Overworld level selection](assets/screenshots/interface/02-overworld.png)](assets/screenshots/interface/02-overworld.png)<br>**Overworld level selection** · [3:15](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=195s) | [![Options and control scheme](assets/screenshots/interface/03-options.png)](assets/screenshots/interface/03-options.png)<br>**Options and control scheme** · [3:40](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=220s) |
| [![Game-over screen](assets/screenshots/interface/16-game-over.png)](assets/screenshots/interface/16-game-over.png)<br>**Game-over screen** · [1:40](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=100s) |  |


[Main menu footage](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=175s) · [Watch full presentation](https://www.youtube.com/watch?v=gv8F2ma3BDQ)

<details>
<summary>Quick trailer feature index</summary>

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

</details>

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
