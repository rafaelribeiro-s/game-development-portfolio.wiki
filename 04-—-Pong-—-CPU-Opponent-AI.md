# Pong — A Solo Game

## CPU Opponent AI

This page documents the CPU opponent system implemented in Pong, covering its movement logic, difficulty configuration, reaction behavior, target tracking, and integration with the gameplay and ball systems.

The CPU uses a lightweight rule-based approach rather than machine learning or advanced trajectory prediction. Its behavior is controlled through three configurable parameters: movement speed, reaction interval, and target error margin.

These parameters create three difficulty levels — Easy, Normal, and Hard — while keeping the underlying movement and tracking logic consistent.

The CPU also uses the ball's current position and horizontal direction to determine when tracking should be active. Although the ball's speed changes during a rally, the CPU does not calculate a future interception point or adapt its movement speed to the ball's velocity.

---

## 1. CPU System Overview

The CPU opponent controls the right-side paddle and attempts to follow the ball's vertical position.

Its behavior is based on a simple tracking model:

1. Read the ball's current position and velocity.
2. Determine whether the ball is inside the CPU tracking region.
3. Check whether the ball is moving toward the CPU side.
4. Wait until the configured reaction timer expires.
5. Calculate a target vertical position with a random error.
6. Move the paddle toward that target at a limited speed.
7. Repeat while the tracking conditions remain satisfied.

The CPU does not continuously teleport to the ball's position. Its movement is constrained by a maximum displacement per frame, and its target is not recalculated every frame.

The implementation is distributed across four main files:

| File | Responsibility |
|---|---|
| `src/game/difficulty.rs` | Defines CPU difficulty parameters and presets. |
| `src/states/difficulty_select.rs` | Handles difficulty selection and maps options to CPU configurations. |
| `src/game/paddle.rs` | Implements CPU paddle movement and position constraints. |
| `src/states/gameplay.rs` | Coordinates ball tracking, reaction timing, target calculation, and CPU updates. |
| `src/game/ball.rs` | Provides the ball's position and velocity and implements ball movement and collision behavior. |

### 1.1 Design Approach

The CPU system prioritizes simplicity, predictable behavior, and adjustable difficulty.

Instead of implementing a sophisticated opponent that predicts the ball's future trajectory, the game uses three independent parameters to control how effectively the CPU follows the ball.

| Parameter | Gameplay Effect |
|---|---|
| Movement speed | Determines how quickly the paddle can approach its target. |
| Reaction time | Determines how frequently the CPU recalculates its target. |
| Error margin | Introduces variation into the target position. |

The CPU obtains the ball's current position and velocity through the `Ball` public API.

This creates a separation between the systems:

- `Ball` manages its own position, velocity, movement, and collisions.
- `Gameplay` reads the ball state and decides when the CPU should track it.
- `Paddle` performs the CPU's target-based movement.
- `CpuDifficultyConfig` determines the CPU's movement and tracking parameters.

The CPU does not directly control the ball or modify its physics.

---

## 2. CPU Difficulty Configuration

Difficulty settings are defined by the `CpuDifficultyConfig` struct in `src/game/difficulty.rs`.

```rust
#[derive(Debug, Clone, Copy)]
pub struct CpuDifficultyConfig {
    pub speed: f32,
    pub reaction_time: f32,
    pub error_margin: f32,
}
```

The structure contains three public fields:

- `speed`: maximum CPU paddle movement speed, in pixels per second.
- `reaction_time`: interval between target recalculations, in seconds.
- `error_margin`: maximum random vertical offset applied to the target position, in pixels.

The configuration is copied into the gameplay system when a difficulty is selected.

### 2.1 Difficulty Presets

The implementation defines three constant configurations:

```rust
pub const EASY: Self = Self {
    speed: 240.0,
    reaction_time: 0.30,
    error_margin: 24.0,
};

pub const NORMAL: Self = Self {
    speed: 320.0,
    reaction_time: 0.18,
    error_margin: 10.0,
};

pub const HARD: Self = Self {
    speed: 400.0,
    reaction_time: 0.12,
    error_margin: 6.0,
};
```

The complete configuration is:

| Difficulty | Movement Speed | Reaction Interval | Error Margin |
|---|---:|---:|---:|
| Easy | 240 px/s | 0.30 s | ±24 px |
| Normal | 320 px/s | 0.18 s | ±10 px |
| Hard | 400 px/s | 0.12 s | ±6 px |

### 2.2 Easy

Easy provides the least responsive CPU behavior.

- Lowest movement speed.
- Longest reaction interval.
- Largest target error margin.

The CPU takes longer to adjust its target and is more likely to position itself away from the ball's actual vertical coordinate.

This creates more opportunities for the player to get past the opponent.

### 2.3 Normal

Normal provides an intermediate configuration.

- Moderate movement speed.
- Moderate reaction interval.
- Moderate target error margin.

The CPU tracks the ball more frequently and moves faster than in Easy mode, while still introducing a noticeable amount of positional variation.

### 2.4 Hard

Hard provides the most responsive CPU behavior.

- Highest movement speed.
- Shortest reaction interval.
- Smallest target error margin.

The CPU adjusts its target more frequently and can move toward it more quickly.

The smaller error margin also makes its target position more consistent with the observed ball position.

### 2.5 Difficulty Progression

The three configurations establish a clear progression:

| Parameter | Easy → Normal | Normal → Hard |
|---|---|---|
| Speed | Increases | Increases |
| Reaction interval | Decreases | Decreases |
| Error margin | Decreases | Decreases |

All three parameters contribute to the overall difficulty.

No separate tracking algorithm is used for each difficulty. Only the configuration values change.

---

## 3. Difficulty Selection System

Difficulty selection is implemented in `src/states/difficulty_select.rs`.

The available options are represented by an enum:

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Difficulty {
    Easy,
    Normal,
    Hard,
}
```

The enum provides a centralized representation of the available difficulty levels.

### 3.1 Available Options

The implementation defines the available options in a fixed array:

```rust
const ALL: [Self; 3] = [
    Self::Easy,
    Self::Normal,
    Self::Hard,
];
```

The initial selection is Easy because the selected index starts at zero:

```rust
selected_option: 0,
```

### 3.2 Menu Navigation

The difficulty menu uses keyboard input:

| Key | Action |
|---|---|
| Up | Select the previous difficulty. |
| Down | Select the next difficulty. |
| Enter | Confirm the selected difficulty. |
| Escape | Return to the previous screen. |

Selection wraps around at both ends of the list.

The implementation uses modular arithmetic to move between options:

```rust
self.selected_option =
    (self.selected_option + Difficulty::ALL.len() - 1)
    % Difficulty::ALL.len();
```

The downward movement follows the same principle:

```rust
self.selected_option =
    (self.selected_option + 1) % Difficulty::ALL.len();
```

This allows navigation to continue from the last option to the first, and vice versa.

### 3.3 Mapping Difficulty to Configuration

The `cpu_config()` method converts the selected difficulty into its corresponding CPU configuration:

```rust
pub fn cpu_config(self) -> CpuDifficultyConfig {
    match self {
        Self::Easy => CpuDifficultyConfig::EASY,
        Self::Normal => CpuDifficultyConfig::NORMAL,
        Self::Hard => CpuDifficultyConfig::HARD,
    }
}
```

This creates a clear separation between the menu representation and the actual CPU parameters.

The difficulty selection system does not implement CPU behavior itself. It only determines which configuration will be used by the gameplay system.

---

## 4. CPU Tracking Logic

The CPU tracking logic is implemented in `Gameplay::update_cpu()`.

It uses the current ball position and velocity to determine whether the CPU should follow the ball.

### 4.1 Ball Position and Velocity

The `Ball` struct exposes two public getters:

```rust
pub fn position(&self) -> Vec2 {
    self.position
}

pub fn velocity(&self) -> Vec2 {
    self.velocity
}
```

The gameplay system retrieves the current state:

```rust
let ball_position = self.ball.position();
let ball_velocity = self.ball.velocity();
```

These values provide the CPU tracking system with:

- The ball's current horizontal position.
- The ball's current vertical position.
- The ball's horizontal direction.
- The ball's vertical movement direction.

The CPU tracking logic uses the horizontal position and horizontal velocity to decide whether it should actively follow the ball.

### 4.2 CPU Tracking Conditions

The gameplay system evaluates two conditions:

```rust
let ball_is_on_cpu_side =
    ball_position.x > CPU_SIDE_THRESHOLD;

let ball_is_approaching =
    ball_velocity.x > 0.0;
```

The threshold is defined as:

```rust
const CPU_SIDE_THRESHOLD: f32 = 300.0;
```

Both conditions must be satisfied for CPU tracking to remain active.

| Condition | Meaning |
|---|---|
| `ball_position.x > 300.0` | The ball has entered the CPU tracking region. |
| `ball_velocity.x > 0.0` | The ball is moving toward the right-side CPU paddle. |
| `ball_velocity.x < 0.0` | The ball is moving toward the left-side player paddle. |
| `ball_velocity.x == 0.0` | The ball has no horizontal movement at that moment. |

This means:

- The CPU does not actively track the ball while it is on the left side of the threshold.
- The CPU does not track the ball while it is moving left.
- The CPU begins tracking when the ball is beyond the threshold and moving right.

The tracking condition is based on the ball's current position and direction.

It does not calculate the ball's future arrival time at the CPU paddle.

### 4.3 Tracking Region

The tracking threshold is based on the ball's horizontal position, not its predicted arrival time.

The CPU therefore reacts to the ball only after it enters the configured region.

This is a simple spatial condition rather than a full trajectory analysis.

### 4.4 CPU and Ball System Responsibilities

The ball and CPU systems have separate responsibilities.

| System | Responsibility |
|---|---|
| `Ball` | Maintains ball position and velocity and processes ball movement and collisions. |
| `Gameplay` | Reads the ball state and determines whether CPU tracking should be active. |
| `Paddle` | Moves the CPU paddle toward its current target. |
| Difficulty configuration | Determines CPU movement speed, reaction interval, and target error. |

The CPU does not call the ball's collision methods to decide where to move.

It uses the state exposed through `position()` and `velocity()`.

---

## 5. Reaction Timer System

The CPU does not recalculate its target position on every frame.

Instead, it uses a reaction timer to control how frequently target updates occur.

The timer is stored in `Gameplay`:

```rust
cpu_reaction_timer: f32,
```

### 5.1 Timer Update

While the tracking conditions are satisfied, the timer decreases using frame delta time:

```rust
self.cpu_reaction_timer -= get_frame_time();
```

When the timer reaches zero or below, the CPU recalculates its target.

After recalculation, the timer is restored using the selected difficulty configuration:

```rust
self.cpu_reaction_timer =
    self.cpu_config.reaction_time;
```

### 5.2 Reaction Intervals

The configured intervals are:

| Difficulty | Reaction Interval |
|---|---:|
| Easy | 0.30 seconds |
| Normal | 0.18 seconds |
| Hard | 0.12 seconds |

A shorter interval means that the CPU updates its target more frequently.

This improves responsiveness without changing the underlying target calculation.

### 5.3 Timer Reset

If the ball is outside the tracking conditions, the timer is reset:

```rust
} else {
    self.cpu_reaction_timer = 0.0;
}
```

When the ball later re-enters the tracking region while moving toward the CPU, the timer is already expired and the target can be recalculated immediately.

This prevents a previous reaction interval from delaying the CPU when tracking becomes relevant again.

---

## 6. Target Position Calculation

When the reaction timer expires, the CPU calculates a new vertical target.

The target is based on the ball's current vertical position, a fixed offset, and a random error value.

### 6.1 Target Formula

The implementation uses:

```rust
self.cpu_target_y =
    ball_position.y + CPU_TARGET_OFFSET + error;
```

The fixed offset is:

```rust
const CPU_TARGET_OFFSET: f32 = 4.0;
```

The target can therefore be represented as:

\[
T_y = B_y + O + E
\]

Where:

- \(T_y\) is the CPU target vertical coordinate.
- \(B_y\) is the ball's current top-left vertical coordinate.
- \(O\) is the fixed target offset of 4 pixels.
- \(E\) is the random error.

### 6.2 Random Error

The random error is generated using Macroquad's random number generator:

```rust
let error = macroquad::rand::gen_range(
    -self.cpu_config.error_margin,
    self.cpu_config.error_margin,
);
```

The error is selected within the configured difficulty range.

| Difficulty | Random Error Range |
|---|---:|
| Easy | -24 to +24 px |
| Normal | -10 to +10 px |
| Hard | -6 to +6 px |

The random error prevents the CPU from always targeting exactly the same vertical coordinate as the ball.

A larger error margin makes the CPU less precise, while a smaller margin makes its target more consistent.

### 6.3 Target Uses the Ball's Current Position

An important implementation detail is that the CPU uses the ball's current vertical position.

It does not calculate:

- Future ball position.
- Time until paddle contact.
- Reflected trajectory after wall collisions.
- A predicted interception point.

The system therefore performs reactive tracking rather than predictive interception.

This keeps the CPU logic simple and makes its behavior directly adjustable through the difficulty parameters.

### 6.4 Ball Position and Paddle Alignment

The CPU target is calculated from the ball's top-left vertical coordinate:

```rust
ball_position.y
```

The paddle movement system compares this target with the paddle's center.

The target calculation therefore combines the ball's current position with a fixed offset and random error, while the paddle movement system handles the alignment between the target and the paddle center.

The CPU does not calculate the ball's contact point on the paddle.

---

## 7. CPU Paddle Movement

After calculating its target, the gameplay system delegates movement to the CPU paddle.

The call is:

```rust
self.cpu_paddle.update_cpu(
    self.cpu_target_y,
    true,
    self.cpu_config.speed,
);
```

The actual movement implementation is located in `src/game/paddle.rs`.

### 7.1 Shared Paddle Structure

The player and CPU use the same `Paddle` struct:

```rust
pub struct Paddle {
    texture: Texture2D,
    position: Vec2,
}
```

This avoids maintaining separate object implementations for the two paddles.

Their movement logic differs, but their dimensions, collision representation, rendering, and position constraints are shared.

### 7.2 Target-Based Movement

The CPU movement method receives three parameters:

```rust
pub fn update_cpu(
    &mut self,
    target_y: f32,
    ball_is_approaching: bool,
    speed: f32,
)
```

Their purposes are:

| Parameter | Purpose |
|---|---|
| `target_y` | Vertical coordinate the paddle should approach. |
| `ball_is_approaching` | Determines whether CPU movement is active. |
| `speed` | Maximum movement speed in pixels per second. |

If the ball is not approaching, the method exits without moving the paddle:

```rust
if !ball_is_approaching {
    return;
}
```

In the current gameplay implementation, this method is called with `true` only after the tracking conditions have been satisfied.

### 7.3 Paddle Center Calculation

The CPU target is compared against the center of the paddle rather than its top edge:

```rust
let paddle_center =
    self.position.y + PADDLE_HEIGHT / 2.0;
```

The difference between the target and current center is:

```rust
let difference = target_y - paddle_center;
```

This makes the CPU attempt to align the paddle center with the target coordinate.

### 7.4 Maximum Movement per Frame

The CPU movement is limited using frame delta time:

```rust
let max_movement = speed * delta_time;
```

The actual displacement is clamped:

```rust
self.position.y +=
    difference.clamp(-max_movement, max_movement);
```

Conceptually:

\[
M_{max} = S \cdot \Delta t
\]

Where:

- \(M_{max}\) is the maximum displacement in one frame.
- \(S\) is the configured CPU movement speed.
- \(\Delta t\) is the frame delta time.

The CPU moves toward the target by no more than this amount.

If the target is closer than the maximum permitted movement, the paddle moves only the remaining distance.

This prevents instantaneous repositioning and gives movement a consistent speed over time.

### 7.5 CPU Movement Speeds

| Difficulty | Maximum Movement Speed |
|---|---:|
| Easy | 240 px/s |
| Normal | 320 px/s |
| Hard | 400 px/s |

The player's paddle uses a separate fixed movement speed of 360 px/s.

The CPU can therefore be slower or faster than the player depending on the selected difficulty.

### 7.6 Ball Speed Does Not Control CPU Movement Speed

The CPU movement speed is obtained from the selected difficulty configuration.

The CPU does not use the ball's current speed to determine how fast its paddle should move.

As a result, the CPU continues to use its configured movement speed even when the ball becomes faster during a rally.

The ball's velocity provides direction information for tracking activation, but it is not used as a movement-speed multiplier.

---

## 8. Paddle Position Constraints

The CPU paddle shares the same vertical movement boundaries as the player paddle.

After each movement update, `clamp_position()` ensures that the paddle remains inside the collision area.

```rust
fn clamp_position(&mut self) {
    let min_y =
        GAMEPLAY_Y + COLLISION_MARGIN_TOP;

    let max_y =
        min_y + COLLISION_HEIGHT - PADDLE_HEIGHT;

    self.position.y = self.position.y.clamp(min_y, max_y);
}
```

The calculation accounts for the full paddle height.

This means the paddle cannot move beyond the upper or lower boundary, even if the CPU target is outside the valid area.

The same constraint is applied after player movement.

### 8.1 Shared Starting Position

The CPU starts on the right side of the gameplay area.

Its starting position is calculated by:

```rust
pub fn cpu_start_position() -> Vec2 {
    let x = GAMEPLAY_X
        + GAMEPLAY_WIDTH
        - PADDLE_HORIZONTAL_MARGIN
        - PADDLE_WIDTH;

    let y = GAMEPLAY_Y
        + COLLISION_MARGIN_TOP
        + (COLLISION_HEIGHT - PADDLE_HEIGHT) / 2.0;

    vec2(x, y)
}
```

The paddle is vertically centered in the collision area at the beginning of a match and whenever a new round is prepared.

### 8.2 Position Reset

After a point is scored, the gameplay system calls:

```rust
self.cpu_paddle.reset_position(
    cpu_position.x,
    cpu_position.y,
);
```

This returns the CPU paddle to its initial position before the next countdown.

The next rally therefore begins with both paddles in their starting positions.

---

## 9. Ball Information and AI Interaction

The ball system is implemented in `src/game/ball.rs`.

Although the CPU does not control the ball, its tracking behavior depends on information exposed by the `Ball` struct.

### 9.1 Ball State

The ball stores:

```rust
pub struct Ball {
    texture: Texture2D,
    position: Vec2,
    velocity: Vec2,
    hit_count: u32,
}
```

The CPU-relevant fields are:

| Field | Role |
|---|---|
| `position` | Current ball location. |
| `velocity` | Current movement direction and speed. |
| `hit_count` | Number of paddle hits used by the ball speed progression system. |

The CPU reads the position and velocity through public getters.

It does not access the ball's private fields directly.

### 9.2 Horizontal Direction

The horizontal component of the ball velocity determines its direction:

| Velocity | Direction |
|---|---|
| `velocity.x > 0.0` | Moving right, toward the CPU side. |
| `velocity.x < 0.0` | Moving left, toward the player side. |
| `velocity.x == 0.0` | No horizontal movement. |

The CPU uses this information to decide whether tracking should be active.

The vertical velocity is available through the ball's velocity vector, but the current CPU tracking logic does not use it to predict future vertical movement.

### 9.3 Reactive Tracking

The CPU reads the ball's current position when its tracking update runs.

It does not simulate the ball's future movement.

In particular, the CPU does not account for:

- The time required for the ball to reach the paddle.
- Future wall collisions.
- Future paddle collisions.
- The ball's future vertical position.
- A predicted rebound after contact.

The current implementation is therefore reactive.

It follows the ball's observed state rather than estimating where the ball will be later.

---

## 10. Ball Speed and CPU Difficulty

The ball's speed changes during a rally as paddle hits are registered.

This behavior is implemented in `Ball::register_hit()`.

The initial ball speed is:

```rust
const BALL_INITIAL_SPEED: f32 = 200.0;
```

The ball also defines a maximum speed:

```rust
const BALL_MAX_SPEED: f32 = 440.0;
```

### 10.1 Speed Progression

The ball uses the following speed tiers:

| Paddle Hits | Ball Speed |
|---|---:|
| Initial launch | 200 px/s |
| 1–2 | 220 px/s |
| 3–5 | 280 px/s |
| 6–8 | 350 px/s |
| 9+ | 420 px/s |

The speed progression is based on the number of paddle hits registered during the rally.

The first paddle hit raises the speed from its initial launch value to the first speed tier.

Subsequent hits move the ball into higher speed tiers.

### 10.2 Speed Tier Selection

The implementation selects the target speed using the hit count:

```rust
let target_speed = if self.hit_count < HITS_TIER_2 {
    SPEED_TIER_1
} else if self.hit_count < HITS_TIER_3 {
    SPEED_TIER_2
} else if self.hit_count < HITS_TIER_4 {
    SPEED_TIER_3
} else {
    SPEED_TIER_4
};
```

The configured thresholds are:

```rust
const HITS_TIER_2: u32 = 3;
const HITS_TIER_3: u32 = 6;
const HITS_TIER_4: u32 = 9;
```

The resulting target speed is limited by `BALL_MAX_SPEED`.

### 10.3 Direction Preservation

When the ball speed changes, the implementation normalizes the current velocity and multiplies it by the new speed:

```rust
self.velocity = self.velocity.normalize() * new_speed;
```

This changes the magnitude of the velocity without intentionally changing its direction.

The speed progression therefore affects how quickly the ball moves, while the current movement direction is preserved.

### 10.4 Impact on CPU Behavior

As the rally continues, the ball can move faster while the CPU continues using its configured movement speed.

This creates an important distinction:

- Ball speed progression is controlled by the ball's paddle-hit count.
- CPU movement speed is controlled by the selected difficulty.
- CPU reaction interval is controlled by the selected difficulty.
- CPU target error is controlled by the selected difficulty.

The CPU does not automatically become faster when the ball enters a higher speed tier.

It also does not use the ball's speed to calculate a time-to-interception value.

The ball's increasing speed can therefore make the CPU's existing reactive tracking less effective, particularly when the ball moves rapidly between target updates.

---

## 11. Complete CPU Update Flow

The CPU system is updated through `Gameplay::update_cpu()`.

It runs during the active `Playing` round state.

### 11.1 Execution Sequence

The complete sequence is:

1. Read the ball position.
2. Read the ball velocity.
3. Check whether the ball is beyond the CPU-side threshold.
4. Check whether the ball is moving right.
5. Decrease the reaction timer.
6. If the timer expires, calculate a new target with random error.
7. Reset the timer using the selected difficulty.
8. Move the CPU paddle toward the stored target.
9. Clamp the paddle position to the gameplay boundaries.

If the tracking conditions are not satisfied, the reaction timer is reset and the CPU does not receive a movement update.

The ball's movement and collision processing remain separate from this sequence.

### 11.2 Simplified Flow

```text
Gameplay Update
      |
      v
Read Ball Position and Velocity
      |
      v
Ball X > 300?
      |
      +---- No ----> Reset Reaction Timer
      |
      +---- Yes
              |
              v
        Ball Moving Right?
              |
              +---- No ----> Reset Reaction Timer
              |
              +---- Yes
                      |
                      v
              Decrease Reaction Timer
                      |
                      v
              Timer Expired?
                 /       \
               No         Yes
               |           |
               |           v
               |     Generate Random Error
               |           |
               |           v
               |     Calculate New Target
               |           |
               |           v
               |     Reset Reaction Timer
               |           |
               +-----------+
                      |
                      v
             Move Paddle Toward Target
                      |
                      v
              Clamp Paddle Position
```

### 11.3 Integration with the Gameplay Loop

The CPU is updated before the ball:

```rust
fn update_playing(&mut self, audio_manager: &AudioManager) {
    self.player_paddle.update_player();

    self.update_cpu();
    self.update_ball(audio_manager);
}
```

This means the CPU uses the ball position and velocity available at the beginning of its update for that frame.

The ball is then moved and its collisions are processed.

This order keeps the CPU tracking logic separate from the ball physics implementation.

---

## 12. Difficulty Comparison

The difficulty levels change three aspects of CPU behavior simultaneously.

| Characteristic | Easy | Normal | Hard |
|---|---|---|---|
| Movement speed | 240 px/s | 320 px/s | 400 px/s |
| Reaction interval | 0.30 s | 0.18 s | 0.12 s |
| Error margin | ±24 px | ±10 px | ±6 px |
| Target updates | Least frequent | Moderate | Most frequent |
| Tracking precision | Lowest | Medium | Highest |
| Movement responsiveness | Lowest | Medium | Highest |

### 12.1 Combined Difficulty Behavior

The difficulty levels should be understood as combinations of parameters rather than isolated speed settings.

Easy combines slower movement, less frequent target updates, and greater positional error.

Normal provides intermediate values for all three parameters.

Hard combines faster movement, more frequent target updates, and smaller positional error.

This produces progressively more responsive tracking without requiring separate CPU algorithms.

### 12.2 Difficulty Does Not Change Ball Physics

The difficulty configuration affects CPU movement and tracking only.

It does not directly modify:

- Ball initial speed.
- Ball speed progression.
- Paddle collision angles.
- Wall collision behavior.
- Scoring boundaries.
- Winning score.

The ball physics system remains the same regardless of the selected CPU difficulty.

The ball can still become faster during a rally, but that progression is independent of the CPU difficulty preset.

---

## 13. Current AI Limitations & Possible Improvements

The current CPU is a reactive, rule-based opponent designed for a straightforward arcade experience.

It provides adjustable difficulty without requiring advanced simulation or complex decision-making.

The following table distinguishes the implemented behavior from possible future extensions.

| Area | Current Implementation | Possible Improvement |
|---|---|---|
| Ball tracking | Uses current ball position and horizontal direction. | Estimate future ball position. |
| Interception | Targets the ball's current vertical coordinate with an offset and random error. | Calculate the future paddle interception point. |
| Reaction | Uses a configurable reaction timer. | Add more varied reaction behavior. |
| Accuracy | Uses a random target error margin. | Introduce additional accuracy profiles. |
| Movement | Uses a maximum speed per frame. | Add acceleration or more advanced movement curves. |
| Ball speed awareness | CPU movement speed is independent of ball speed. | Experiment with speed-aware CPU behavior. |
| Difficulty | Three static parameter presets. | Add configurable or adaptive difficulty. |
| Tracking activation | Requires the ball to be beyond `x = 300` and moving right. | Use a more flexible tracking region. |

These are potential extensions, not missing requirements for the current implementation.

### 13.1 No Predictive Trajectory Calculation

The CPU does not calculate where the ball will be when it reaches the paddle.

It uses the ball's current vertical position when the reaction timer expires.

Consequently, the CPU may need to correct its target as the ball continues moving.

### 13.2 No Ball-Speed-Based Movement Adjustment

The ball's speed increases during a rally, but the CPU does not use that speed to modify its own movement speed.

Its movement remains limited by the selected difficulty configuration.

This means the ball and CPU have independent speed systems.

### 13.3 No Learning-Based Behavior

The implementation does not use machine learning, neural networks, or player behavior analysis.

Its decisions are rule-based, with variation introduced through random target error.

### 13.4 No Difficulty-Specific Algorithms

All difficulty levels use the same tracking and movement methods.

Only the configuration values change.

This keeps the system maintainable and makes balancing easier because the effect of each parameter can be evaluated independently.

---

## 14. Related Technical Documentation

This page focuses on CPU tracking, movement behavior, difficulty configuration, and the interaction between the opponent and ball systems.

Other technical areas are documented separately:

- [**02 — Technical Architecture & Implementation:**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/02-%E2%80%94-Pong-%E2%80%94-Technical-Architecture-&-Implementation) Overall project structure, application flow, and system integration.
- [**03 — Physics & Collision Systems:**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/03-%E2%80%94-Pong-%E2%80%94-Physics-&-Collision-Systems) Ball movement, collision detection, rebound calculations, speed progression, and scoring boundaries.
- [**05 — Audio & Settings Systems:**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/05-%E2%80%94-Pong-%E2%80%94-Audio-&-Settings-Systems) Audio feedback, background music, and volume configuration.

Together, these pages provide a more complete view of the game's implementation while keeping each technical subject independently documented.