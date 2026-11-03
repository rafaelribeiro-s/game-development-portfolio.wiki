## 1. Project Overview

### 1.1 Introduction

This case study documents the design, architecture, implementation, and validation of a single-player Pong game developed using **Rust**, **Macroquad**, and **Rodio**.

The project recreates the classic Pong experience while exploring practical software engineering concepts applied to 2D game development.

Rather than focusing only on gameplay implementation, the project emphasizes modular architecture, physics simulation, collision handling, CPU opponent behavior, state management, audio integration, and configurable settings.

### 1.2 Project Objectives

The main objectives were to:

- Build a complete, playable 2D arcade game using Rust.
- Apply modular architecture to separate gameplay responsibilities.
- Implement frame-rate-independent movement and ball physics.
- Develop collision detection and response for paddles and arena boundaries.
- Create a CPU opponent with configurable difficulty levels.
- Organize the application using a finite state machine.
- Integrate sound effects and looping background music.
- Implement independent volume controls for music and sound effects.
- Validate core behavior through automated tests and manual gameplay testing.

### 1.3 Project Scope

The game includes:

- Single-player gameplay against a CPU opponent.
- Three difficulty levels: Easy, Normal, and Hard.
- Main menu, difficulty selection, pause, and game-over screens.
- Credits and splash screens.
- Independent background music and sound effects controls.
- A monochrome visual presentation with pixel-art-inspired assets.

### 1.4 Project Status

**Status:** Completed

**Repository:** [Game Development Portfolio](https://github.com/rafaelribeiro-s/game-development-portfolio)

**Project Directory:** `projects/01-pong/`

**Project README:** [Pong — Project Documentation](https://github.com/rafaelribeiro-s/game-development-portfolio/blob/main/projects/01-pong/README.md)

---

## 2. Technical Environment

### 2.1 Development Environment

| Component | Technology |
|:---:|:---:|
| Operating System | Linux Mint |
| Virtualization | Oracle VirtualBox |
| Programming Language | Rust |
| Game Framework | Macroquad 0.4.16 |
| Audio Library | Rodio 0.21.1 |
| Package Manager | Cargo |
| Code Editor | VSCodium |
| Asset Editing | GIMP |
| Typography | Press Start 2P |

### 2.2 Display Configuration

| Property | Value |
|:---:|:---:|
| Virtual Resolution | 800 × 600 |
| Aspect Ratio | 4:3 |
| Visual Style | Monochrome, pixel-art-inspired |

### 2.3 Dependencies

The project uses Macroquad for rendering, input handling, and the main game loop. Rodio provides audio playback for sound effects and background music.

Dependencies are managed through Cargo and declared in the project's `Cargo.toml`.

---

*This case study will continue with the game architecture, state management, physics, CPU opponent, audio system, settings, testing, and engineering challenges.*