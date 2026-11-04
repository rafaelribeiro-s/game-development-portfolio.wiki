# Pong — A Solo Game
## Technical Architecture & Implementation

**Document Version:** 1.0  
**Project Status:** Completed  
**Document Type:** Technical Documentation  
**Language:** Rust  
**Game Framework:** Macroquad 0.4.16  
**Audio Library:** Rodio 0.21.1  
**Build System:** Cargo  

---

# 1. Project Structure

The project uses a modular Rust architecture that separates the application entry point, core systems, gameplay components, graphics, audio, configuration, and individual game states.

This organization keeps related responsibilities grouped into dedicated modules, making the codebase easier to navigate, maintain, and extend.

## 1.1 Directory Structure

The main project structure is organized as follows:

```text
01-pong/
├── assets/
│   ├── audio/
│   └── ...
├── src/
│   ├── main.rs
│   ├── audio/
│   ├── config/
│   ├── core/
│   ├── game/
│   ├── graphics/
│   └── states/
├── Cargo.toml
├── Cargo.lock
└── README.md
```

The `assets/` directory contains the resources used by the game, while `src/` contains the Rust application code.

## 1.2 Source Modules

The source code is divided into the following modules:

| Module | Responsibility |
|---|---|
| `main.rs` | Application entry point and main execution flow. |
| `audio/` | Audio playback and volume management. |
| `config/` | Centralized application and gameplay configuration. |
| `core/` | Core application systems, including game state management. |
| `game/` | Gameplay components and match-related logic. |
| `graphics/` | Virtual rendering, viewport calculation, and frame presentation. |
| `states/` | Individual screens and their update and drawing logic. |

## 1.3 Core Gameplay Components

The `game/` module contains the components responsible for the internal gameplay mechanics.

Its main responsibilities include:

- Ball movement and collision handling.
- Player and CPU paddle behavior.
- CPU difficulty configuration.
- Round progression.
- Score tracking.

These components are coordinated by the Gameplay state rather than being responsible for the entire application flow.

## 1.4 Game State Modules

The `states/` module separates the application's screens into dedicated implementations.

The project includes modules for:

- Splash Screen.
- Main Menu.
- Difficulty Selection.
- Gameplay.
- Pause Menu.
- Game Over.
- Settings.
- Credits.

Each state is responsible for its own screen-specific behavior and presentation.

## 1.5 Dependencies and Build Configuration

The project uses Cargo as its package manager and build system.

The main external dependencies are:

| Dependency | Version | Responsibility |
|---|---:|---|
| Rust | 1.99.1 | Main programming language. |
| Macroquad | 0.4.16 | 2D game framework, input, window management, and rendering. |
| Rodio | 0.21.1 | Audio playback. |
| Cargo | 1.99.1 | Dependency management, building, and testing. |

The dependency configuration is maintained in `Cargo.toml`, while `Cargo.lock` records the resolved dependency versions.

---

# 2. Game State Architecture

The application uses a finite state machine (FSM) to manage screen navigation and control the overall application flow.

The state management implementation is located in `src/core/state.rs`.

## 2.1 GameState Enum

The `GameState` enum defines the possible application states.

| State | Responsibility |
|---|---|
| `SplashScreen` | Initial presentation screen. |
| `MainMenu` | Main navigation menu. |
| `DifficultySelect` | CPU difficulty selection. |
| `Options` | Audio settings screen. |
| `Credits` | Project credits. |
| `Gameplay` | Active match. |
| `PauseMenu` | Pause interface displayed during a match. |
| `GameOver` | Match result screen. |
| `Quit` | Application termination state. |

Each state represents a distinct stage of the application's navigation flow.

## 2.2 StateManager

The `StateManager` is responsible for storing the current application state and validating requested transitions.

Its implementation provides three main operations:

| Method | Responsibility |
|---|---|
| `new()` | Creates the state manager with `SplashScreen` as the initial state. |
| `current()` | Returns the currently active state. |
| `change()` | Validates and applies a requested state transition. |

The manager centralizes navigation rules instead of allowing every screen to change the application state without validation.

## 2.3 Transition Validation

The `change()` method uses Rust's `matches!` macro to check whether the requested transition is permitted.

The transition process follows this logic:

1. Receive the requested destination state.
2. Compare the current state and destination against the permitted transition rules.
3. If the transition is valid, update the current state.
4. Return `true` to indicate success.
5. If the transition is invalid, preserve the current state and return `false`.

This approach prevents unsupported navigation paths and keeps state transitions controlled.

## 2.4 State Update and Rendering

The application coordinates state behavior through two separate `match` expressions in the main loop.

**State Update**

The first expression identifies the active state and executes its corresponding update logic.

This stage handles operations such as:

- Keyboard input.
- Menu navigation.
- Gameplay updates.
- Match progression.
- State transition requests.

**State Rendering**

The second expression identifies the active state and calls its drawing logic.

This separation keeps input processing and state-specific behavior distinct from screen presentation.

## 2.5 Settings Return Context

The Settings screen can be opened from more than one application state.

To preserve the correct navigation behavior, the application tracks the state from which Settings was accessed through `settings_return_state`.

This allows the same Settings implementation to return to the appropriate destination:

| Entry Point | Return Destination |
|---|---|
| Main Menu | Main Menu |
| Pause Menu | Pause Menu |

When Settings is opened during a paused match, the gameplay remains paused until the player explicitly resumes it.

## 2.6 Unit Testing

The state manager includes five unit tests covering important navigation behaviors.

The tests verify:

- Initial application state.
- Acceptance of valid transitions.
- Rejection of invalid transitions.
- Gameplay to Pause Menu to Gameplay transitions.
- Gameplay and Game Over navigation, including returning to the Main Menu.

These tests help ensure that the application's navigation rules remain consistent.

---

# 3. Main Game Loop & Execution Flow

The application uses Macroquad's asynchronous execution model to coordinate initialization, state updates, rendering, and frame presentation.

The main execution flow is implemented in `src/main.rs`.

## 3.1 Application Initialization

Before entering the main loop, the application prepares the resources and systems required to run the game.

The initialization process includes:

1. Configuring the application window.
2. Creating the virtual render target and camera.
3. Loading visual resources, including textures and fonts.
4. Initializing the audio manager.
5. Starting the initial background music playback.
6. Creating the game state manager.
7. Initializing the screen components and gameplay-related configuration.

After initialization, the application enters the main execution loop.

## 3.2 Main Loop

The main loop continuously processes the application until the state manager reaches `Quit`.

Each iteration follows three main stages:

| Stage | Responsibility |
|---|---|
| Update | Processes the active state's logic and input. |
| Render | Draws the active state to the virtual render target. |
| Present | Displays the rendered frame in the application window. |

The loop then calls `next_frame().await`, yielding control to Macroquad before the next iteration.

## 3.3 Update Stage

During the update stage, the application checks the current `GameState`.

The corresponding state implementation receives the opportunity to:

- Read keyboard input.
- Update internal state data.
- Process gameplay logic.
- Request application state transitions.

Only the active application state's update logic is executed.

## 3.4 Rendering Stage

The rendering stage draws the current screen using the virtual rendering system.

The application switches to the virtual camera, clears the render target, and calls the drawing logic associated with the current state.

This keeps the internal rendering resolution consistent regardless of the final presentation viewport.

## 3.5 Frame Presentation

After the active state has been rendered, the graphics system presents the resulting texture in the application window.

The rendered image is scaled and positioned according to the calculated viewport.

The process then continues with the next frame.

## 3.6 Execution Flow Summary

```text
Application Start
       |
       v
Initialization
       |
       v
Create State Manager
       |
       v
Enter Main Loop
       |
       v
Check Current GameState
       |
       v
Update Active State
       |
       v
Render Active State
       |
       v
Present Rendered Frame
       |
       v
next_frame().await
       |
       +---------> Repeat
       |
       v
GameState::Quit
       |
       v
Application Exit
```

This architecture keeps the main loop responsible for coordinating the application while delegating screen-specific behavior to dedicated state modules.

---

# 4. Gameplay Architecture

The gameplay implementation is organized around the `Gameplay` struct, which coordinates the components responsible for the active match.

The gameplay controller connects the ball, paddles, score, round state, CPU configuration, and audio systems.

## 4.1 Gameplay Components

The `Gameplay` struct manages the following components:

| Component | Responsibility |
|---|---|
| `Ball` | Ball movement, collision detection, rebound response, and scoring detection. |
| `Paddle` | Player and CPU paddle positioning and movement. |
| `Score` | Player and CPU score tracking. |
| `RoundState` | Internal match phase management. |
| `CpuDifficultyConfig` | CPU movement speed, reaction interval, and targeting error margin. |
| `AudioManager` | Playback of gameplay-related sound effects. |

These components work together to manage the active match.

## 4.2 Gameplay Update

The `Gameplay` implementation separates the match update logic according to the current `RoundState`.

The main update behavior is organized into three phases:

| Round State | Update Behavior |
|---|---|
| `Playing` | Updates the player paddle, CPU paddle, and ball. |
| `Countdown` | Updates the countdown before the next automatic ball launch. |
| `MatchOver` | Stops active gameplay updates after the match ends. |

This separation prevents normal gameplay updates from continuing during countdown and match completion.

## 4.3 Active Gameplay Processing

During the `Playing` phase, the gameplay controller coordinates the main gameplay components.

The processing sequence includes:

1. Read player movement input.
2. Update the player paddle.
3. Evaluate CPU movement conditions.
4. Update the CPU paddle when appropriate.
5. Update ball movement and collision handling.
6. Process collision feedback and scoring events.
7. Check whether the match has ended.

The controller is responsible for coordinating these operations during each active frame.

## 4.4 CPU Integration

The CPU opponent receives its behavior parameters through `CpuDifficultyConfig`.

Its movement is updated when the ball is traveling toward the CPU side of the playfield and has passed the configured horizontal activation threshold.

The gameplay controller provides the CPU paddle with the target position and movement parameters required for tracking.

The CPU's behavior is rule-based and does not use a learning or prediction model.

## 4.5 Scoring and Round Progression

When the ball crosses a scoring boundary, the gameplay controller receives the scoring result and updates the corresponding score.

The controller then checks whether either side has reached the winning threshold.

If the match continues:

1. Reset the ball position.
2. Reset both paddle positions.
3. Alternate the next ball's horizontal launch direction.
4. Enter the `Countdown` round state.
5. Wait for the three-second countdown to finish.
6. Automatically launch the next rally.

If either side reaches five points, the round state changes to `MatchOver`.

## 4.6 Gameplay Rendering

The `draw()` method coordinates the visual presentation of the active match.

Its responsibilities include:

- Drawing the playfield background.
- Drawing the central divider.
- Drawing the player paddle.
- Drawing the CPU paddle.
- Drawing the ball.
- Displaying the player and CPU scores.
- Displaying the countdown when applicable.

The gameplay controller coordinates presentation while individual components provide their own drawing behavior where appropriate.

---

# 5. Ball Physics & Collision System

The ball implementation is located in `src/game/ball.rs`.

It is responsible for ball movement, collision detection, rebound response, speed progression, and scoring detection.

## 5.1 Ball Representation

The ball uses position and velocity vectors to represent its movement in the two-dimensional playfield.

| Property | Value |
|---|---:|
| Width | 8 pixels |
| Height | 8 pixels |
| Initial Speed | 200 px/s |
| Maximum Configured Speed | 440 px/s |

The ball begins at the center of the playfield.

Its movement is calculated using the frame delta time provided by Macroquad.

## 5.2 Movement Calculation

The ball's position is updated according to its velocity and the elapsed frame time.

Conceptually, the movement follows:

```text
position += velocity * delta_time
```

Using delta time makes the movement depend on elapsed time rather than assuming a fixed number of frames per second.

This helps maintain consistent movement behavior across different frame rates.

## 5.3 Wall Collision Detection

The ball detects collisions with the upper and lower playfield boundaries.

When a vertical boundary collision occurs, the vertical component of the ball's velocity is reversed.

The horizontal component remains unchanged.

This produces the expected vertical rebound behavior.

## 5.4 Paddle Collision Detection

The ball checks for collisions with both the player and CPU paddles.

The collision system uses the paddle's rectangular collision area.

To avoid registering repeated collisions while the ball is moving away from a paddle, collision checks are restricted according to the ball's horizontal movement direction.

After a paddle collision, the ball is repositioned just outside the paddle to prevent immediate repeated overlap.

## 5.5 Substep Collision Handling

As the ball becomes faster, a single movement update can cover a larger distance.

Large movement steps can cause tunneling, where an object passes through a collision area between consecutive checks.

To reduce this problem, the ball movement is divided into smaller substeps.

The implementation limits the displacement of each substep to a maximum of 2 pixels along either axis.

Collision checks are performed after each substep.

This improves collision detection reliability at higher ball speeds without requiring a more complex physics engine.

## 5.6 Paddle Collision Response

The rebound angle is determined by the vertical contact position relative to the paddle's center.

The implementation uses three contact regions:

| Contact Region | Rebound Angle |
|---|---:|
| Center | 0° |
| Intermediate | 30° |
| Extreme | 55° |

The horizontal velocity direction is reversed after the collision.

The vertical direction depends on whether the ball contacts the paddle above or below its center.

This produces different rebound trajectories while keeping the collision response predictable.

## 5.7 Ball-Speed Progression

The ball becomes faster as the number of paddle hits increases during a rally.

| Paddle Hits | Target Speed |
|---|---:|
| 0–2 | 220 px/s |
| 3–5 | 280 px/s |
| 6–8 | 350 px/s |
| 9 or more | 420 px/s |

The maximum configured speed is 440 pixels per second.

The initial launch speed is 200 pixels per second. After paddle contact, the progression system applies the appropriate speed tier while preserving the current movement direction.

This creates progressively faster rallies without changing the fundamental ball movement model.

## 5.8 Scoring Detection

Scoring is detected when the ball's horizontal position moves beyond the playfield's scoring boundaries.

An additional margin of 32 pixels is used for the scoring check.

The scoring rules are:

| Ball Exit | Result |
|---|---|
| Left side | CPU scores. |
| Right side | Player scores. |

The ball system provides the scoring result to the gameplay controller.

The controller then updates the score and determines whether another round should begin or the match should end.

---

# 6. Paddle System

The paddle implementation is located in `src/game/paddle.rs`.

The same `Paddle` struct is used for both the player and CPU paddles. Their movement behavior is handled through separate update methods.

## 6.1 Paddle Properties

| Property | Value |
|---|---:|
| Width | 8 pixels |
| Height | 48 pixels |
| Player Movement Speed | 360 px/s |
| Boundary Margin | 8 pixels |

The player paddle is positioned on the left side of the playfield, while the CPU paddle is positioned on the right.

## 6.2 Player Movement

The player controls the paddle vertically using keyboard input.

| Key | Action |
|---|---|
| Up Arrow | Move upward. |
| Down Arrow | Move downward. |

Movement is calculated using the frame delta time.

This ensures that the configured movement speed remains consistent across different frame rates.

The paddle is restricted to the vertical collision area of the playfield.

## 6.3 CPU Movement

The CPU paddle uses the `update_cpu()` method.

This method receives the information required to control the paddle:

- Target vertical position.
- Whether the ball is approaching.
- Configured movement speed.

The paddle moves toward the target position while limiting its maximum displacement according to movement speed and frame delta time.

The CPU movement speed is provided by the selected difficulty configuration.

## 6.4 Boundary Constraints

Both paddles use position-clamping logic to remain within the vertical playfield boundaries.

The system prevents the paddle from moving beyond the permitted upper and lower limits.

This constraint applies to both player-controlled and CPU-controlled movement.

## 6.5 Collision Rectangle

The `collision_rect()` method provides the rectangular area used by the ball collision system.

This keeps paddle geometry and collision detection connected through a consistent representation.

The ball system uses this rectangle to determine whether the ball overlaps a paddle.

## 6.6 Position Reset

The `reset_position()` method restores a paddle to a specified position.

The gameplay controller uses this behavior when preparing a new rally after a point has been scored.

Both paddles return to their starting positions before the next automatic ball launch.

## 6.7 Paddle Rendering

The `draw()` method renders the paddle using its configured dimensions and position.

The same component representation is used for both sides of the playfield.

---

# 7. CPU Difficulty Configuration

The CPU difficulty system is implemented in `src/game/difficulty.rs` through the `CpuDifficultyConfig` struct.

Instead of maintaining separate CPU implementations for each difficulty, the game uses one movement system with three configurable behavior profiles.

## 7.1 Configuration Parameters

The CPU configuration defines three main parameters:

| Parameter | Responsibility | Unit |
|---|---|---|
| Movement Speed | Maximum CPU paddle movement speed. | Pixels per second |
| Reaction Interval | Time between target position recalculations. | Seconds |
| Error Margin | Maximum random vertical offset applied to the target position. | Pixels |

These parameters determine how quickly the CPU moves, how frequently it updates its target, and how accurately it tracks the ball.

## 7.2 Difficulty Presets

The game provides three predefined difficulty profiles.

| Parameter | Easy | Normal | Hard |
|---|---:|---:|---:|
| Movement Speed | 240 px/s | 320 px/s | 400 px/s |
| Reaction Interval | 0.30 s | 0.18 s | 0.12 s |
| Error Margin | ±24 px | ±10 px | ±6 px |

The profiles are selected before a match begins.

## 7.3 CPU Activation Conditions

The CPU does not continuously track the ball regardless of its direction.

Its movement logic is activated when both conditions are satisfied:

- The ball is moving toward the CPU side, indicated by a positive horizontal velocity (`vx > 0`).
- The ball's horizontal position is greater than `300.0`.

These conditions prevent unnecessary CPU tracking while the ball is on the player's side or moving away from the CPU.

## 7.4 Target Position and Reaction Behavior

When the CPU is active, its target position is based on the ball's vertical position.

The reaction interval determines how frequently the target is recalculated.

The error margin introduces a controlled variation to the target position, preventing the CPU from tracking the ball with perfect accuracy.

The paddle then moves toward the resulting target according to the configured movement speed.

## 7.5 Difficulty Design

The three profiles provide different levels of challenge through the same underlying behavior:

- **Easy:** Lower movement speed, slower reactions, and a larger targeting margin.
- **Normal:** Intermediate movement speed, reaction interval, and targeting margin.
- **Hard:** Higher movement speed, faster reactions, and a smaller targeting margin.

The selected configuration remains fixed for the match.

The ball-speed progression system operates independently, increasing the challenge as rallies continue.

---

# 8. Round State Management

The round state system is implemented in `src/game/round.rs` through the `RoundState` enum.

It manages the internal progression of an active match.

This system is separate from the application-level `GameState` used for screen navigation.

## 8.1 RoundState Enum

The enum defines three possible phases:

| State | Responsibility |
|---|---|
| `Playing` | Active ball and paddle updates. |
| `Countdown` | Three-second countdown before the next automatic launch. |
| `MatchOver` | Indicates that the match has ended. |

## 8.2 Playing State

During `Playing`, the gameplay controller updates the player paddle, CPU paddle, and ball.

Collision detection, rebound response, scoring checks, and gameplay audio events are processed during this phase.

## 8.3 Countdown State

After a point is scored, the gameplay controller checks whether the match has ended.

If the match continues, the ball and paddles are reset and the game enters `Countdown`.

The countdown lasts three seconds.

When it finishes, the ball is launched automatically and the round returns to `Playing`.

No additional player input is required to begin the next rally.

## 8.4 MatchOver State

When either side reaches the winning score, the gameplay controller changes the round state to `MatchOver`.

Active gameplay updates stop.

The application then transitions to the Game Over screen, which displays the result and available navigation options.

## 8.5 GameState vs. RoundState

The project uses two separate state systems because they manage different levels of the application.

| System | Scope | Examples |
|---|---|---|
| `GameState` | Application screens and navigation. | Main Menu, Gameplay, Pause Menu, Game Over. |
| `RoundState` | Internal match progression. | Playing, Countdown, MatchOver. |

This separation prevents screen navigation from becoming coupled to the internal phases of a match.

For example, the application can remain in the Gameplay state while the internal round state changes from `Playing` to `Countdown`.

---

# 9. Score System

The score system is implemented in `src/game/score.rs` through the `Score` struct.

It is responsible for tracking the player and CPU scores and determining when the match has reached its winning condition.

## 9.1 Score Structure

The `Score` struct stores two independent score values:

- `Player Score`: Points earned by the player.
- `CPU Score`: Points earned by the CPU opponent.

Both values use the `u8` integer type.

The `Default` implementation initializes both scores to zero.

## 9.2 Winning Condition

The match uses a fixed winning threshold defined by the `WINNING_SCORE` constant.

| Constant | Value | Responsibility |
|---|---:|---|
| `WINNING_SCORE` | 5 | Points required to win the match. |

The match ends when either side reaches or exceeds five points.

## 9.3 Score Management API

The `Score` implementation provides the following methods:

| Method | Responsibility |
|---|---|
| `new()` | Creates a score instance with both scores initialized to zero. |
| `add_player_point()` | Increments the player's score by one. |
| `add_cpu_point()` | Increments the CPU's score by one. |
| `player_score()` | Returns the current player score. |
| `cpu_score()` | Returns the current CPU score. |
| `is_match_over()` | Checks whether either side has reached the winning score. |

The score increment methods use `saturating_add(1)` to prevent integer overflow.

## 9.4 Match Completion Check

The `is_match_over()` method returns `true` when either score is greater than or equal to `WINNING_SCORE`.

After each scoring event, the gameplay controller uses this result to determine whether the match should continue or transition to the Game Over state.

## 9.5 Score Reset

A new `Score` instance starts with both values set to zero.

The gameplay system uses this behavior when starting a new match, including when the player selects Retry or Play Again.

This keeps score tracking independent from the visual presentation of the score and the navigation logic of the application.

---

# 10. Audio Architecture

The audio system uses Rodio 0.21.1 for sound playback and is organized in the `src/audio/` module.

It provides background music, gameplay sound effects, and independent volume controls.

## 10.1 Audio Manager

The `AudioManager` is the component responsible for coordinating audio playback.

It is initialized during application startup and made available to the relevant game systems.

Its responsibilities include:

- Managing background music playback.
- Playing sound effects in response to game events.
- Controlling music volume.
- Controlling sound effects volume.
- Starting and stopping music according to the active application context.

The audio system is integrated with both application navigation and gameplay events.

## 10.2 Audio Resources

The audio assets are stored in `assets/audio/`.

| File | Audio Category | Trigger |
|---|---|---|
| `music.ogg` | Background Music | Menu and presentation screens. |
| `wall.ogg` | Sound Effect | Ball collision with the upper or lower boundary. |
| `paddle.ogg` | Sound Effect | Ball collision with either paddle. |
| `brick.ogg` | Sound Effect | A point is scored by either side. |
| `victory.ogg` | Sound Effect | Player wins the match. |
| `game_over.ogg` | Sound Effect | CPU wins the match. |

The audio resources use the OGG format.

## 10.3 Sound Effect Playback

Sound effects are triggered by gameplay events.

The gameplay controller and collision logic identify the relevant event and request the corresponding sound effect from the audio system.

This connects audio feedback to actual gameplay events rather than relying on continuous playback.

## 10.4 Background Music Playback

The background music uses `music.ogg` and plays in a loop during selected application states.

| Application State | Music Behavior |
|---|---|
| Splash Screen | Playing |
| Main Menu | Playing |
| Difficulty Selection | Playing |
| Settings from Main Menu | Playing |
| Credits | Playing |
| Gameplay | Stopped |
| Pause Menu | Stopped |
| Game Over | Stopped |
| Settings from Pause Menu | Stopped |

The music behavior depends on the application context.

When Settings is opened from the Pause Menu, the match remains paused and the background music stays stopped.

## 10.5 Independent Volume Controls

The audio system maintains separate volume settings for sound effects and background music.

| Setting | Default | Minimum | Maximum | Adjustment Step |
|---|---:|---:|---:|---:|
| Sound Effects | 100% | 0% | 100% | 5% |
| Background Music | 100% | 0% | 100% | 5% |

The player can adjust these settings independently.

Changing one category does not directly change the configured volume of the other.

## 10.6 Runtime Volume Adjustment

The Settings screen provides keyboard-based volume adjustment.

| Key | Action |
|---|---|
| Up / Down | Select an audio setting. |
| Left | Decrease selected volume by 5%. |
| Right | Increase selected volume by 5%. |
| Esc | Return to the previous screen. |

Volume changes are applied during runtime.

The player does not need to restart the game for the new levels to take effect.

## 10.7 Audio System Integration

The audio architecture connects three main areas:

1. **Application states:** Determine when background music should play or stop.
2. **Gameplay events:** Trigger collision, scoring, and match-result sound effects.
3. **Settings:** Control the independent music and sound effect volume levels.

This organization keeps audio behavior consistent across the different application contexts.

---

# 11. Graphics & Rendering Architecture

The graphics system is organized in `src/graphics/` and is responsible for the game's virtual rendering pipeline and final frame presentation.

It uses Macroquad's rendering functionality to maintain a consistent 800×600 presentation.

## 11.1 Virtual Resolution

The game uses a fixed virtual resolution of 800×600 pixels.

| Property | Configuration |
|---|---|
| Virtual Width | 800 pixels |
| Virtual Height | 600 pixels |
| Aspect Ratio | 4:3 |
| Window Resizing | Disabled |
| High-DPI Support | Disabled |
| Window Title | Pong |

The virtual resolution provides a consistent coordinate space for gameplay objects and interface elements.

## 11.2 Render Target

The graphics system creates an intermediate render target through `create_render_target()`.

The game draws its content to this target using the virtual camera.

This separates internal game rendering from presentation in the application window.

The render target uses nearest-neighbor texture filtering to preserve sharp visual edges.

## 11.3 Viewport Calculation

The `calculate_viewport()` function calculates the presentation area for the virtual render target.

Its purpose is to preserve the original 4:3 aspect ratio when presenting the game inside the available window dimensions.

The viewport is centered within the presentation area.

If the available area has a different aspect ratio, unused regions remain visible around the viewport rather than stretching the game image.

## 11.4 Frame Presentation

The `present_frame()` function is responsible for displaying the rendered texture in the application window.

Its presentation process includes:

1. Clearing the application window with black.
2. Drawing the virtual render target texture.
3. Positioning the texture inside the calculated viewport.
4. Preserving the virtual resolution's aspect ratio.

This ensures that the game maintains consistent proportions during presentation.

## 11.5 Texture Filtering

The project uses `FilterMode::Nearest` for the virtual render target and selected visual assets.

Nearest-neighbor filtering avoids smoothing between adjacent pixels.

This preserves the sharp edges required by the game's monochromatic, pixel-inspired visual direction.

## 11.6 Rendering Pipeline Summary

```text
Active Game State
       |
       v
State Draw Logic
       |
       v
Virtual Camera
       |
       v
800 x 600 Render Target
       |
       v
Viewport Calculation
       |
       v
Frame Presentation
       |
       v
Application Window
```

The graphics module centralizes the rendering presentation process, while individual game states remain responsible for drawing their own screen content.

---

## 12.1 Configuration Module

The `src/config/` module groups configuration-related code separately from the application states and gameplay components.

This separation helps keep configuration definitions accessible without mixing them directly into unrelated systems.

The project also uses dedicated gameplay configuration structures, such as `CpuDifficultyConfig`, to represent the selected CPU behavior profile.

## 12.2 Gameplay Configuration

The gameplay system uses predefined configuration values for movement, difficulty, and match progression.

Important values include:

| Configuration | Value |
|---|---:|
| Virtual Resolution | 800 × 600 |
| Player Paddle Speed | 360 px/s |
| Easy CPU Speed | 240 px/s |
| Normal CPU Speed | 320 px/s |
| Hard CPU Speed | 400 px/s |
| Initial Ball Speed | 200 px/s |
| Maximum Ball Speed | 440 px/s |
| Winning Score | 5 points |
| Next-Rally Countdown | 3 seconds |
| Collision Substep Limit | 2 pixels per axis |
| Scoring Boundary Margin | 32 pixels |

These values define the main gameplay parameters and contribute to consistent behavior across the match.

## 12.3 Audio Resource Management

Audio files are stored separately from Rust source code.

The `assets/audio/` directory contains the background music and sound effects:

```text
assets/
└── audio/
    ├── music.ogg
    ├── wall.ogg
    ├── paddle.ogg
    ├── brick.ogg
    ├── victory.ogg
    └── game_over.ogg
```

The audio system accesses these resources for background playback and event-based sound effects.

## 12.4 Visual Resource Management

Visual resources are kept separate from gameplay logic.

The application initializes the visual resources required by the interface and rendering system, including textures and fonts.

The game uses the Press Start 2P typeface for its interface and follows a monochromatic visual presentation.

The graphics system handles the rendering configuration, while the individual states and gameplay components use the available visual resources to draw their content.

## 12.5 Dependency and Package Management

The project uses Cargo to manage external dependencies and build configuration.

The main package files are:

| File | Responsibility |
|---|---|
| `Cargo.toml` | Defines package metadata, dependencies, and build configuration. |
| `Cargo.lock` | Records the resolved dependency versions. |

Macroquad provides the game framework and rendering functionality, while Rodio provides audio playback.

## 12.6 Separation of Responsibilities

The project follows a modular separation between configuration, resources, and runtime systems.

| Area | Responsibility |
|---|---|
| `config/` | Configuration-related definitions. |
| `assets/` | External audio and visual resources. |
| `audio/` | Audio playback and volume management. |
| `graphics/` | Rendering configuration and frame presentation. |
| `game/` | Gameplay components and match logic. |
| `states/` | Application screens and navigation behavior. |
| `core/` | Shared application systems and state management. |

This structure keeps external resources and configuration concerns separate from the systems that execute gameplay.

---

# Technical Architecture Summary

The project uses a modular Rust architecture built around Macroquad and Rodio.

The application-level state manager coordinates screen navigation, while the gameplay controller manages the internal match systems.

The main technical areas are:

- **Application Architecture:** Finite state machine and centralized state transitions.
- **Execution Flow:** Asynchronous main loop with separate update, rendering, and presentation stages.
- **Gameplay:** Dedicated components for ball, paddles, score, CPU behavior, and round progression.
- **Physics:** Delta-time movement, collision response, and substep collision handling.
- **CPU Opponent:** Rule-based behavior with three configurable difficulty profiles.
- **Audio:** Background music, event-based sound effects, and independent volume controls.
- **Graphics:** Virtual rendering, centered viewport calculation, and nearest-neighbor filtering.
- **Configuration:** Dedicated configuration module and external resource organization.

The architecture was designed to keep the project compact while maintaining clear responsibilities between application management, gameplay systems, audio, graphics, and resources.

The result is a completed single-player Pong implementation with a structured codebase and independently organized technical systems.