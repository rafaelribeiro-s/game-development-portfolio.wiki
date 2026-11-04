# Pong — A Solo Game
## Game Development Case Study

**Document Version:** 1.0  
**Project Status:** Completed  
**Document Type:** Game Development Case Study  
**Programming Language:** Rust  
**Game Framework:** Macroquad 0.4.16  
**Audio Library:** Rodio 0.21.1

---

# 1. Project Overview

## 1.1 Introduction

This case study documents the development of **Pong — A Solo Game**, a single-player 2D arcade game created using Rust, Macroquad, and Rodio.

The project recreates the classic Pong gameplay formula while exploring practical software engineering concepts applied to game development.

The development process focused on building a complete and maintainable game, covering gameplay programming, real-time movement, collision detection, CPU opponent behavior, application state management, audio integration, and user configuration.

Beyond delivering a playable game, the project provided an opportunity to investigate common game development challenges, make technical decisions, implement solutions, and evaluate their results through testing.

This document presents the development process, the main engineering challenges, the solutions adopted, and the lessons learned throughout the project.

## 1.2 Project Objectives

The primary objectives were to:

- Develop a complete, playable 2D arcade game using Rust.
- Apply modular programming principles to organize game systems and responsibilities.
- Implement frame-rate-independent movement and real-time gameplay updates.
- Develop reliable ball physics and collision handling.
- Create a rule-based CPU opponent with configurable difficulty profiles.
- Organize application navigation through a finite state machine.
- Integrate background music and gameplay sound effects.
- Implement independent volume controls for music and sound effects.
- Validate gameplay behavior through automated unit tests and manual testing.
- Gain practical experience with the tools, libraries, and workflows involved in 2D game development.

## 1.3 Project Scope

The project was developed as a self-contained, single-player arcade experience.

The implemented scope includes:

- Single-player matches against a CPU opponent.
- Three CPU difficulty levels: Easy, Normal, and Hard.
- Ball-speed progression during extended rallies.
- Main menu, difficulty selection, gameplay, pause, and game-over screens.
- Splash screen, settings, and credits.
- Monochromatic visual presentation with pixel-art-inspired assets.
- Background music and event-driven sound effects.
- Independent background music and sound effects volume controls.
- Keyboard-based navigation and gameplay controls.

The project does not include multiplayer, online functionality, or gamepad support.

## 1.4 Project Status & Repository

**Status:** Completed

**Repository:** [Game Development Portfolio](https://github.com/rafaelribeiro-s/game-development-portfolio)

**Project Directory:** `projects/01-pong/`

**Project README:** [Pong — Project Documentation](https://github.com/rafaelribeiro-s/game-development-portfolio/blob/main/projects/01-pong/README.md)

The completed project provides a playable implementation of the defined scope and serves as a practical demonstration of game programming and software engineering concepts using Rust.

---

# 2. Development Environment & Technology Stack

## 2.1 Development Environment

The project was developed in a Linux environment running inside Oracle VirtualBox.

The development setup combined Rust tooling, a lightweight code editor, and graphical asset editing software.

| Component | Technology |
|---|---|
| Operating System | Linux Mint |
| Virtualization | Oracle VirtualBox |
| Programming Language | Rust |
| Game Framework | Macroquad 0.4.16 |
| Audio Library | Rodio 0.21.1 |
| Package Manager | Cargo |
| Code Editor | VSCodium |
| Asset Editing | GIMP |
| Typography | Press Start 2P |

This environment provided the tools required to implement the game, manage dependencies, create visual assets, and validate the application during development.

## 2.2 Technology Selection

### Rust

Rust was selected as the primary programming language.

Its ownership model, type system, and compile-time checks provide useful mechanisms for managing application data and preventing certain classes of programming errors.

Using Rust also provided an opportunity to gain practical experience with a systems programming language in the context of real-time game development.

### Macroquad

Macroquad 0.4.16 was used as the main game framework.

It provides the functionality required by the project, including:

- 2D rendering and texture management.
- Keyboard input handling.
- Window and application configuration.
- Frame timing and delta-time access.
- Render targets and camera configuration.
- The asynchronous application loop.

Its lightweight API was suitable for implementing a compact 2D arcade game without requiring a more extensive engine.

### Rodio

Rodio 0.21.1 was used for audio playback.

It provides the audio functionality needed to reproduce background music and individual sound effects during gameplay and menu navigation.

The audio integration also supported the implementation of independent volume controls for music and sound effects.

### Cargo

Cargo was used to manage the Rust project and its dependencies.

It provides the standard workflow for building, running, and testing the application, while keeping dependency declarations organized in `Cargo.toml`.

## 2.3 Visual Asset Workflow

GIMP was used for graphical asset editing and preparation.

The project follows a monochromatic visual direction, using black and white elements with a pixel-art-inspired presentation.

The **Press Start 2P** typeface reinforces the retro arcade identity and maintains a consistent appearance across the game's interface.

## 2.4 Display Configuration

The game uses a virtual resolution of 800 × 600 pixels with a 4:3 aspect ratio.

A virtual rendering target and centered viewport calculation preserve the intended proportions during frame presentation.

Nearest-neighbor filtering is used to retain sharp edges and avoid unwanted smoothing in the pixel-inspired visuals.

These decisions support a consistent presentation across the game's menus and gameplay screens.

---

# 3. Development Approach & Key Decisions

## 3.1 Development Approach

The project was approached as a complete, small-scale game development exercise rather than an isolated implementation of Pong's basic mechanics.

The development focused on dividing the game into manageable systems and progressively integrating them into a playable application.

The main areas of work included:

1. Establishing the game concept and defining its scope.
2. Creating the application structure and navigation flow.
3. Implementing paddle movement and ball behavior.
4. Developing collision handling and scoring.
5. Adding CPU opponent behavior and difficulty configuration.
6. Integrating visual presentation and audio feedback.
7. Implementing settings and navigation behavior.
8. Testing the main gameplay and application systems.

This approach helped keep the project focused while allowing individual systems to be developed and evaluated as part of the complete game.

## 3.2 Choosing a Lightweight Framework

One of the main technical decisions was using Macroquad instead of adopting a larger game engine.

The project did not require complex 3D rendering, advanced animation systems, or extensive editor tooling.

A lightweight 2D framework provided the necessary rendering, input, and application-loop functionality while leaving the gameplay systems under direct control of the project.

**Decision:** Use Macroquad as the foundation for the game.

**Reasoning:** The framework offered the required capabilities without introducing unnecessary complexity for the project's scope.

**Result:** The implementation could focus on gameplay logic, physics, state management, and presentation.

## 3.3 Modular Organization

The project separates application responsibilities into dedicated modules.

The architecture distinguishes between areas such as:

- Application and state management.
- Gameplay components.
- Rendering and graphics.
- Audio playback.
- Configuration and shared settings.
- Individual game screens.

**Decision:** Organize the code into focused modules rather than placing the entire game implementation in a single source file.

**Reasoning:** Separating responsibilities makes individual systems easier to understand, modify, and test.

**Result:** The project has a more organized structure, with clearer boundaries between gameplay logic and application-level behavior.

The detailed module organization is documented in [**02 — Technical Architecture & Implementation**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/02-%E2%80%94-Pong-%E2%80%94-Technical-Architecture-&-Implementation).

## 3.4 Finite State Machine for Navigation

The game contains several screens with different input and update behavior.

Managing all navigation through independent conditions would make transitions harder to track as the number of screens increased.

**Decision:** Use a finite state machine to represent the application's current state and validate transitions.

**Reasoning:** A centralized state manager provides a clear representation of the application's navigation flow and helps prevent unsupported transitions.

**Result:** Screens such as the Main Menu, Gameplay, Pause Menu, Settings, and Game Over are coordinated through explicit state transitions.

## 3.5 Rule-Based CPU Opponent

The project required an opponent capable of providing different levels of challenge without introducing complex machine-learning or predictive systems.

**Decision:** Implement a rule-based CPU opponent using configurable movement speed, reaction timing, and targeting error.

**Reasoning:** These parameters provide direct control over the opponent's behavior and make difficulty profiles easier to configure and compare.

**Result:** Easy, Normal, and Hard profiles provide distinct challenge levels using the same underlying CPU movement system.

The CPU behavior and its configuration are explored in greater detail in [**04 — CPU Opponent AI**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/04-%E2%80%94-Pong-%E2%80%94-CPU-Opponent-AI).

## 3.6 Progressive Ball-Speed Scaling

A fixed ball speed would provide a consistent challenge but could make extended rallies feel repetitive.

**Decision:** Increase the ball's target speed according to the number of paddle hits during a rally.

**Reasoning:** Longer exchanges should create increasing pressure without requiring additional gameplay mechanics.

**Result:** The ball becomes faster as rallies progress, adding intensity while preserving the simplicity of the original Pong formula.

## 3.7 Automatic Ball Launch

The game uses automatic ball launches at the beginning of a match and after each scored point.

After a point, a three-second countdown prepares the next rally.

**Decision:** Remove the need for a separate player-controlled serve action.

**Reasoning:** Automatic launches keep the match flow straightforward and avoid adding an unnecessary input to a game centered on paddle positioning.

**Result:** Matches begin automatically, and subsequent rallies resume after the countdown.

## 3.8 Preserving Settings Navigation Context

The Settings screen can be opened from either the Main Menu or the Pause Menu.

These two entry points require different return destinations.

**Decision:** Preserve the screen from which Settings was opened.

**Reasoning:** Returning to a fixed destination would interrupt the player's navigation context, especially when adjusting audio during a paused match.

**Result:** Pressing Esc returns to the Main Menu or Pause Menu according to the original entry point. A match opened through the Pause Menu remains paused while Settings is active.

## 3.9 Independent Audio Configuration

Background music and sound effects serve different purposes and may require different volume levels.

**Decision:** Provide independent volume controls for the two audio categories.

**Reasoning:** Separating these controls gives the player more flexibility without requiring separate audio configuration screens.

**Result:** Music and sound effects can be adjusted independently from 0% to 100%, in increments of 5%.

---

# 4. Engineering Challenges & Solutions

## 4.1 Frame-Rate-Independent Movement

**Challenge**

Real-time game movement should not depend directly on how many frames the application processes each second.

Calculating movement using a fixed amount per frame can produce different movement speeds under different frame rates.

**Solution**

Movement calculations use the frame delta time provided by Macroquad.

The elapsed time between frames is incorporated into movement updates so that displacement is based on elapsed time rather than frame count.

**Result**

The player paddle, CPU paddle, and ball use time-based movement calculations.

**Learning Outcome**

Delta-time-based movement is an important foundation for consistent real-time gameplay.

## 4.2 Reliable Collision Detection at Higher Speeds

**Challenge**

As the ball becomes faster, it can travel a larger distance between consecutive updates.

A collision check performed only at the beginning or end of a movement step may fail to detect an object that the ball crossed between those positions. This behavior is commonly known as tunneling.

**Solution**

The ball movement was divided into smaller substeps.

Each substep limits the ball's displacement to a maximum of 2 pixels along either axis. Collision checks are performed after each movement step.

This allows the system to evaluate collisions more frequently during a single frame.

**Result**

The substep approach improves collision detection reliability as ball speed increases.

**Learning Outcome**

Collision detection must account for object velocity and movement distance, particularly when implementing fast-moving objects in a real-time game.

## 4.3 Creating Distinct CPU Difficulty Levels

**Challenge**

The CPU needed to provide different challenge levels while using a shared movement implementation.

Simply changing one parameter would not necessarily create sufficiently distinct opponent behavior.

**Solution**

The CPU difficulty configuration combines three parameters:

- Movement speed.
- Reaction interval.
- Targeting error margin.

Each difficulty profile uses a different combination of these values.

**Result**

The game provides three configurable profiles:

| Parameter | Easy | Normal | Hard |
|---|---:|---:|---:|
| Movement Speed | 240 px/s | 320 px/s | 400 px/s |
| Reaction Interval | 0.30 s | 0.18 s | 0.12 s |
| Error Margin | ±24 px | ±10 px | ±6 px |

The same CPU system uses these configurations to produce different opponent behaviors.

**Learning Outcome**

Combining a small number of configurable parameters can produce meaningful behavioral differences without requiring separate implementations for each difficulty level.

## 4.4 Balancing Ball-Speed Progression

**Challenge**

The game needed to increase the intensity of longer rallies without allowing ball speed to grow without a defined limit.

The progression also needed to remain understandable and predictable.

**Solution**

Ball speed is selected according to the number of paddle hits during the current rally.

| Paddle Hits | Target Speed |
|---:|---:|
| 0–2 | 220 px/s |
| 3–5 | 280 px/s |
| 6–8 | 350 px/s |
| 9 or more | 420 px/s |

The maximum configured speed is 440 px/s.

**Result**

Longer rallies become progressively faster, while the maximum speed provides an upper limit for the system.

**Learning Outcome**

A simple progression system can increase gameplay pressure while keeping the underlying rules easy to understand.

## 4.5 Managing Application Navigation

**Challenge**

The game includes multiple screens, modal menus, and different navigation paths.

The Settings screen introduced an additional requirement because it can be accessed from both the Main Menu and the Pause Menu.

**Solution**

Application navigation is managed through a finite state machine, while the Settings flow preserves its previous navigation context.

**Result**

The application uses explicit state transitions, and the Settings screen returns the player to the appropriate menu.

**Learning Outcome**

State management becomes increasingly important as an application grows beyond a single gameplay screen.

## 4.6 Coordinating Audio Playback

**Challenge**

Background music and sound effects have different playback requirements.

Music should continue across selected navigation screens but stop during active gameplay, pause, and game-over states. Sound effects should respond to specific gameplay events.

**Solution**

The audio system separates background music from individual sound effects and applies playback behavior according to the active application context.

Independent volume settings allow each audio category to be adjusted separately.

**Result**

The game provides looping background music, event-driven sound effects, and independent volume configuration.

**Learning Outcome**

Audio behavior should be considered part of the application's overall state and interaction design rather than treated as an isolated feature.

## 4.7 Preserving the Intended Visual Proportions

**Challenge**

The game was designed around a fixed 4:3 virtual resolution.

Presenting that image in an area with a different aspect ratio could distort the visual proportions if the output were stretched without considering the original dimensions.

**Solution**

The game renders to an 800 × 600 virtual target and calculates a centered viewport for frame presentation.

Unused areas are filled with black, and nearest-neighbor filtering preserves sharp visual edges.

**Result**

The game maintains its intended 4:3 composition without stretching the virtual image to fill an incompatible presentation area.

**Learning Outcome**

Separating virtual rendering from final frame presentation provides greater control over resolution, scaling, and aspect ratio.

---

# 5. Implementation Highlights

This section summarizes the main systems delivered during development. Detailed implementation explanations are provided in the dedicated technical documentation pages.

## 5.1 Application State Management

A finite state machine coordinates the application's screens and navigation.

The implemented application states include:

- Splash Screen.
- Main Menu.
- Difficulty Selection.
- Gameplay.
- Pause Menu.
- Settings.
- Credits.
- Game Over.
- Quit.

The state manager validates permitted transitions and provides a central representation of the active application state.

## 5.2 Gameplay Systems

The gameplay implementation combines the player paddle, CPU paddle, ball, scoring system, and round management.

The match includes:

- Vertical paddle movement.
- Ball movement based on elapsed frame time.
- Wall and paddle collision handling.
- Collision response based on paddle contact position.
- Scoring when the ball leaves the playfield.
- Automatic launch and countdown between points.
- Match completion when either side reaches five points.

## 5.3 CPU Opponent

The CPU uses a shared movement system configured through three difficulty profiles.

Its movement behavior is based on the ball's position and direction, together with the selected reaction interval and targeting error margin.

This provides a configurable opponent without requiring a separate implementation for each difficulty.

## 5.4 Visual Presentation

The game uses a monochromatic visual identity with black backgrounds, white interface elements, and pixel-inspired typography.

The fixed 800 × 600 virtual resolution, 4:3 aspect ratio, centered viewport, and nearest-neighbor filtering maintain a consistent visual presentation.

## 5.5 Audio System

The audio implementation includes:

- Looping background music.
- Sound effects for wall collisions.
- Sound effects for paddle collisions.
- Point-scoring feedback.
- Victory and defeat sounds.
- Independent volume controls for music and sound effects.

Playback behavior is coordinated with the application's navigation and gameplay states.

## 5.6 Settings System

The Settings screen provides two independent audio controls:

| Setting | Default | Range | Adjustment |
|---|---:|---:|---:|
| Sound Effects | 100% | 0–100% | 5% |
| Background Music | 100% | 0–100% | 5% |

Volume adjustments are applied during runtime without requiring an application restart.

The Settings screen also preserves its navigation context when opened from different menus.

---

# 6. Testing & Validation

## 6.1 Testing Approach

Testing focused on verifying the behavior of the main application and gameplay systems.

The validation process combined automated unit tests for selected logic with manual gameplay testing.

The purpose was to confirm that the implemented features behaved as expected and that the main gameplay flow could be completed.

## 6.2 Automated Unit Tests

The state management system includes five unit tests covering important navigation behavior.

| Test Area | Validation |
|---|---|
| Initial State | Verifies that the application starts in `SplashScreen`. |
| Valid Transitions | Verifies that permitted state transitions are accepted. |
| Invalid Transitions | Verifies that unsupported transitions are rejected without changing the current state. |
| Pause and Resume | Verifies the Gameplay → PauseMenu → Gameplay transition sequence. |
| Game Over Navigation | Verifies transitions involving Gameplay, GameOver, and returning to the Main Menu. |

These tests provide automated validation for the application's state transition rules.

## 6.3 Manual Gameplay Validation

Manual testing was used to verify the behavior of the playable game.

The main validation areas included:

- Player paddle movement and playfield boundaries.
- CPU movement under Easy, Normal, and Hard configurations.
- Ball movement and wall rebounds.
- Player and CPU paddle collisions.
- Ball-speed progression during rallies.
- Scoring behavior when the ball exits either side.
- Three-second countdown between points.
- Automatic launch of subsequent rallies.
- Match completion when a side reaches five points.
- Pause, resume, retry, and Main Menu navigation.

## 6.4 Audio Validation

Audio behavior was also checked during gameplay and menu navigation.

The validation covered:

- Background music playback and looping.
- Music behavior across supported application states.
- Sound effects triggered by collisions and scoring events.
- Victory and defeat audio feedback.
- Independent adjustment of music and sound effects volume.
- Volume changes during runtime.
- Settings navigation from both the Main Menu and Pause Menu.

The audio features were verified through playback during application use.

## 6.5 Validation Summary

The implemented scope was validated through a combination of automated state-management tests and manual functional checks.

The automated tests cover selected state transition rules, while manual testing covers the broader gameplay, interface, and audio experience.

This validation confirms the intended behavior of the tested features, but it should not be interpreted as exhaustive automated coverage of every gameplay condition or possible runtime environment.

---

# 7. Lessons Learned

## 7.1 Understanding Real-Time Game Loops

The project reinforced the importance of separating application updates from rendering and using elapsed frame time for movement calculations.

A real-time game must account for variations in frame timing to maintain consistent behavior.

## 7.2 Designing Reliable Collision Systems

Implementing the ball's collision behavior demonstrated that simple collision checks may become insufficient as object speed increases.

The substep approach provided a practical solution for improving detection reliability and highlighted the relationship between movement speed, frame timing, and collision accuracy.

## 7.3 Balancing Gameplay Through Parameters

The CPU opponent and ball-speed progression demonstrated how gameplay behavior can be adjusted through configurable values.

Instead of creating entirely separate systems, the project used shared logic with different parameters to provide variation.

This approach also made the behavior easier to inspect and tune.

## 7.4 Organizing Applications with State Machines

The growing number of screens made explicit state management valuable.

Using a finite state machine helped centralize navigation rules and distinguish application-level states from the internal phases of a gameplay round.

The project also demonstrated that navigation context matters: returning from Settings should preserve the menu from which it was opened.

## 7.5 Integrating Audio into Gameplay Flow

Audio playback is closely connected to gameplay events and application states.

The project provided practical experience with looping music, event-driven sound effects, playback transitions, and independent volume controls.

It also reinforced the importance of considering audio behavior throughout the application rather than only during active gameplay.

## 7.6 Maintaining a Focused Project Scope

Recreating a familiar arcade game provided a clear foundation, but completing the project required more than implementing the basic paddle-and-ball interaction.

Menus, settings, audio, difficulty selection, match progression, and navigation were necessary to deliver a complete experience.

Keeping the project focused on a defined set of features helped make the work manageable while still providing opportunities to explore several important game development concepts.

## 7.7 Testing Beyond Successful Compilation

A project compiling successfully does not necessarily mean that its gameplay systems behave correctly.

Manual testing helped evaluate how the different systems interacted during actual matches, while unit tests provided repeatable checks for selected application logic.

The combination demonstrated the value of validating both individual components and the complete player experience.

---

# 8. Project Outcome & Future Improvements

## 8.1 Final Outcome

**Pong — A Solo Game** was completed as a playable single-player arcade project built with Rust, Macroquad, and Rodio.

The final implementation includes the defined gameplay mechanics, three CPU difficulty profiles, a complete navigation flow, monochromatic visual presentation, audio feedback, and independent volume settings.

The project also provides practical examples of modular code organization, state management, real-time movement, collision handling, and gameplay system integration.

## 8.2 Delivered Features

| Feature | Status |
|---|---|
| Single-player Pong gameplay | Implemented |
| Player paddle movement | Implemented |
| CPU opponent | Implemented |
| Easy, Normal, and Hard difficulty profiles | Implemented |
| Progressive ball speed | Implemented |
| Ball and paddle collision handling | Implemented |
| Scoring and match completion | Implemented |
| Automatic ball launch and countdown | Implemented |
| Application state management | Implemented |
| Main Menu, Pause, and Game Over screens | Implemented |
| Settings and Credits screens | Implemented |
| Monochromatic visual presentation | Implemented |
| Background music and sound effects | Implemented |
| Independent audio volume controls | Implemented |
| State management unit tests | Implemented |

## 8.3 Known Limitations

The completed project intentionally maintains a limited scope.

Its current limitations include:

- Single-player gameplay only.
- Keyboard-only input.
- Rule-based CPU behavior rather than learning-based or advanced predictive AI.
- Fixed 800 × 600 virtual resolution and 4:3 presentation.
- Monochromatic visual design.
- A limited set of audio configuration options.
- No online features or multiplayer support.

These limitations define the boundaries of the current implementation rather than indicating unfinished features within the intended project scope.

## 8.4 Final Reflection

Developing Pong — A Solo Game provided practical experience in building a complete 2D game using Rust.

The project went beyond reproducing a familiar arcade mechanic. It required coordinating multiple systems, making architectural decisions, addressing collision reliability, configuring opponent behavior, integrating audio, and validating the final application.

The most valuable outcome was the opportunity to connect individual programming concepts into a working game.

The completed project serves as both a playable arcade experience and a practical demonstration of the development process, technical decisions, problem-solving approaches, and lessons gained throughout the work.