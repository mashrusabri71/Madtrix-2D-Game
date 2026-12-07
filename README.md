# Madtricks – 2D Action Platformer

<p align="center">
  <img src="assets/screenshots/interface/01-main-menu.png" alt="Madtricks main menu" width="640">
  <br><a href="https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=175s">Main menu · 2:55</a>
</p>

Madtricks is a Matrix-inspired 2D action platformer powered by a custom C++ game engine developed on top of an existing framework to handle graphics rendering, entity management, physics, and core gameplay systems.

Visual assets were sourced from various third-party creators and integrated to create a dystopian, cyberpunk-inspired atmosphere. The game features real-time combat, enemy AI, parallax scrolling, and an interactive level editor.

**[Game Trailer](https://www.youtube.com/watch?v=uxyY3slVz1I) · [Full Gameplay Demo](https://www.youtube.com/watch?v=gv8F2ma3BDQ) · [Development Demo](https://www.youtube.com/watch?v=PO31i5wJRQc)**

## Tech Stack

| Technology | Purpose |
| --- | --- |
| **C++20** | Game logic and component-based architecture |
| **SFML** | 2D graphics, animation, audio and input |
| **Dear ImGui** | Level editor and debugging tools |
| **OpenGL** | Graphics dependency |
| **Make / GCC** | Build and compilation |
| **Git / GitHub** | Version control and collaboration |

## Key Features

- Component-based entity system and scene management
- Real-time physics, gravity and collision detection
- Sprite animation, parallax backgrounds and camera movement
- Enemy AI, line-of-sight detection and combat mechanics
- Interactive level editor with configurable entity properties
- Inventory, power-ups and persistent level progression

## Screenshots

Click any timestamp to jump to the corresponding scene in the full gameplay demo.

### Gameplay

| Platforming | City environment |
| :---: | :---: |
| ![Platforming](assets/screenshots/gameplay/07-vertical-platforming.png)<br>**Platforming** · [0:05](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=5s) | ![City environment](assets/screenshots/gameplay/12-city-level.png)<br>**City environment** · [14:30](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=870s) |
| ![Level traversal](assets/screenshots/gameplay/08-level-traversal.png)<br>**Level traversal** · [0:35](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=35s) | ![Upper platform](assets/screenshots/gameplay/11-upper-platform.png)<br>**Upper platform** · [12:40](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=760s) |

### Level Editor

| Asset selection | Entity properties |
| :---: | :---: |
| ![Asset selection](assets/screenshots/editor/06-editor-asset-palette.png)<br>**Asset selection** · [5:10](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=310s) | ![Entity properties](assets/screenshots/editor/05-editor-properties.png)<br>**Entity properties** · [5:00](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=300s) |

### Physics & Debugging

| Collision bounds | Debug interface |
| :---: | :---: |
| ![Collision bounds](assets/screenshots/debugging/09-debug-bounds.png)<br>**Collision bounds** · [8:00](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=480s) | ![Debug interface](assets/screenshots/debugging/10-debug-panel.png)<br>**Debug interface** · [9:00](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=540s) |

### Game Interface

| Overworld | Options |
| :---: | :---: |
| ![Overworld](assets/screenshots/interface/02-overworld.png)<br>**Overworld** · [3:15](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=195s) | ![Options](assets/screenshots/interface/03-options.png)<br>**Options** · [3:40](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=220s) |

<details>
<summary>More screenshots</summary>

| | |
| :---: | :---: |
| ![Level geometry](assets/screenshots/gameplay/13-staircase.png)<br>**Level geometry** · [21:30](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=1290s) | ![Level selection](assets/screenshots/editor/04-editor-level-select.png)<br>**Level selection** · [6:05](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=365s) |
| ![Editor palette](assets/screenshots/editor/14-editor-palette.png)<br>**Editor palette** · [23:10](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=1390s) | ![Editor settings](assets/screenshots/editor/15-editor-settings.png)<br>**Editor settings** · [24:10](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=1450s) |
| ![Game over](assets/screenshots/interface/16-game-over.png)<br>**Game over** · [1:40](https://www.youtube.com/watch?v=gv8F2ma3BDQ&t=100s) | |

</details>

## Documentation

- [Engineering architecture and implementation](docs/ENGINEERING.md)
- [Development notes](docs/DEVELOPMENT.md)

## Credits

Developed collaboratively by **Mashrur Rashid**, Tozamel Hossin Tamal, Jubaer Ahmed Bhuiyan and Mohammad Afridi. Built on a framework by David Churchill, using third-party libraries and artwork.

This repository showcases the game and its technical features. Source code and playable binaries are not included.
