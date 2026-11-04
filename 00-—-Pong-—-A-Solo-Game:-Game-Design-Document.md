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
