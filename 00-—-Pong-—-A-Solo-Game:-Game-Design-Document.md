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

**Pong — A Solo Game** is a minimalist, single-player arcade experience inspired by the classic Pong formula. The player competes against a CPU-controlled opponent in score-based matches, using responsive paddle controls, consistent ball physics, and progressively increasing ball speed.

The project explores practical game development concepts through a compact 2D arcade experience, combining gameplay mechanics, rule-based CPU behavior, state management, visual presentation, and audio feedback.

## 1.2 Elevator Pitch

A minimalist Pong experience where players challenge a CPU opponent through increasingly demanding rallies, combining classic arcade mechanics, responsive controls, configurable difficulty, and progressive ball-speed scaling.

## 1.3 Project Vision

The vision is to preserve the simplicity and accessibility of classic Pong while delivering a complete single-player arcade experience.

The game focuses on:

- Direct and responsive player controls.
- Consistent ball movement and collision behavior.
- A CPU opponent with three selectable difficulty levels.
- Increasing gameplay intensity through ball-speed progression.
- Clear visual and audio feedback.
- Straightforward navigation and configurable audio settings.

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
| Visual Presentation | 2D monochrome |
| Virtual Resolution | 800 × 600 |
| Aspect Ratio | 4:3 |

## 1.5 Target Audience

The game is designed for:

- Players who enjoy classic arcade experiences.
- Casual players looking for short and accessible matches.
- Players interested in score-based challenges.
- Users who appreciate minimalist visual design and straightforward controls.

## 1.6 Design Pillars

### Pillar 1 — Responsive Gameplay

Player input and paddle movement should feel direct and predictable. Movement is calculated using frame delta time to maintain consistent behavior across different frame rates.

### Pillar 2 — Consistent Physics

Ball movement, paddle collisions, wall rebounds, and scoring detection should produce consistent and understandable results.

### Pillar 3 — Progressive Challenge

The three CPU difficulty profiles and the ball-speed progression create increasing gameplay pressure while preserving the simplicity of the original Pong formula.

### Pillar 4 — Minimalist Presentation

The monochromatic visuals, interface, typography, and audio feedback reinforce the classic arcade identity without distracting from gameplay.

## 1.7 Game DNA & Design References

The project takes inspiration from the classic arcade design principles established by **Pong**.

| Reference | Design Principle |
|---|---|
| Original Pong | Simple paddle-and-ball gameplay, score-based competition, immediate player feedback. |
| Classic Arcade Games | Short sessions, clear objectives, increasing challenge, and replayability. |
| Minimalist Game Design | Reduced visual complexity, readable interfaces, and focus on core mechanics. |

These references establish the project's design direction. The implementation adapts the classic formula into a self-contained single-player experience against a CPU opponent.

---

# 2. Core Gameplay & Game Loop

## 2.1 Core Gameplay

The core gameplay follows the classic Pong formula: the player controls a paddle to return a ball toward the CPU opponent while attempting to score points.

The match takes place on a two-dimensional playfield. The player controls the left paddle, while the CPU controls the right paddle.

The main gameplay objectives are:

- Keep the ball in play by returning it with the paddle.
- Direct the ball toward the opponent's side.
- Score points when the opponent fails to return the ball.
- Adapt to increasing ball speed during longer rallies.
- Compete against the CPU at the selected difficulty level.

## 2.2 Match Rules

A match follows a score-based structure.

- The player and CPU each control one paddle.
- The ball moves across the playfield and can rebound from the upper and lower boundaries.
- Paddle collisions return the ball toward the opposite side.
- A point is awarded when the ball passes the scoring boundary on either side.
- After a point is scored, the game prepares the next rally.
- The match ends when either side reaches five points.

The player wins by reaching five points before the CPU. The CPU wins by reaching five points before the player.

## 2.3 Match Structure

A complete match follows this sequence:

1. The player selects a CPU difficulty level.
2. The game enters the Gameplay state.
3. The ball starts moving automatically.
4. The player and CPU exchange paddle returns.
5. The ball continues moving until one side fails to return it.
6. The corresponding score is updated.
7. If the match is not over, both paddles and the ball are reset.
8. A three-second countdown begins.
9. The next rally starts automatically.
10. The match continues until either side reaches five points.

## 2.4 Rally Flow

A rally is the continuous exchange of ball returns between the player and the CPU.

During a rally:

- The ball moves across the playfield.
- The ball rebounds when it collides with the upper or lower boundaries.
- Paddle collisions return the ball toward the opposite side.
- Each paddle hit contributes to the rally's hit count.
- Ball speed increases according to the hit-count progression.

A rally ends when the ball passes the scoring boundary on either side of the playfield.

## 2.5 Controls

The game uses keyboard input for menu navigation, paddle movement, and audio configuration.

### Global Navigation Controls

| Key | Action | Description |
|---|---|---|
| Up Arrow | Navigate Up | Moves the current menu selection upward. |
| Down Arrow | Navigate Down | Moves the current menu selection downward. |
| Enter | Confirm | Confirms the currently selected menu option. |
| Esc | Back / Cancel | Returns to the previous screen or closes the current modal, depending on the game state. |

### Gameplay Controls

| Key | Action | Description |
|---|---|---|
| Up Arrow | Move Paddle Up | Moves the player's paddle upward. |
| Down Arrow | Move Paddle Down | Moves the player's paddle downward. |
| Esc | Pause Game | Opens the Pause Menu and pauses the current match. |

### Automatic Ball Launch

The game uses an automatic ball launch system. The player does not need to press a key to serve the ball.

**Initial Match Start**

When a new match begins, the ball starts moving automatically.

**After a Point Is Scored**

After a point is scored:

1. The game prepares the next round.
2. A three-second countdown begins.
3. When the countdown finishes, the ball launches automatically.

This behavior keeps the match flow continuous without requiring additional player input to restart each rally.

### Input System Characteristics

- **Keyboard-Only Interaction:** All player interactions use keyboard input.
- **Context-Sensitive Controls:** The same key can perform different actions depending on the current screen.
- **Consistent Menu Navigation:** Up, Down, and Enter provide consistent navigation and selection behavior.
- **Automatic Ball Launch:** The ball starts moving at the beginning of a match and after the countdown following a scored point.

Gamepad and controller support are not part of the current project scope.

## 2.6 Match End Condition

The match ends when either the player or the CPU reaches **5 points**.

When this condition is met:

- The active match stops.
- The game enters the Game Over state.
- The final score is displayed.
- The appropriate victory or defeat result is presented.

The player sees **You Win!** when reaching five points first, or **You Lose!** when the CPU reaches five points first.

## 2.7 Game Loop Summary

The gameplay loop can be summarized as:

**Automatic Launch → Rally → Paddle Collision → Ball-Speed Progression → Point Scored → Countdown → Next Rally**

This loop repeats until the match-winning score is reached, keeping the experience focused on timing, positioning, and consistent paddle control.

---

# 3. Gameplay Systems & Mechanics

## 3.1 Player Paddle Movement

The player controls the left paddle using the Up and Down arrow keys.

The paddle moves vertically within the playfield and cannot move beyond its upper or lower movement limits.

### Paddle Specifications

| Property | Value |
|---|---:|
| Width | 8 pixels |
| Height | 48 pixels |
| Movement Speed | 360 pixels per second |

Movement is calculated using frame delta time, allowing the paddle to maintain consistent movement speed across different frame rates.

## 3.2 Ball Movement & Physics

The ball moves across the playfield using a position vector and a velocity vector.

Its movement is calculated using frame delta time.

### Initial Ball Configuration

| Property | Value |
|---|---:|
| Ball Size | 8 × 8 pixels |
| Initial Speed | 200 px/s |
| Maximum Speed | 440 px/s |

The ball begins at the center of the gameplay area and launches automatically when a match starts.

Its direction changes according to wall and paddle collisions.

## 3.3 Wall Collision & Rebound

The ball detects collisions with the upper and lower playfield boundaries.

When a wall collision occurs, the vertical component of the ball's velocity is reversed, causing the ball to rebound in the opposite vertical direction.

Wall collisions do not directly award points.

## 3.4 Paddle Collision & Rebound Angles

When the ball collides with a paddle, it rebounds toward the opposite side of the playfield.

The rebound angle depends on the vertical contact position relative to the paddle's center.

Three contact regions determine the rebound angle:

| Contact Region | Rebound Angle |
|---|---:|
| Center | 0° |
| Intermediate | 30° |
| Extreme | 55° |

The horizontal direction is reversed after a paddle collision, while the vertical direction depends on whether the ball contacts the paddle above or below its center.

This system allows the player to influence the ball's trajectory through paddle positioning.

## 3.5 Collision Detection Reliability

The ball system uses substep movement to improve collision detection reliability at higher speeds.

Instead of applying the entire frame displacement in a single step, the movement is divided into smaller increments.

Each substep is limited to a maximum movement distance of 2 pixels along either axis, with collision checks performed after each step.

This reduces the likelihood of tunneling, where the ball could otherwise pass through a collision area between consecutive frames.

## 3.6 Scoring System

The scoring system tracks the points earned by the player and the CPU.

A point is awarded when the ball passes beyond the scoring boundary on either side of the playfield.

| Scoring Event | Result |
|---|---|
| Ball exits on the left | CPU scores one point. |
| Ball exits on the right | Player scores one point. |

The scoring boundary uses an additional margin of 32 pixels beyond the gameplay area's horizontal limits.

### Winning Condition

The first side to reach **5 points** wins the match.

The final score is displayed in the Game Over screen.

## 3.7 Ball-Speed Progression

The game increases ball speed as a rally continues, creating progressively greater pressure on both sides.

| Paddle Hits | Target Ball Speed |
|---:|---:|
| 0–2 | 220 px/s |
| 3–5 | 280 px/s |
| 6–8 | 350 px/s |
| 9 or more | 420 px/s |

The maximum configured ball speed is **440 px/s**.

The ball has an initial launch speed of 200 px/s. After paddle collisions, its speed follows the progression defined by the current hit count.

Speed increases are applied while preserving the ball's current movement direction.

This progression rewards sustained rallies while making later exchanges more demanding.

## 3.8 CPU Opponent

The CPU controls the right paddle using rule-based movement.

Its behavior is determined by three configurable parameters:

- **Movement Speed:** Maximum paddle movement speed, measured in pixels per second.
- **Reaction Time:** Time interval between target position recalculations, measured in seconds.
- **Error Margin:** Maximum random vertical offset applied to the CPU's target position, measured in pixels.

The CPU does not use learning-based or complex predictive behavior. Instead, it tracks the ball's vertical position and adjusts its paddle movement according to the selected difficulty profile.

### CPU Tracking Behavior

The CPU updates its target position when the ball is on the CPU side of the playfield and moving toward the CPU paddle.

The tracking condition requires:

- The ball's horizontal position to be greater than 300 pixels.
- The ball's horizontal velocity to be positive.

The reaction timer determines when the CPU recalculates its target position. A random error offset within the configured margin introduces variation into its tracking behavior.

The CPU paddle then moves toward the calculated target position, respecting its configured movement speed.

## 3.9 CPU Difficulty Levels

Before starting a match, the player selects one of three CPU difficulty levels.

Each level uses a predefined configuration.

| Parameter | Easy | Normal | Hard |
|---|---:|---:|---:|
| Movement Speed | 240 px/s | 320 px/s | 400 px/s |
| Reaction Time | 0.30 s | 0.18 s | 0.12 s |
| Error Margin | ±24 px | ±10 px | ±6 px |

### Difficulty Characteristics

**Easy**

- Lower CPU movement speed.
- Longer reaction interval.
- Greater targeting variation.

**Normal**

- Moderate CPU movement speed.
- Shorter reaction interval than Easy.
- Reduced targeting variation.

**Hard**

- Higher CPU movement speed.
- Shortest reaction interval.
- Smallest targeting variation.

The selected difficulty determines the CPU opponent's behavior throughout the match.

---

# 4. Visual Direction & UI/UX

## 4.1 Visual Identity & Art Direction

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

## 4.2 Resolution & Display Configuration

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

### Aspect Ratio Preservation

The game preserves its original 4:3 aspect ratio when presenting the rendered image.

The viewport is centered within the available presentation area. If the available dimensions do not match the virtual aspect ratio, unused areas are filled with black.

This prevents image distortion and maintains consistent visual proportions.

### Texture Filtering

The game uses nearest-neighbor texture filtering for its virtual render target.

This filtering method preserves sharp pixel edges and supports the project's retro-inspired visual identity.

## 4.3 Typography

The game uses the **Press Start 2P** typeface throughout its interface, maintaining a consistent retro arcade visual identity.

The font is used across all in-game text elements, including:

- Main and pause menus.
- Difficulty selection.
- Player and CPU scores.
- Gameplay messages and countdowns.
- Game Over screens.
- Credits and settings.
- Modal windows and interface prompts.

Its pixel-inspired design reinforces the classic arcade aesthetic and complements the monochromatic visual direction.

## 4.4 Screen Layouts & Interface Elements

The game's interface follows a centered and minimalist layout, keeping visual elements organized within the 800 × 600 virtual resolution.

### Splash Screen

The initial screen displays:

- The game logo.
- A paddle-and-ball illustration.
- A **PRESS ENTER** prompt.

Pressing Enter transitions to the Main Menu.

### Main Menu

The Main Menu displays the game title and four navigation options in the following order:

1. Play Game
2. Settings
3. Credits
4. Exit

Selecting Play Game opens the Difficulty Selection screen. Settings and Credits open their respective screens. Exit closes the application directly without an additional confirmation screen.

### Difficulty Selection

The Difficulty Selection screen displays three available CPU difficulty levels:

1. Easy
2. Normal
3. Hard

Selecting a difficulty starts a new match.

### Gameplay Interface

The gameplay screen contains:

- Player paddle on the left.
- CPU paddle on the right.
- Ball.
- Central dotted divider.
- Playfield boundaries.
- Player and CPU scores displayed at the top.

The presentation keeps the playfield visually clear and focuses attention on the ball, paddles, and score.

### Pause Menu

Pressing Esc during gameplay opens a centered modal titled **Paused**.

The modal contains four options in the following order:

1. Resume Game
2. Retry
3. Settings
4. Main Menu

Resume Game continues the current match from where it was paused.

Retry starts a new match and resets both scores.

Settings opens the audio configuration screen while keeping the match paused.

Main Menu returns to the Main Menu.

### Game Over Screen

The Game Over screen displays a centered modal indicating the match result.

The title depends on the outcome:

- **You Win!** — The player reaches five points first.
- **You Lose!** — The CPU reaches five points first.

The modal also displays the final score in the following format:

**Player Score × CPU Score**

Two options are available:

1. Play Again — Starts a new match and resets both scores.
2. Main Menu — Returns to the Main Menu.

### Settings Screen

The Settings screen provides two independent audio volume controls:

- Sound Effects.
- Background Music.

Each option displays a horizontal volume indicator and a percentage value. A selection marker identifies the currently selected option.

An **ESC - BACK** prompt indicates how to return to the previous screen.

The same Settings screen is used whether accessed from the Main Menu or Pause Menu.

### Credits Screen

The Credits screen displays the game's title and development information, followed by sections for:

- Technology stack.
- Development tools.
- Assets.
- Credits.
- Portfolio links.
- Closing message.

## 4.5 Menu Navigation Flow

The game uses a state-based navigation structure to organize its screens.

### Initial Navigation

**Game Launch → Splash Screen → Press Enter → Main Menu**

### Main Menu Navigation

| Selected Option | Destination |
|---|---|
| Play Game | Difficulty Selection |
| Settings | Settings Screen |
| Credits | Credits Screen |
| Exit | Application closes |

### Difficulty Selection

**Main Menu → Play Game → Difficulty Selection → Select Difficulty → Gameplay**

Pressing Esc from Difficulty Selection returns to the Main Menu.

### Pause Navigation

Pressing Esc during gameplay opens the Pause Menu.

| Option | Behavior |
|---|---|
| Resume Game | Resumes the current match. |
| Retry | Starts a new match with both scores reset. |
| Settings | Opens Settings while the match remains paused. |
| Main Menu | Returns to the Main Menu. |

### Settings Navigation

The Settings screen preserves its navigation context.

| Entry Point | Action | Return Destination |
|---|---|---|
| Main Menu | Press Esc | Main Menu |
| Pause Menu | Press Esc | Pause Menu |

When Settings is accessed from the Pause Menu, the current match remains paused until the player explicitly selects Resume Game.

### Credits Navigation

**Main Menu → Credits → Press Esc → Main Menu**

### Game Over Navigation

**Gameplay → Player or CPU Reaches 5 Points → Game Over**

From the Game Over screen:

- Play Again starts a new match.
- Main Menu returns to the Main Menu.

## 4.6 Interface Design Principles

The interface follows these design principles:

- **Centered Composition:** Interface elements are organized around a consistent centered layout.
- **Clear Visual Hierarchy:** Titles, options, scores, and prompts are visually distinguishable.
- **Minimalist Presentation:** Only essential interface elements are displayed.
- **Consistent Typography:** The same typeface reinforces visual continuity across screens.
- **Monochromatic Contrast:** Black backgrounds and white elements maintain readability.
- **Reusable Layouts:** Shared interface patterns maintain consistency across different screens.

---

# 5. Audio Design & Settings

## 5.1 Audio Design Overview

The game uses sound effects and background music to provide feedback during navigation and gameplay.

Audio is divided into two independently configurable categories:

- Sound Effects.
- Background Music.

This separation allows players to adjust each category without affecting the other.

## 5.2 Sound Effects

Individual sound effects are associated with important gameplay events.

| Audio File | Trigger Event |
|---|---|
| `wall.ogg` | The ball collides with the upper or lower playfield boundaries. |
| `paddle.ogg` | The ball collides with either the player or CPU paddle. |
| `brick.ogg` | Either the player or CPU scores a point. |
| `victory.ogg` | The player wins the match. |
| `game_over.ogg` | The player loses the match. |

These effects provide immediate audio feedback for collisions, scoring events, and match outcomes.

## 5.3 Background Music

The game uses `music.ogg` as its background music track.

The track plays continuously in a loop during the following states:

- Splash Screen.
- Main Menu.
- Difficulty Selection.
- Settings when accessed from the Main Menu.
- Credits.

### Music Playback Rules

- Background music starts during the initial presentation.
- Music continues across supported menu screens.
- Music stops when entering Gameplay.
- Music remains stopped during the Pause Menu and Game Over screens.
- When Settings is accessed from the Pause Menu, background music remains stopped.
- The same music track is reused across all supported screens.

These rules maintain a consistent audio atmosphere during navigation while keeping gameplay focused on sound effects and match feedback.

## 5.4 Audio Settings & Volume Control

The game provides independent volume controls for Sound Effects and Background Music.

### Volume Configuration

| Setting | Default | Minimum | Maximum | Adjustment Step |
|---|---:|---:|---:|---:|
| Sound Effects | 100% | 0% | 100% | 5% |
| Background Music | 100% | 0% | 100% | 5% |

### Settings Navigation

The player selects one of the two audio categories using the Up and Down arrow keys.

| Key | Action | Description |
|---|---|---|
| Up Arrow | Navigate Up | Selects the previous audio setting. |
| Down Arrow | Navigate Down | Selects the next audio setting. |
| Left Arrow | Decrease Volume | Decreases the selected volume by 5%. |
| Right Arrow | Increase Volume | Increases the selected volume by 5%. |
| Esc | Back | Returns to the previous screen. |

### Volume Adjustment Behavior

- Left Arrow decreases only the currently selected volume.
- Right Arrow increases only the currently selected volume.
- Both settings are restricted to the range of 0% to 100%.
- Volume changes are applied immediately during runtime.
- No game restart is required to apply new volume levels.
- Sound Effects and Background Music operate independently.

The Settings interface displays a horizontal volume indicator and a percentage value, providing immediate visual feedback when adjustments are made.

---

# 6. Development Scope & Feature Status

## 6.1 Project Scope

**Pong — A Solo Game** was developed as a compact single-player 2D arcade project.

The project focuses on implementing the essential elements of a complete Pong experience while exploring practical gameplay systems and game development concepts.

The scope includes:

- A playable match against a CPU opponent.
- Keyboard-based player controls.
- Three selectable CPU difficulty levels.
- Ball physics and collision handling.
- Progressive ball-speed scaling.
- Score tracking and match completion.
- Multiple game screens and navigation states.
- Monochromatic visual presentation.
- Sound effects and looping background music.
- Independent audio volume settings.

The project targets PC and uses a fixed 800 × 600 virtual resolution with a 4:3 aspect ratio.

## 6.2 Minimum Viable Product (MVP)

The minimum viable product was defined around the essential requirements for a complete playable Pong experience.

The core MVP features were:

1. A functional player paddle.
2. A CPU-controlled opponent.
3. Ball movement and wall rebounds.
4. Paddle collision and ball direction changes.
5. Point detection and score tracking.
6. A defined match-winning condition.
7. A playable match flow from beginning to completion.

These features establish the foundation of the game.

## 6.3 Implemented Features

The completed project includes the following systems and features.

| Category | Implemented Features | Status |
|---|---|---|
| Core Gameplay | Single-player Pong match against CPU | Completed |
| Player Controls | Keyboard paddle movement | Completed |
| CPU Opponent | Easy, Normal, and Hard difficulty profiles | Completed |
| Ball Physics | Movement, wall rebounds, and paddle collisions | Completed |
| Collision Handling | Substep-based collision detection | Completed |
| Ball Progression | Hit-based speed progression | Completed |
| Scoring | Player and CPU score tracking | Completed |
| Match Flow | Automatic launch and three-second countdown between rounds | Completed |
| Match Completion | Five-point winning condition and Game Over screen | Completed |
| Game Navigation | Splash Screen, Main Menu, Difficulty Selection, Pause, Settings, Credits, and Game Over | Completed |
| Visual Presentation | Monochromatic interface and gameplay | Completed |
| Audio | Sound effects and looping background music | Completed |
| Audio Settings | Independent music and sound effects volume controls | Completed |

## 6.4 Testing & Validation

The project underwent functional testing and validation to verify the behavior of its main systems.

### State Management Tests

The state management system includes five unit tests covering:

- Initial application state.
- Acceptance of valid state transitions.
- Rejection of invalid state transitions.
- Gameplay pause and resume transitions.
- Gameplay and Game Over navigation.

### Gameplay Validation

Gameplay behavior was tested to verify:

- Player paddle movement.
- CPU movement across the available difficulty profiles.
- Ball movement and wall rebounds.
- Paddle collision behavior.
- Ball-speed progression.
- Score updates.
- Automatic countdown and subsequent ball launches.
- Match completion and Game Over navigation.

Collision handling was also adjusted to reduce tunneling during fast ball movement by using smaller movement substeps.

### Audio Validation

Audio functionality was tested to verify:

- Playback of the individual sound effects.
- Background music playback in supported screens.
- Music stopping when entering gameplay-related states.
- Independent volume adjustment for Sound Effects and Background Music.
- Immediate application of volume changes.

The implemented audio effects and background music were verified to play correctly.

## 6.5 Known Limitations & Project Boundaries

The project intentionally maintains a focused scope.

The following features are not part of the current implementation:

| Area | Current Limitation |
|---|---|
| Multiplayer | Single-player only; no local or online multiplayer. |
| Input Devices | Keyboard-only interaction; no gamepad or controller support. |
| CPU Behavior | Rule-based opponent behavior rather than learning-based or advanced predictive AI. |
| Display | Fixed window configuration with a 4:3 virtual resolution. |
| Visual Style | Strict monochromatic black-and-white presentation. |
| Audio Configuration | Volume controls are provided for sound effects and background music only. |

These limitations define the boundaries of the completed project rather than indicating unfinished core gameplay features.

## 6.6 Potential Future Improvements

Although the project is complete within its current scope, several features could be explored in a future iteration.

Potential improvements include:

- Additional CPU behavior profiles.
- Optional gamepad and controller support.
- Additional gameplay customization options.
- More visual feedback during gameplay.
- Expanded audio configuration options.
- Additional match statistics and performance records.

These ideas are not part of the current implementation and would require separate design and development work.

## 6.7 Project Completion Summary

**Pong — A Solo Game** was completed as a functional single-player arcade experience.

The final implementation combines classic Pong gameplay with configurable CPU difficulty, progressive ball-speed scaling, collision handling, score-based match progression, multiple interface states, and integrated audio settings.

The project fulfills its central objective of delivering a complete and playable Pong experience while providing practical experience with gameplay systems, game architecture, physics, input handling, visual presentation, and audio integration.

It also serves as a foundation for the more detailed technical documentation and development case study available in the project's Wiki.