# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Brux GDK (Game Development Kit) is an open-source, cross-platform runtime-based game development kit by Kelvin Shadewing. Games are written using the Squirrel scripting language. The project follows a "build once, run everywhere" philosophy.

**Repository**: https://codeberg.org/KelvinShadewing/brux-gdk (main), https://github.com/KelvinShadewing/brux-gdk (mirror)

## Build Commands

### Dependencies (pixi - conda-forge)

```bash
# Install all dependencies and build environment
pixi install

# Or add packages manually:
pixi add sdl2 sdl2_image sdl2_mixer sdl2_net sdl2_gfx cmake pkg-config libcurl openssl zlib cxx-compiler c-compiler
```

### Building the Runtime Engine (RTE)

```bash
# Setup and build (from project root)
cd rte
pixi run meson setup build
pixi run meson compile -C build

# Rebuild after code changes
pixi run meson compile -C build

# Clean rebuild
rm -rf build && pixi run meson setup build && pixi run meson compile -C build
```

The binary is output to `rte/build/brux`.

### Running Tests

```bash
# Run a test script
pixi run rte/build/brux test/test.nut
```

### Alternative: System Dependencies (Debian/Ubuntu)

```bash
sudo apt install make build-essential cmake libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-net-dev libsdl2-gfx-dev bison flex meson libcurl4-openssl-dev
cd rte && meson setup build && meson compile -C build
```

## Architecture

### Two-Component Structure

1. **RTE (Runtime Engine)** - `rte/` - C++17 game execution engine
2. **IDE** - `ide/` - Qt5/KDE-based development environment (optional)

### RTE Core Modules (`rte/src/brux/`)

| Module | Purpose |
|--------|---------|
| `main.cpp` | Entry point, Squirrel VM initialization |
| `core.cpp` | Engine lifecycle, main loop |
| `graphics.cpp` | SDL2 rendering, sprites, tiles, text |
| `audio.cpp` | Sound/music playback via SDL2_mixer |
| `input.cpp` | Keyboard, mouse, gamepad handling |
| `actors.cpp` | Game entity management |
| `sprite.cpp` | Sprite loading and animation |
| `fileio.cpp` | File operations, JSON loading |
| `physics.cpp` | Collision detection |
| `shapes.cpp` | Primitive shape rendering (via SDL2_gfx) |
| `net.cpp` | Networking (SDL2_net) |
| `maths.cpp` | Math utilities |
| `text.cpp` | Bitmap font rendering |

### Key Dependencies (via submodules)

- **physfs** (`rte/subprojects/physfs/`) - Virtual filesystem
- **simplesquirrel** (`rte/subprojects/simplesquirrel/`) - Squirrel C++ bindings
- **SDL2_gfx** (`rte/SDL2_gfx/`) - Graphics primitives (not used when system lib available)

### Meson Build Options (`rte/meson_options.txt`)

- `AUDIO_BACKEND`: `'sdl2'` (default) or `'none'`
- `USE_FASTFILL`: `true` (default) - O(1) audio replacement algorithm

## Code Conventions

- C++17 standard
- Squirrel scripting for game logic (`.nut` files)
- JSON for data files (maps, configs)
- Function names prefixed with `xy` (e.g., `xyDrawRect`, `xyLoadSprite`)

## Known Build Issues

1. **CMake 4.x compatibility**: `rte/subprojects/physfs/CMakeLists.txt` may need `cmake_minimum_required(VERSION 3.5)` instead of `VERSION 3.0`
2. **OpenSSL conflicts**: When using pixi/conda, ensure libcurl and openssl come from the same source to avoid header mismatches
3. **git2 dependency**: The upstream `meson.build` references `git2` in the deps array but doesn't define it - this can be removed as it's unused

## File Structure

```
brux-gdk/
├── rte/                  # Runtime Engine
│   ├── src/brux/         # Core engine code
│   ├── src/audio/        # Audio backend implementations
│   ├── subprojects/      # physfs, simplesquirrel
│   ├── meson.build       # Build configuration
│   └── test/             # Runtime test scripts
├── ide/                  # Development IDE (Qt5/KDE)
├── docs/en/              # API documentation (markdown)
├── test/                 # Test Squirrel scripts
├── pixi.toml             # Pixi dependency manifest
└── INSTALL.md            # Original build instructions
```
