# Pong — A Solo Game
## Game Design Document (GDD)

**Document Version:** 1.0  
**Project Status:** Completed  
**Document Type:** Retrospective Game Design Document  
**Genre:** 2D Arcade / Sports  
**Game Mode:** Single-player vs CPU  
**Target Platform:** PC

---

# 1. Game Overview & High Concept

## 1.1 High Concept

**Pong — A Solo Game** is a minimalist, single-player arcade experience that recreates the classic Pong formula while emphasizing responsive gameplay, progressively increasing challenge, and rule-based CPU behavior.

The project serves as an engineering-focused game development implementation, combining real-time physics, collision response, adaptive gameplay difficulty, state management, and audio feedback within a compact 2D arcade experience.

## 1.2 Elevator Pitch

A minimalist Pong experience where players challenge a CPU opponent through increasingly demanding rallies, combining classic arcade mechanics with carefully implemented physics, responsive controls, and configurable difficulty.

## 1.3 Project Vision

The vision is to preserve the simplicity and accessibility of classic Pong while using the project to explore practical gameplay engineering.

Every system contributes to a focused arcade experience:

- Predictable and responsive player controls.
- Consistent ball movement and collision behavior.
- A CPU opponent with distinct difficulty profiles.
- Increasing gameplay intensity through ball-speed progression.
- Clear visual and audio feedback.
- Straightforward navigation and configurable settings.

## 1.4 Genre & Game Format

| Property | Specification |
|---|---|
| Primary Genre | 2D Arcade |
| Secondary Genre | Sports |
| Game Mode | Single-player |
| Opponent | CPU-controlled paddle |
| Session Structure | Score-based arcade matches |
| Input Method | Keyboard |
| Target Platform | PC |
| Presentation | 2D monochrome |
| Virtual Resolution | 800 × 600 |
| Aspect Ratio | 4:3 |

## 1.5 Target Audience

The game is designed for:

- Players who enjoy classic arcade experiences.
- Casual players looking for short, accessible matches.
- Players interested in score-based challenges.
- Users who appreciate minimalist visual design and straightforward controls.

## 1.6 Design Pillars

### Pillar 1 — Responsive Gameplay

Player input and paddle movement should feel direct and predictable. Gameplay must remain responsive across different frame rates.

### Pillar 2 — Consistent Physics

Ball movement, paddle collisions, wall rebounds, and speed progression should produce consistent and understandable results.

### Pillar 3 — Progressive Challenge

The CPU opponent and ball-speed progression should create increasing gameplay pressure while preserving the core simplicity of Pong.

### Pillar 4 — Minimalist Presentation

The interface, monochrome visuals, typography, and audio feedback should reinforce the classic arcade identity without distracting from gameplay.

## 1.7 Game DNA & Design References

The project takes inspiration from the classic arcade design principles established by **Pong**.

| Reference | Design Principle |
|---|---|
| Original Pong | Simple paddle-and-ball gameplay, score-based competition, immediate player feedback |
| Classic Arcade Games | Short sessions, clear objectives, increasing challenge, replayability |
| Minimalist Game Design | Reduced visual complexity, readable interfaces, focus on core mechanics |

These references establish the project's design direction. The implementation focuses on adapting the classic formula into a self-contained single-player experience.

---

# 2. Core Gameplay & Game Loop

## 2.1 Core Gameplay

The core gameplay is based on the classic Pong formula: the player controls a paddle to return a ball toward the CPU opponent while attempting to score points.

The match takes place on a two-dimensional playfield. The player controls the left paddle, while the CPU controls the right paddle.

The main gameplay objectives are:

- Keep the ball in play by returning it with the paddle.
- Direct the ball toward the opponent's side.
- Score points when the opponent fails to return the ball.
- Adapt to increasing ball speed during longer rallies.
- Compete against the CPU at the selected difficulty level.

## 2.2 Player Actions

The player can perform the following actions during a match:

| Action | Description |
|---|---|
| Move Up | Move the player's paddle upward. |
| Move Down | Move the player's paddle downward. |
| Serve | Launch the ball to begin or resume a rally. |
| Pause | Open the pause menu during gameplay. |

Player movement is restricted to the vertical boundaries of the playfield.

## 2.3 Match Structure

A match follows a simple score-based structure:

1. The player enters the gameplay state.
2. The player serves the ball.
3. The player and CPU exchange paddle returns.
4. The ball continues moving until one side fails to return it.
5. The corresponding score is updated.
6. The next rally begins.
7. The match continues until the game reaches its game-over condition.

## 2.3.1 Match End Condition

The match ends when either the player or the CPU reaches **5 points**. The game then transitions to the Game Over state, displaying the match result.

## 2.4 Rally Flow

A rally is the continuous exchange of ball returns between the player and the CPU.

During a rally:

- The ball moves across the playfield.
- The ball rebounds when it collides with the top or bottom boundaries.
- Paddle collisions return the ball toward the opposite side.
- Each paddle hit contributes to the rally's hit count.
- Ball speed increases according to the hit-count progression.

A rally ends when the ball passes the scoring boundary on either side of the playfield.

## 2.5 Ball Speed Progression

The game increases ball speed as a rally continues, creating progressively greater pressure on both sides.

| Paddle Hits | Ball Speed |
|---:|---:|
| 0–2 | 220 px/s |
| 3–5 | 280 px/s |
| 6–8 | 350 px/s |
| 9 or more | 420 px/s |

The ball speed is capped at **440 px/s**.

This progression rewards sustained rallies while making later exchanges more demanding.

## 2.6 CPU Difficulty

Before starting a match, the player selects one of three CPU difficulty levels.

| Difficulty | CPU Movement Speed | Reaction Factor | Tracking Margin |
|---|---:|---:|---:|
| Easy | 240 | 0.30 | ±24 |
| Normal | 320 | 0.18 | ±10 |
| Hard | 400 | 0.12 | ±6 |

The CPU uses rule-based movement to track the ball. Its behavior is designed to provide different levels of challenge without relying on complex predictive or learning-based systems.

## 2.7 Game Loop Summary

The gameplay loop can be summarized as:

**Serve → Rally → Paddle Collision → Speed Progression → Point Scored → Next Rally**

This loop repeats throughout the match, keeping the experience focused on timing, positioning, and consistent paddle control.

---

# 3. Game States & Navigation Flow

## 3.1 Initial Navigation

When the game starts, it enters the Splash Screen state.

The player must press **Enter** to continue to the Main Menu.

### Initial Flow

**Game Launch → Splash Screen → Press Enter → Main Menu**

The Splash Screen serves as the initial presentation screen before the player accesses the main game menu.

---

## 3.2 Main Menu Navigation

The Main Menu provides access to the game's primary navigation options.

The menu contains four options in the following order:

| Order | Menu Option | Description |
|---:|---|---|
| 1 | Play Game | Opens the difficulty selection screen before gameplay. |
| 2 | Settings | Opens the settings screen to configure game audio. |
| 3 | Credits | Opens the credits screen displaying project information. |
| 4 | Exit | Closes the game. |

### Menu Controls

The player navigates through the menu using the keyboard:

- **Up / Down:** Move the menu selection.
- **Enter:** Confirm the selected option.
- **Esc:** Cancel or return to the previous screen where applicable.

### Main Menu Flow

**Main Menu → Play Game → Difficulty Selection**

**Main Menu → Settings → Settings Screen**

**Main Menu → Credits → Credits Screen**

**Main Menu → Exit → Game Exit**

---
## 3.3 Difficulty Selection

After selecting **Play Game** from the Main Menu, the player enters the Difficulty Selection screen.

The screen provides three CPU difficulty options in the following order:

| Order | Difficulty | Description |
|---:|---|---|
| 1 | Easy | Lower CPU movement speed and a more forgiving reaction profile. |
| 2 | Normal | Balanced CPU movement and reaction behavior. |
| 3 | Hard | Higher CPU movement speed and a more demanding reaction profile. |

### Difficulty Selection Controls

The player navigates the available difficulty options using the keyboard:

- **Up / Down:** Navigate between difficulty options.
- **Enter:** Confirm the selected difficulty.
- **Esc:** Return to the Main Menu.

### Difficulty Selection Flow

**Main Menu → Play Game → Difficulty Selection → Select Difficulty → Gameplay**

The selected difficulty determines the CPU opponent's movement profile during the match.

---

## 3.4 Pause Menu & Gameplay Navigation

During gameplay, pressing **Esc** opens a pause modal box titled **Paused**.

When the pause modal appears, the game simulation is paused, preserving the current match state until the player selects an option.

### Pause Menu Options

The pause modal contains four options in the following order:

| Order | Option | Description |
|---:|---|---|
| 1 | Resume Game | Closes the pause modal and resumes the match from the point where it was paused. |
| 2 | Retry | Restarts the current match from the beginning, resetting both the player's and CPU's scores. |
| 3 | Settings | Opens the Settings screen, allowing the player to adjust music and sound effects volume. |
| 4 | Main Menu | Returns the player to the Main Menu. |

### Pause Menu Controls

- **Up / Down:** Navigate between pause menu options.
- **Enter:** Confirm the selected option.
- **Esc:** Close the pause modal and resume the match.

### Pause Navigation Flow

**Gameplay → Press Esc → Paused Modal**

From the pause modal:

- **Resume Game → Gameplay (resume current match)**
- **Retry → Gameplay (new match, scores reset)**
- **Settings → Settings Screen**
- **Main Menu → Main Menu**


### Returning from Settings During a Paused Match

When the player opens Settings from the Pause Menu, the match remains paused.

Pressing **Esc** while in the Settings screen returns the player to the Pause Menu.

The player can then choose to resume the current match, retry, or return to the Main Menu.

**Navigation Flow:**

**Paused Modal → Settings → Press Esc → Paused Modal**

---

## 3.5 Game Over State

The Game Over state is triggered when either the player or the CPU reaches **5 points**.

The game displays a modal box with the match result and navigation options.

### 3.5.1 Player Victory

When the player reaches 5 points before the CPU, a modal box appears with the title:

**You Win!**

Below the title, the modal displays the final score in the following format:

**Player Score × CPU Score**

The modal provides two options in the following order:

| Order | Option | Description |
|---:|---|---|
| 1 | Play Again | Starts a new match against the CPU, resetting both scores to zero. |
| 2 | Main Menu | Returns the player to the Main Menu. |

### Player Victory Flow

**Gameplay → Player Reaches 5 Points → You Win! Modal**

From the victory modal:

- **Play Again → New Gameplay Session**
- **Main Menu → Main Menu**

---

### 3.5.2 Player Defeat

When the CPU reaches 5 points before the player, a modal box appears with the title:

**You Lose!**

Below the title, the modal displays the final score in the following format:

**Player Score × CPU Score**

The modal provides two options in the following order:

| Order | Option | Description |
|---:|---|---|
| 1 | Play Again | Starts a new match against the CPU, resetting both scores to zero. |
| 2 | Main Menu | Returns the player to the Main Menu. |

### Player Defeat Flow

**Gameplay → CPU Reaches 5 Points → You Lose! Modal**

From the defeat modal:

- **Play Again → New Gameplay Session**
- **Main Menu → Main Menu**

### 3.5.3 Game Over Summary

The Game Over modal communicates the match result based on which side reaches 5 points first.

| Match Result | Modal Title | Available Options |
|---|---|---|
| Player reaches 5 points | You Win! | Play Again, Main Menu |
| CPU reaches 5 points | You Lose! | Play Again, Main Menu |

Both outcomes display the final score and provide the same navigation options.

---

## 3.6 Settings Navigation

The Settings screen can be accessed from two different locations: the Main Menu and the Pause Menu.

It allows the player to configure the volume levels of background music and sound effects.

### 3.6.1 Settings Access from Main Menu

When the player selects **Settings** from the Main Menu, the game transitions to the Settings screen.

Pressing **Esc** returns the player to the Main Menu.

**Navigation Flow:**

**Main Menu → Settings → Press Esc → Main Menu**

### 3.6.2 Settings Access from Pause Menu

When the player selects **Settings** from the Pause Menu, the game transitions to the Settings screen while the current match remains paused.

Pressing **Esc** returns the player to the Pause Menu.

**Navigation Flow:**

**Gameplay → Pause Menu → Settings → Press Esc → Pause Menu**

The current match remains paused until the player explicitly selects **Resume Game**.

### 3.6.3 Settings Navigation Summary

| Entry Point | Action | Return Destination |
|---|---|---|
| Main Menu | Select Settings | Main Menu |
| Pause Menu | Select Settings | Pause Menu |

The Settings screen preserves its navigation context, returning the player to the menu from which it was opened.

---

## 3.7 Credits Navigation

The Credits screen is accessible through the **Credits** option in the Main Menu.

It displays information about the project and its development.

Pressing **Esc** while on the Credits screen returns the player to the Main Menu.

### Credits Navigation Flow

**Main Menu → Credits → Press Esc → Main Menu**

---

# 4. Controls & Input System

## 4.1 Global Keyboard Controls

The game uses keyboard input as its primary interaction method.

The following keys provide consistent navigation across the game's menu screens:

| Key | Action | Description |
|---|---|---|
| Up | Navigate Up | Moves the current menu selection upward. |
| Down | Navigate Down | Moves the current menu selection downward. |
| Enter | Confirm Selection | Confirms the currently selected menu option. |
| Esc | Back / Cancel | Returns to the previous screen or closes the current modal, depending on the game state. |

These controls are used consistently across the following screens:

- Main Menu
- Difficulty Selection
- Pause Menu
- Settings
- Credits

The Esc key also provides context-sensitive navigation, allowing the player to return to the appropriate previous screen.

---

## 4.2 Gameplay Controls

During gameplay, the player uses the keyboard to control the paddle and interact with the match.

### Player Controls

| Key | Action | Description |
|---|---|---|
| Up | Move Paddle Up | Moves the player's paddle upward. |
| Down | Move Paddle Down | Moves the player's paddle downward. |
| Esc | Pause Game | Opens the Pause Menu and pauses the current match. |

### Automatic Ball Serve

The game uses an automatic ball serve system. The player does not need to press a key to serve the ball.

The serve behavior follows two scenarios:

**Initial Match Start**

When a new match begins, the ball starts moving automatically.

**After a Point Is Scored**

After a point is scored:

1. The game starts a 3-second countdown.
2. The countdown runs while the next rally is prepared.
3. When the countdown finishes, the ball is served automatically.

This system keeps the match flow continuous without requiring additional player input to restart each rally.

---

## 4.3 Settings Controls

The Settings screen provides two independent audio volume controls:

1. Sound Effects
2. Background Music

Both volume settings are initialized to **100%** by default.

### Volume Configuration

| Property | Specification |
|---|---|
| Minimum Volume | 0% |
| Maximum Volume | 100% |
| Default Volume | 100% |
| Adjustment Step | 5% |
| Sound Effects | Independent volume control |
| Background Music | Independent volume control |

### Settings Keyboard Controls

The player uses the keyboard to navigate and adjust the audio settings.

| Key | Action | Description |
|---|---|---|
| Up | Navigate Up | Selects the previous settings option. |
| Down | Navigate Down | Selects the next settings option. |
| Left | Decrease Volume | Decreases the selected volume by 5%. |
| Right | Increase Volume | Increases the selected volume by 5%. |
| Esc | Back | Returns to the previous screen. |

### Volume Adjustment Behavior

The player first selects either **Sound Effects** or **Background Music** using the Up and Down keys.

The Left and Right keys then adjust only the currently selected volume:

- **Left:** Decreases the selected volume by 5%.
- **Right:** Increases the selected volume by 5%.

Volume adjustments are restricted to the range of 0% to 100%.

Each audio setting operates independently, allowing the player to configure music and sound effects separately.

---

## 4.4 Input System Summary

The game uses a keyboard-based input system to handle menu navigation, gameplay actions, and audio configuration.

The following table summarizes all implemented keyboard controls.

### Complete Keyboard Reference

| Key | Context | Action |
|---|---|---|
| Up | Menus | Navigate to the previous option. |
| Down | Menus | Navigate to the next option. |
| Enter | Menus | Confirm the selected option. |
| Esc | Menus | Return to the previous screen or close the current modal. |
| Up | Gameplay | Move the player's paddle upward. |
| Down | Gameplay | Move the player's paddle downward. |
| Esc | Gameplay | Pause the current match and open the Pause Menu. |
| Up | Settings | Select the previous setting. |
| Down | Settings | Select the next setting. |
| Left | Settings | Decrease the selected volume by 5%. |
| Right | Settings | Increase the selected volume by 5%. |

### Input System Characteristics

The input system follows these design principles:

- **Keyboard-Only Interaction:** All player interactions are performed through keyboard input.
- **Context-Sensitive Controls:** The same key may perform different actions depending on the current game state.
- **Consistent Menu Navigation:** Up, Down, and Enter provide consistent navigation and selection behavior.
- **Independent Audio Configuration:** Left and Right adjust only the currently selected audio setting.
- **Automatic Ball Serve:** The ball starts moving automatically at the beginning of a match and after the 3-second countdown following a scored point.

### Input System Limitations

The current implementation is designed around keyboard input. Gamepad and controller support are not part of the current project scope.

---

# 5. User Interface & Visual Design

## 5.1 Visual Identity & Art Direction

The game follows a minimalist monochromatic visual direction inspired by classic 1-bit pixel art and retro arcade aesthetics.

Its visual identity prioritizes simplicity, contrast, readability, and a strong focus on gameplay elements.

### Color Palette

The game uses exclusively two colors:

| Color | Usage |
|---|---|
| Black | Backgrounds and dark visual areas. |
| White | Gameplay objects, text, interface elements, and visual highlights. |

No grayscale tones or additional colors are used.

### Art Direction Principles

The visual direction follows four main principles:

- **Monochromatic Design:** Strict use of black and white throughout the game.
- **High Contrast:** Clear separation between gameplay objects and backgrounds.
- **Minimalism:** Reduced visual complexity to keep attention on the match.
- **Retro Inspiration:** Visual references to classic 1-bit arcade games.

This approach creates a consistent visual identity across menus, gameplay, and interface elements.

---

## 5.2 Display Resolution & Screen Layout

The game uses a fixed window configuration and a virtual rendering resolution to maintain a consistent visual presentation.

### Display Specifications

| Property | Configuration |
|---|---|
| Window Resolution | 800 × 600 pixels |
| Virtual Resolution | 800 × 600 pixels |
| Aspect Ratio | 4:3 |
| Window Resizing | Disabled |
| High-DPI Support | Disabled |
| Window Title | Pong |

### Virtual Rendering System

The game renders its visual content to an intermediate render target using the configured virtual resolution.

The rendered texture is then presented on the application window through a viewport calculation system.

This approach separates the internal rendering resolution from the final frame presentation.

### Aspect Ratio Preservation

The rendering system calculates the viewport dimensions based on the relationship between the window aspect ratio and the virtual 4:3 aspect ratio.

If the available presentation area has a different aspect ratio, the viewport is centered while preserving the original proportions.

Any unused areas are filled with black, avoiding image distortion.

### Texture Filtering

The game uses **Nearest-Neighbor Filtering** (`FilterMode::Nearest`) for its render target and selected visual assets.

This filtering method preserves sharp pixel edges and supports the project's retro-inspired visual identity.

---

### 5.3 Typography

The game uses the **Press Start 2P** typeface throughout its interface, maintaining a consistent retro arcade visual identity.

The font is used across all in-game text elements, including:

- Main and pause menus.
- Difficulty selection.
- Player and CPU scores.
- Gameplay messages and countdowns.
- Game Over screens.
- Credits and settings.
- Modal windows and confirmation prompts.

Its pixel-inspired design reinforces the classic arcade aesthetic and complements the game's monochromatic visual direction.

---

### 5.4 Layout & Interface Elements

The game's interface follows a centered and minimalist layout, keeping visual elements organized within the 800×600 virtual resolution.

The presentation uses a consistent monochromatic style, with black backgrounds, white interface elements, and pixel-inspired typography.

**Screen Layouts**

- **Splash Screen:** Displays the game logo, a paddle-and-ball illustration, and the "PRESS ENTER" prompt.
- **Main Menu:** Presents the game title and the main navigation options: Play Game, Settings, Credits, and Exit.
- **Difficulty Selection:** Displays the available CPU difficulty levels: Easy, Normal, and Hard.
- **Gameplay:** The playfield is centered on the screen. It contains two paddles, the ball, a central dotted divider, the playfield boundaries, and the player and CPU scores at the top.
- **Pause Menu:** Displays a centered modal overlay titled "Paused", with Resume Game, Retry, Settings, and Main Menu options.
- **Game Over:** Displays a centered result modal indicating either "You Win!" or "You Lose!", the final score, and the available navigation options.
- **Settings:** Displays two independent volume controls: Sound Effects and Background Music. Each option has a horizontal volume indicator and a percentage value. A selection marker identifies the currently selected option, and an "ESC - BACK" prompt indicates how to return.
- **Credits:** Displays the game's title and development credits, followed by sections for the technology stack, tools, assets, credits, portfolio links, and a closing message.

**Shared Settings Interface**

The same Settings screen is used whether accessed from the Main Menu or from the Pause Menu during gameplay. Its appearance and controls remain consistent in both contexts. The previous screen determines where the player returns after pressing Esc.

**Exit Behavior**

The Exit option is available in the Main Menu. Selecting it closes the game application directly, without displaying an additional confirmation screen.

**Interface Design Principles**

- Centered composition and consistent spacing.
- Clear separation between gameplay elements and menu overlays.
- Minimal visual elements to keep attention on the match.
- Consistent typography, borders, and monochromatic contrast across screens.
- Reusable interface layouts across different navigation contexts.

The screen flow illustrates the transitions between the main navigation, difficulty selection, gameplay, pause, settings, credits, and match completion states.

---

# 6. Sound Effects

## 6.1 Sound Effects

The game uses individual sound effects to provide audio feedback for important gameplay events.

| Audio File | Trigger Event |
|---|---|
| `wall.ogg` | The ball collides with the upper or lower playfield boundaries. |
| `paddle.ogg` | The ball collides with either the player or CPU paddle. |
| `brick.ogg` | Either the player or CPU scores a point. |
| `victory.ogg` | The player wins the match. |
| `game_over.ogg` | The player loses the match. |

These sound effects help communicate collisions, scoring events, and match outcomes to the player.

---

## 6.2 Background Music

The game uses `music.ogg` as its background music track. It plays continuously in a loop during the following states:

- Splash Screen
- Main Menu
- Difficulty Selection
- Settings (when accessed from the Main Menu)
- Credits

**Music Playback Rules**

- Background music starts during the initial presentation and continues across the supported menu screens.
- Music playback stops when entering Gameplay.
- Music remains stopped during the Pause Menu and Game Over screens.
- When Settings is accessed from the Pause Menu, background music remains stopped.
- The same music track is reused across all supported screens.

These rules maintain a consistent audio atmosphere during navigation while keeping gameplay focused on sound effects and match feedback.

---

## 6.3 Audio Settings & Volume Control

The game provides independent volume controls for Sound Effects and Background Music.

**Volume Configuration**

| Setting | Default | Minimum | Maximum | Adjustment Step |
|---|---:|---:|---:|---:|
| Sound Effects | 100% | 0% | 100% | 5% |
| Background Music | 100% | 0% | 100% | 5% |

**Volume Adjustment Behavior**

- The player can select either Sound Effects or Background Music in the Settings screen.
- Left Arrow decreases the selected volume by 5%.
- Right Arrow increases the selected volume by 5%.
- Volume changes are applied immediately during runtime.
- No game restart is required to apply new volume levels.
- Both audio categories can be configured independently.

The Settings screen displays each volume level using a horizontal visual indicator and a percentage value, providing immediate feedback when adjustments are made.

---

# 7 — Technical Architecture & Code Structure

## 7.1 Project Structure

The project uses a modular Rust source structure, separating the application entry point from the individual game states.

**Source Directory**

```text
src/
├── main.rs
└── states/
    ├── mod.rs
    ├── splash_screen.rs
    ├── main_menu.rs
    ├── difficulty_select.rs
    ├── gameplay.rs
    ├── pause_menu.rs
    ├── game_over_menu.rs
    ├── settings.rs
    └── credits.rs
```

**Main Components**

- **`main.rs`** — Application entry point, responsible for starting the game.
- **`states/`** — Contains the modules that implement the game's different screens and states.
- **`states/mod.rs`** — Declares and organizes the state modules.
- **Individual state modules** — Separate the implementation of the Splash Screen, Main Menu, Difficulty Selection, Gameplay, Pause Menu, Game Over, Settings, and Credits.

This organization keeps the different game screens separated into dedicated modules, making the source code easier to navigate and maintain.

---

## 7.2 Game State Architecture

The game uses a finite state machine (FSM) to manage its screens and control navigation throughout the application.

**GameState Enum**

The `GameState` enum defines the nine possible application states:

| State | Description |
|---|---|
| `SplashScreen` | Initial screen displayed when the game starts. |
| `MainMenu` | Main navigation menu. |
| `DifficultySelect` | CPU difficulty selection screen. |
| `Options` | Audio settings screen. |
| `Credits` | Development credits screen. |
| `Gameplay` | Active match. |
| `PauseMenu` | Pause menu displayed during a match. |
| `GameOver` | Match result screen. |
| `Quit` | Application termination state. |

**StateManager**

The `StateManager` is responsible for storing the current game state and controlling state transitions.

Its implementation provides three main elements:

- **Initialization (`new`)** — Creates the manager with `SplashScreen` as the initial state.
- **Current State (`current`)** — Returns the currently active state.
- **State Transition (`change`)** — Checks whether a requested transition is allowed before updating the current state.

**Transition Validation**

The `change` method uses Rust's `matches!` macro to compare the current state and requested destination against an explicit list of permitted transitions.

If the transition is valid, the manager updates the current state and returns `true`. Otherwise, the current state remains unchanged and the method returns `false`.

This approach prevents unsupported navigation paths and centralizes transition validation.

**Update and Rendering Flow**

The main application loop in `main.rs` uses two `match` expressions:

1. **State Update:** Executes the update logic associated with the current state and processes user input and state transitions.
2. **State Rendering:** Calls the drawing logic associated with the current state.

This separation keeps state-specific behavior organized while allowing the main loop to coordinate the application.

**Unit Testing**

The state manager includes five unit tests:

- Verifies that the application starts at `SplashScreen`.
- Verifies that valid transitions are accepted.
- Verifies that invalid transitions are rejected without changing the current state.
- Verifies the Gameplay → PauseMenu → Gameplay transition sequence.
- Verifies transitions involving Gameplay and GameOver, including returning to the Main Menu.

These tests help ensure that the navigation system behaves consistently.

---

## 7.3 Main Game Loop & Execution Flow

The application uses Macroquad's asynchronous main loop to coordinate game updates, state transitions, rendering, and frame presentation.

**Application Initialization**

Before entering the main loop, `main.rs` performs the following operations:

1. Configures the application window.
2. Creates the virtual render target and camera.
3. Loads visual assets, textures, and fonts.
4. Initializes the audio manager and starts background music.
5. Creates the game state manager and initializes the screen components.
6. Prepares gameplay-related resources, including the selected CPU difficulty configuration.

**Main Game Loop**

The main loop runs continuously until the application reaches the `Quit` state.

Each iteration follows three main stages:

1. **State Update:** A `match` expression checks the current `GameState` and executes the corresponding update logic.
2. **Virtual Rendering:** The game switches to the virtual camera, clears the render target, and draws the current screen.
3. **Frame Presentation:** The rendered texture is displayed in the application window, followed by `next_frame().await` to yield control to Macroquad before the next frame.

**Rendering Pipeline**

The graphics module provides three main functions:

- **`create_render_target()`** — Creates a virtual render target using the configured 800×600 resolution and nearest-neighbor texture filtering.
- **`calculate_viewport()`** — Calculates a centered viewport that preserves the original 4:3 aspect ratio within the available window dimensions.
- **`present_frame()`** — Clears the window with a black background and draws the virtual render target texture inside the calculated viewport.

**Resolution and Scaling**

The game uses a fixed virtual resolution of 800×600 pixels. The viewport calculation preserves the 4:3 aspect ratio when presenting the rendered image at different window dimensions.

Unused areas of the window remain black, preventing image distortion and maintaining consistent visual proportions.

The nearest-neighbor filtering preserves the pixel-inspired appearance of the game's visual assets.

---

## 7.4 Gameplay Architecture

The gameplay system is organized around the `Gameplay` struct, which coordinates the main components and manages the active match.

**Gameplay Components**

The `Gameplay` struct contains the following components:

- **`Ball`** — Handles ball movement, collision detection, and point detection.
- **`Paddle`** — Represents the player and CPU paddles, including their movement and positioning.
- **`Score`** — Tracks the player and CPU scores.
- **`RoundState`** — Controls the current phase of the round.
- **`CpuDifficultyConfig`** — Provides the CPU movement speed, reaction time, and error margin.
- **`AudioManager`** — Provides audio feedback for gameplay events.

**Round State Management**

The gameplay system uses three round states:

| State | Behavior |
|---|---|
| `Playing` | Updates the player paddle, CPU paddle, and ball. |
| `Countdown` | Runs a three-second countdown before automatically launching the ball. |
| `MatchOver` | Stops gameplay updates after the match has ended. |

**Update Flow**

The `update()` method delegates execution according to the current `RoundState`.

During active gameplay, the player paddle, CPU opponent, and ball are updated. Collision events trigger their corresponding sound effects, while scoring events are processed by the score management logic.

**CPU Opponent**

The CPU movement is controlled by `CpuDifficultyConfig`. Its behavior is updated when the ball is on the CPU side of the playfield and moving toward the CPU paddle.

The reaction timer determines when the CPU recalculates its target position. A configurable error margin introduces variation into its targeting behavior.

**Round and Match Management**

When a point is scored, the system updates the corresponding score and checks whether either side has reached the match-winning score.

If the match is not over, the ball and paddles are reset, the serving direction alternates, and a three-second countdown begins.

When the match ends, the round state changes to `MatchOver`, and the appropriate victory or defeat sound is played.

**Rendering**

The `draw()` method coordinates the gameplay presentation:

- Background rendering.
- Player and CPU paddle rendering.
- Ball rendering.
- Score display.
- Countdown display when applicable.

This structure keeps match management, gameplay components, and presentation organized within a dedicated gameplay module.

---

## 7.5 Ball Physics & Collision System

The ball system is implemented in `src/game/ball.rs` and is responsible for movement, collision detection, collision response, speed progression, and scoring detection.

**Movement System**

The ball uses a position vector and a velocity vector to calculate its movement based on the frame delta time provided by Macroquad.

Its initial speed is 200 pixels per second, and its initial position is centered within the gameplay area.

**Collision Detection**

The system detects collisions with:

- **Playfield boundaries:** The ball rebounds when reaching the upper or lower collision limits.
- **Player paddle:** Detects overlap with the player's paddle.
- **CPU paddle:** Detects overlap with the CPU paddle.

Paddle collision checks are ignored when the ball is moving away from the corresponding paddle.

**Substep Collision Handling**

To reduce tunneling during fast movement, the ball's displacement is divided into smaller steps.

Each substep is limited to a maximum movement distance of 2 pixels along either axis. Collision checks are performed after each movement step.

This improves collision detection reliability, particularly as the ball speed increases.

**Paddle Collision Response**

The rebound angle depends on the vertical contact position relative to the paddle's center.

Three contact regions determine the rebound angle:

| Contact Region | Rebound Angle |
|---|---:|
| Center | 0° |
| Intermediate | 30° |
| Extreme | 55° |

The horizontal direction is reversed after a paddle collision, while the vertical direction depends on whether the ball hits above or below the paddle center.

After the collision, the ball is repositioned just outside the paddle to prevent immediate repeated overlap.

**Progressive Ball Speed**

The ball becomes faster as the number of paddle hits increases.

| Paddle Hits | Target Speed |
|---|---:|
| 0–2 | 220 px/s |
| 3–5 | 280 px/s |
| 6–8 | 350 px/s |
| 9+ | 420 px/s |

The maximum configured speed is 440 pixels per second.

Speed progression is applied after each paddle hit, while preserving the ball's current movement direction.

**Scoring Detection**

Scoring is detected when the ball's horizontal center moves beyond the gameplay area's left or right boundary, with an additional margin of 32 pixels.

- Ball exits on the left: CPU scores.
- Ball exits on the right: Player scores.

The ball system returns the scoring result to the gameplay controller, which updates the score and manages the next round or match completion.

---

## 7.6 Paddle System

The paddle system is implemented in `src/game/paddle.rs` and handles paddle positioning, player input, CPU movement, rendering, and collision boundaries.

Both the player and CPU paddles use the same `Paddle` struct, while their movement is controlled through separate update methods.

**Paddle Properties**

- Width: 8 pixels.
- Height: 48 pixels.
- Player movement speed: 360 pixels per second.

**Player Movement**

The player controls the left paddle using the keyboard:

- **Up Arrow:** Moves the paddle upward.
- **Down Arrow:** Moves the paddle downward.

Movement is calculated using the frame delta time, ensuring consistent movement speed across different frame rates.

**CPU Movement**

The CPU controls the right paddle through the `update_cpu()` method.

The method receives a target vertical position, an indicator of whether the ball is approaching, and a movement speed.

The paddle moves toward the target position while limiting its maximum displacement according to the configured speed and frame delta time.

CPU movement speed is provided by the selected difficulty configuration.

**Boundary Constraints**

Both paddles use the same position-clamping logic to remain inside the vertical collision area.

This prevents the paddles from moving beyond the upper and lower playfield boundaries.

**Collision and Position Management**

The `collision_rect()` method provides the paddle's rectangular collision area for the ball collision system.

The `reset_position()` method restores a paddle to a specified position, allowing both paddles to return to their starting positions between rounds.

**Rendering**

The `draw()` method renders the paddle texture using its configured dimensions and position.

---

## 7.7 CPU Difficulty Configuration

The CPU difficulty system is implemented in `src/game/difficulty.rs` through the `CpuDifficultyConfig` struct.

It defines three independent parameters that control the CPU opponent's behavior:

- **Speed:** Maximum paddle movement speed, measured in pixels per second.
- **Reaction Time:** Time interval between target position recalculations, measured in seconds.
- **Error Margin:** Maximum random vertical offset applied to the CPU's target position, measured in pixels.

**Difficulty Presets**

Three predefined difficulty configurations are available:

| Parameter | Easy | Normal | Hard |
|---|---:|---:|---:|
| Movement Speed | 240 px/s | 320 px/s | 400 px/s |
| Reaction Time | 0.30 s | 0.18 s | 0.12 s |
| Error Margin | ±24 px | ±10 px | ±6 px |

**Difficulty Selection**

The selected difficulty configuration is passed to the `Gameplay` constructor when a new match starts.

The gameplay controller uses these parameters to determine CPU movement speed, reaction timing, and targeting variation.

This approach provides three distinct difficulty levels through configurable behavior rather than separate CPU implementations.

---

## 7.8 Round State Management

The round state system is implemented in `src/game/round.rs` through the `RoundState` enum.

It defines three possible phases within an active match:

| State | Description |
|---|---|
| `Playing` | The ball and paddles are actively updated. |
| `Countdown` | A three-second countdown runs before the next automatic serve. |
| `MatchOver` | The match has ended, and gameplay updates are stopped. |

**State Management**

The `Gameplay` struct uses `RoundState` to determine which update logic should execute during each frame.

This enum is separate from the application-level `GameState`, which manages screen navigation.

While `GameState` controls transitions between screens such as Main Menu, Gameplay, and Pause Menu, `RoundState` controls the internal progression of a match.

---

## 7.9 Score System

The score system is responsible for tracking the points earned by the player and the CPU, as well as determining when the match has been completed.

### Score Structure

The system is implemented in `src/game/score.rs` through the `Score` struct.

It stores two independent score values:

- **Player Score:** Points earned by the player.
- **CPU Score:** Points earned by the CPU opponent.

Both values use the `u8` integer type and are initialized to zero through the `Default` implementation.

### Winning Condition

The match uses a fixed winning threshold defined by the `WINNING_SCORE` constant:

| Constant | Value | Description |
|---|---:|---|
| `WINNING_SCORE` | 5 | Points required to win the match |

A match ends when either the player or the CPU reaches five points.

### Score Management API

The `Score` implementation provides the following methods:

| Method | Responsibility |
|---|---|
| `new()` | Creates a new score instance with both scores initialized to zero. |
| `add_player_point()` | Increments the player's score by one. |
| `add_cpu_point()` | Increments the CPU's score by one. |
| `player_score()` | Returns the player's current score. |
| `cpu_score()` | Returns the CPU's current score. |
| `is_match_over()` | Checks whether either side has reached the winning score. |

The score increment methods use `saturating_add(1)`, preventing integer overflow.

### Match Completion

The `is_match_over()` method returns `true` when either score is greater than or equal to `WINNING_SCORE`.

The gameplay system uses this result after each scoring event to determine whether the match should continue or transition to the Game Over state.

This keeps score tracking independent from the gameplay flow and centralizes the match's winning condition in a dedicated component.