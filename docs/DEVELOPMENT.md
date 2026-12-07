# Development context and limitations

## Original build workflow (authorized checkout only)

The original project README specifies Linux and the included Makefile. The Makefile uses `g++`, C++20, SFML graphics/window/system/audio libraries, and OpenGL. Dear ImGui and the ImGui-SFML integration are included in the original source tree.

For a copy of the original project that you are authorized to use:

1. Install a C++20-capable compiler, Make, compatible SFML 2.x development libraries and OpenGL development libraries.
2. Copy the original root Makefile into the `2023-12-15 - Final Project` directory, as described by the original project README.
3. Open a terminal in that directory and run `make run`.
4. The Makefile compiles the source and starts `bin/sfmlgame` from the `bin` working directory, where the asset configuration and levels reside.

These commands describe the original workflow, not a build available in this documentation-only repository. The build has not been verified here. The original Visual Studio project also refers to a missing `Scene_Zelda.cpp`; it should not be advertised as a working Windows build without correction and testing.

## Known limitations

- The original final-project checklist marks torch-based visibility lighting and a minimap as incomplete.
- No fresh compile, runtime test, automated test results or performance measurements are included in this showcase.
- The supplied course framework includes a copyright notice restricting unauthorized copying. The original code, binaries and standalone artwork are not redistributed here; no open-source license is claimed for them.
