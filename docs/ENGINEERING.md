# Engineering notes

These notes describe the team project as documented in the final submission and inspected source modules. They are not a claim that every subsystem was authored individually by the portfolio owner.

## Runtime and component model

`GameEngine` manages the SFML window, scene transitions, input event processing and ImGui integration. The original implementation sets a 60 FPS frame-rate limit; this is a configured target, not a measured performance benchmark.

`EntityManager` maintains entities and tag-based collections, adds entities and removes inactive entities. `Entity` stores typed components in a C++ tuple and exposes templated component access. Components represent transformations, bounding boxes, input, animation, health, gravity, damage, patrol state and other gameplay data. Scene methods organize behavior into movement, collision, animation, status updates, input and rendering.

## Physics and gameplay

`Physics` includes bounding-box overlap, previous-frame overlap, point containment and line-segment intersection utilities. The gameplay scene uses these building blocks for collision handling and enemy line-of-sight checks. The final submission documents gravity, moving platforms, double jump, dash, multiple weapons, health, damage, timed invulnerability and temporary status effects.

## Graphics and assets

The asset manager loads textures, animations, fonts and sounds through a configuration file. The gameplay scene references multiple background layers and renders sprites and gameplay feedback using SFML. The final project checklist describes parallax backgrounds and visual effects for status changes; standalone shader files were not found in the final project, so specific programmable shader implementations are not asserted here.

## Level editing

The level editor uses Dear ImGui to expose scene controls and asset selection. The editor scene includes grid-to-world conversion, asset spawning, mouse interaction, dragging and collision logic. The final submission describes selecting an existing level and editing entity properties. Level data is stored in text files.

## Scene and state management

The original project includes start, menu/overworld, gameplay, options, editor, tutorial and game-over scene modules. The gameplay scene reads level files and writes progress to `lastsave.txt`. The final project checklist also documents level unlocking and a shop/inventory system.

## Original module map

| Module | Responsibility |
| --- | --- |
| `GameEngine.*` | Window, game loop, scene switching and input |
| `Entity.*`, `EntityManager.*`, `Components.h` | Component-based entity model |
| `Physics.*`, `Vec2.*` | Geometry, vector math and collision utilities |
| `Assets.*`, `Animation.*` | Resource loading and sprite animation |
| `Scene_Play.*` | Gameplay systems |
| `Scene_Play_Edit.*`, `Scene_Editor.*` | Level editing |
| `Scene_Menu.*`, `Scene_Options.*` | Overworld, navigation and options |

## Evidence and scope

The original trailer, presentation and development demo are linked from the main README. These are the team's original project recordings. The original repository was reviewed from the supplied archive, but the game was not executed or benchmarked during preparation of this showcase.
