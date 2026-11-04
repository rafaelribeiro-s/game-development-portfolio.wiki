# Pong — A Solo Game
## Physics & Collision Systems

This page documents the physics and collision systems implemented in Pong, focusing on ball movement, wall and paddle interactions, rebound calculations, speed progression, scoring detection, and the integration of these systems into the gameplay loop.

The game uses a lightweight custom 2D physics implementation built with Macroquad. Instead of relying on an external physics engine, movement and collision handling are implemented directly in Rust through position vectors, velocity vectors, axis-aligned rectangles, and frame delta time.

---

## 1. Physics System Overview

The physics system is responsible for controlling the ball's movement and handling its interactions with the gameplay environment.

Its main responsibilities are:

- Updating the ball position over time.
- Detecting collisions with the top and bottom boundaries.
- Detecting collisions with the player and CPU paddles.
- Calculating rebound direction based on paddle contact position.
- Increasing ball speed as the rally progresses.
- Detecting when the ball leaves the gameplay area and a point is scored.
- Reporting collision events to the gameplay layer.

The implementation is primarily contained in:

| File | Responsibility |
|---|---|
| `src/game/ball.rs` | Ball movement, collision detection, rebound calculations, speed progression, and scoring detection. |
| `src/game/paddle.rs` | Paddle movement, position constraints, and collision rectangles. |
| `src/states/gameplay.rs` | Coordinates physics updates, scoring, audio feedback, and round progression. |
| `config.rs` | Shared gameplay dimensions and collision-area boundaries. |

The ball and paddles use Macroquad's `Vec2` and `Rect` types for movement and collision calculations.

### 1.1 Physics Model

The ball uses a velocity-based movement model.

Its position and velocity are represented by two-dimensional vectors:

- `position`: the ball's top-left position in the virtual gameplay space.
- `velocity`: the ball's movement speed and direction along the X and Y axes.

The ball position is updated using frame delta time:

```rust
let delta_time = get_frame_time();
let movement = self.velocity * delta_time;
```

This makes movement frame-rate independent: the distance traveled depends on elapsed time rather than the number of rendered frames.

The system does not use rigid-body simulation, gravity, mass, or physical impulse calculations. Instead, collision responses are explicitly defined according to the type of contact.

### 1.2 Separation of Responsibilities

The implementation separates physical calculations from gameplay decisions.

| Component | Responsibility |
|---|---|
| `Ball` | Moves the ball, detects collisions, calculates rebounds, and detects scoring boundaries. |
| `Paddle` | Controls paddle movement and exposes collision geometry. |
| `Gameplay` | Coordinates object updates, interprets collision results, updates scores, and manages rounds. |
| `Score` | Stores player and CPU scores and determines whether the winning score has been reached. |
| `RoundState` | Determines whether gameplay is active, waiting for the next serve, or finished. |

This separation keeps the ball physics implementation independent from score management and audio playback.

---

## 2. Coordinate System & Gameplay Boundaries

The game uses an 800 × 600 virtual resolution with a centered gameplay area.

The relevant dimensions are defined in the configuration module:

```rust
pub const SCREEN_WIDTH: u32 = 800;
pub const SCREEN_HEIGHT: u32 = 600;

pub const GAMEPLAY_WIDTH: f32 = 404.0;
pub const GAMEPLAY_X: f32 = 198.0;
pub const GAMEPLAY_Y: f32 = 145.0;

pub const COLLISION_HEIGHT: f32 = 295.0;
pub const COLLISION_MARGIN_TOP: f32 = 4.0;
```

These values define the gameplay area's horizontal placement and the vertical region used for collision constraints.

### 2.1 Collision Area

The vertical collision boundaries are calculated using the gameplay position and collision margin:

```rust
let min_y = GAMEPLAY_Y + COLLISION_MARGIN_TOP;
let max_y = min_y + COLLISION_HEIGHT - BALL_SIZE;
```

The ball's top-left position is constrained between these limits.

The paddles use the same collision area, with their respective heights taken into account.

This keeps both the ball and paddles inside the intended vertical gameplay region.

### 2.2 Object Dimensions

The main physics objects use fixed dimensions:

| Object | Width | Height |
|---|---:|---:|
| Ball | 8 px | 8 px |
| Paddle | 8 px | 48 px |

The dimensions are defined locally in their respective modules.

They are used for both rendering and collision calculations, keeping the visual and collision representations aligned.

---

## 3. Ball Movement & Frame Time

The `Ball` struct stores the texture, position, velocity, and number of paddle hits:

```rust
pub struct Ball {
    texture: Texture2D,
    position: Vec2,
    velocity: Vec2,
    hit_count: u32,
}
```

### 3.1 Initial State

The ball starts at the center of the collision area.

Its initial speed is:

```rust
const BALL_INITIAL_SPEED: f32 = 200.0;
```

When constructed, the ball initially moves to the left:

```rust
velocity: vec2(-BALL_INITIAL_SPEED, 0.0),
```

The horizontal component determines the direction of travel, while the vertical component determines vertical movement.

An important implementation detail is that `Gameplay::new()` initializes the round directly as `RoundState::Playing`.

Consequently, the first rally begins immediately with the ball moving to the left at 200 px/s. The three-second countdown is used for subsequent rounds, not for the initial rally.

### 3.2 Position Integration

During each update, the ball calculates its movement from velocity and frame delta time:

```rust
let movement = self.velocity * delta_time;
```

Conceptually, the position update follows:

\[
P_{new} = P_{current} + V \cdot \Delta t
\]

Where:

- \(P\) is the ball position.
- \(V\) is the velocity vector.
- \(\Delta t\) is the elapsed frame time.

This approach maintains consistent movement speed across different frame rates.

### 3.3 Reset and Launch

The ball provides separate methods for resetting and launching.

`reset()`:

- Returns the ball to its initial position.
- Sets velocity to `Vec2::ZERO`.
- Resets the paddle hit counter.

`launch(to_right)`:

- Sets the horizontal direction.
- Applies the initial speed of 200 px/s.
- Starts with no vertical velocity.

The launch direction is selected through a boolean parameter:

```rust
let direction = if to_right { 1.0 } else { -1.0 };

self.velocity = vec2(direction * BALL_INITIAL_SPEED, 0.0);
```

This separates the ball's positioning and reset behavior from the decision to begin moving.

---

## 4. Collision Detection Strategy

The collision system uses axis-aligned bounding boxes (AABB).

The ball is represented by a rectangle constructed from its current position and dimensions:

```rust
let ball_rect = Rect::new(
    self.position.x,
    self.position.y,
    BALL_SIZE,
    BALL_SIZE,
);
```

The paddle provides its own collision rectangle through:

```rust
pub fn collision_rect(&self) -> Rect
```

Macroquad's rectangle overlap check determines whether the two objects intersect:

```rust
if !ball_rect.overlaps(&paddle_rect) {
    return false;
}
```

This approach is suitable for the game's rectangular objects and avoids the need for a more complex collision engine.

### 4.1 Directional Collision Filtering

Before checking rectangle overlap, the system verifies whether the ball is moving toward the paddle.

For the player paddle on the left:

```rust
if is_left_paddle && self.velocity.x >= 0.0 {
    return false;
}
```

For the CPU paddle on the right:

```rust
if !is_left_paddle && self.velocity.x <= 0.0 {
    return false;
}
```

This prevents a paddle from registering a new collision while the ball is already moving away from it.

The directional check also helps avoid repeated collision responses while the ball is still close to a paddle after contact.

### 4.2 Collision Response

When a valid overlap is detected, the system calculates the contact position and updates the ball velocity.

The collision response is handled directly by `handle_paddle_collision()`.

The method returns a boolean indicating whether a paddle collision occurred, allowing the gameplay layer to react to the event.

---

## 5. Substep Movement & Tunneling Prevention

A collision check performed only once per frame can miss an object if it moves far enough to pass through another object between two updates.

This is commonly known as *collision tunneling*.

To reduce this possibility, the ball update divides its movement into smaller steps.

The maximum permitted movement distance per substep is:

```rust
const MAX_STEP_DISTANCE: f32 = 2.0;
```

The number of steps is calculated from the largest absolute movement component:

```rust
let max_distance = movement.x.abs().max(movement.y.abs());

let steps = (max_distance / MAX_STEP_DISTANCE)
    .ceil()
    .max(1.0) as u32;
```

The movement is then divided into equal increments:

```rust
let step_delta = movement / steps as f32;
```

For every substep, the system:

1. Advances the ball position.
2. Checks for wall collisions.
3. Checks player paddle collisions.
4. Checks CPU paddle collisions.
5. Records whether a collision occurred.

This increases the frequency of collision checks without requiring a full continuous collision detection system.

### 5.1 Benefits

The substep approach:

- Reduces the distance traveled between collision checks.
- Makes it less likely for the ball to pass through a paddle.
- Improves collision reliability as ball speed increases.
- Keeps the implementation relatively simple.

It is a practical compromise between a single collision check per frame and a more advanced swept-collision system.

### 5.2 Implementation Consideration

The current implementation calculates `step_delta` once, before entering the substep loop.

If a collision changes the ball velocity during that loop, the remaining substeps still use the movement increment calculated from the original velocity.

The updated direction and speed are therefore reflected fully in the next frame's movement calculation, rather than immediately changing the remaining increments of the current frame.

A possible future refinement would recalculate the remaining movement after each collision response. This would make the substep integration more closely follow the updated velocity within the same frame.

---

## 6. Wall Collision System

The ball can collide with the upper and lower boundaries of the collision area.

Wall collision handling is implemented in:

```rust
fn handle_wall_collision(&mut self) -> bool
```

### 6.1 Boundary Detection

The minimum and maximum valid vertical positions are calculated using the collision area's dimensions and the ball height:

```rust
let min_y = GAMEPLAY_Y + COLLISION_MARGIN_TOP;
let max_y = min_y + COLLISION_HEIGHT - BALL_SIZE;
```

A collision occurs when the ball reaches or crosses either boundary.

### 6.2 Rebound Response

When the ball reaches the upper boundary:

```rust
self.position.y = min_y;
self.velocity.y = self.velocity.y.abs();
```

The vertical velocity becomes positive, sending the ball downward.

When the ball reaches the lower boundary:

```rust
self.position.y = max_y;
self.velocity.y = -self.velocity.y.abs();
```

The vertical velocity becomes negative, sending the ball upward.

In both cases, the ball is repositioned exactly at the valid boundary.

This prevents it from remaining outside the collision area after contact.

### 6.3 Horizontal Velocity Preservation

Wall collisions only modify the vertical velocity component.

The horizontal velocity remains unchanged, preserving the ball's horizontal direction and speed.

The method returns `true` when a wall collision occurs and `false` otherwise. This result is used by the gameplay layer to trigger the corresponding sound effect.

---

## 7. Paddle Collision & Rebound Angles

Paddle collisions use the position of contact to determine the ball's rebound angle.

Instead of applying a fixed reflection angle, the system divides the paddle into three contact regions:

- Center zone.
- Intermediate zone.
- Extreme zone.

This produces different rebound trajectories depending on where the ball touches the paddle.

### 7.1 Contact Offset

The system first calculates the vertical center of the ball and the paddle:

```rust
let ball_center_y = self.position.y + BALL_SIZE / 2.0;
let paddle_center_y = paddle_rect.y + paddle_rect.h / 2.0;
```

The relative contact position is then normalized against half the paddle height:

```rust
let contact_offset =
    (ball_center_y - paddle_center_y) / (paddle_rect.h / 2.0);
```

The resulting value is clamped between -1.0 and 1.0:

```rust
let contact_offset = contact_offset.clamp(-1.0, 1.0);
```

The normalized offset represents the contact position relative to the paddle center:

| Offset | Contact Region |
|---:|---|
| -1.0 | Upper edge |
| 0.0 | Center |
| +1.0 | Lower edge |

Negative values indicate contact above the paddle center, while positive values indicate contact below it.

### 7.2 Contact Zones

The contact regions are defined by two thresholds:

```rust
const CENTER_ZONE: f32 = 0.20;
const INTERMEDIATE_ZONE: f32 = 0.65;
```

The selected angle depends on the absolute contact offset:

| Contact Region | Absolute Offset | Rebound Angle |
|---|---:|---:|
| Center | 0.00–0.20 | 0° |
| Intermediate | Above 0.20–0.65 | 30° |
| Extreme | Above 0.65–1.00 | 55° |

The corresponding angle constants are:

```rust
const CENTER_ANGLE: f32 = 0.0;
const INTERMEDIATE_ANGLE: f32 = 30.0;
const EXTREME_ANGLE: f32 = 55.0;
```

The center zone produces a horizontal rebound.

The intermediate and extreme zones introduce progressively larger vertical components.

### 7.3 Rebound Direction

The rebound direction depends on two values:

- The sign of the contact offset determines whether the ball travels upward or downward.
- The paddle side determines whether the ball travels left or right.

```rust
let vertical_direction = contact_offset.signum();

let horizontal_direction = if is_left_paddle {
    1.0
} else {
    -1.0
};
```

The selected angle is converted to radians and applied to the current speed:

```rust
let angle_radians = angle.to_radians();
let speed = self.velocity.length();

self.velocity = vec2(
    horizontal_direction * speed * angle_radians.cos(),
    vertical_direction * speed * angle_radians.sin(),
);
```

The resulting velocity is calculated using trigonometric components:

\[
V_x = S \cdot \cos(\theta)
\]

\[
V_y = S \cdot \sin(\theta)
\]

Where:

- \(S\) is the current ball speed.
- \(\theta\) is the selected rebound angle.
- The horizontal and vertical direction signs determine the final travel direction.

This preserves the current speed magnitude during the angle calculation. Speed progression is applied separately through the hit registration system.

### 7.4 Paddle Separation

After a successful collision, the ball is moved outside the paddle's horizontal boundary.

For the left paddle:

```rust
self.position.x = paddle_rect.x + paddle_rect.w;
```

For the right paddle:

```rust
self.position.x = paddle_rect.x - BALL_SIZE;
```

This prevents the ball from remaining inside the paddle after the rebound and helps avoid repeated overlap detection.

---

## 8. Ball Speed Progression

The ball becomes faster as the rally continues.

Speed progression is based on the number of successful paddle collisions, tracked by:

```rust
hit_count: u32
```

Every valid paddle collision calls:

```rust
self.register_hit();
```

The hit counter is incremented and used to select a target speed.

### 8.1 Speed Tiers

The implementation defines four speed tiers:

```rust
const SPEED_TIER_1: f32 = 220.0;
const SPEED_TIER_2: f32 = 280.0;
const SPEED_TIER_3: f32 = 350.0;
const SPEED_TIER_4: f32 = 420.0;
```

The progression is:

| Paddle Hits | Target Speed |
|---:|---:|
| 1–2 | 220 px/s |
| 3–5 | 280 px/s |
| 6–8 | 350 px/s |
| 9 or more | 420 px/s |

The initial launch speed is 200 px/s. The first successful paddle collision raises the speed to 220 px/s.

### 8.2 Maximum Speed

A maximum speed constant is also defined:

```rust
const BALL_MAX_SPEED: f32 = 440.0;
```

The selected target speed is limited using:

```rust
let new_speed = target_speed.min(BALL_MAX_SPEED);
```

The current speed tiers do not exceed this cap, but the limit provides an upper bound if the progression is adjusted in the future.

### 8.3 Direction Preservation

When the target speed changes, the implementation normalizes the current velocity and multiplies it by the new speed:

```rust
let current_speed = self.velocity.length();

if current_speed > 0.0 {
    self.velocity = self.velocity.normalize() * new_speed;
}
```

This changes the magnitude of the velocity without changing its direction.

Consequently, speed progression does not introduce a new rebound angle or alter the trajectory selected by the paddle collision.

### 8.4 Rally Reset

The hit counter is reset when the ball is reset:

```rust
self.hit_count = 0;
```

The next rally therefore begins with the initial speed progression rather than carrying the previous rally's hit count forward.

---

## 9. Scoring Detection

Scoring detection is handled by:

```rust
pub fn check_score(&self) -> Option<bool>
```

The method checks whether the ball has crossed the horizontal limits of the gameplay area.

### 9.1 Ball Center

The calculation uses the horizontal center of the ball rather than its top-left position:

```rust
let ball_center_x = self.position.x + BALL_SIZE / 2.0;
```

This makes the scoring condition independent of the ball's width offset.

### 9.2 Scoring Margin

The implementation defines an additional margin:

```rust
const SCORE_MARGIN: f32 = 32.0;
```

The horizontal limits are:

```rust
let left_score_limit = GAMEPLAY_X - SCORE_MARGIN;

let right_score_limit =
    GAMEPLAY_X + GAMEPLAY_WIDTH + SCORE_MARGIN;
```

A point is registered only after the ball center passes one of these limits.

### 9.3 Scoring Result

The method returns an `Option<bool>`:

| Return Value | Meaning |
|---|---|
| `Some(true)` | Player scores. |
| `Some(false)` | CPU scores. |
| `None` | No scoring condition detected. |

The left-side exit awards a point to the CPU, while the right-side exit awards a point to the player.

The method only detects and reports the scoring result. Updating the score, resetting the ball, and managing the next round are responsibilities of the gameplay layer.

---

## 10. Paddle Movement & Collision Constraints

Although paddle movement is managed separately from ball physics, it directly affects collision behavior.

The `Paddle` struct stores its texture and position:

```rust
pub struct Paddle {
    texture: Texture2D,
    position: Vec2,
}
```

Both the player and CPU use the same structure and dimensions.

### 10.1 Player Movement

The player paddle uses the Up and Down arrow keys.

Its movement speed is:

```rust
const PADDLE_SPEED: f32 = 360.0;
```

Movement is calculated using frame delta time:

```rust
self.position.y +=
    direction * PADDLE_SPEED * get_frame_time();
```

The paddle position is clamped after movement to keep it inside the collision area.

### 10.2 CPU Movement

The CPU uses a separate update method:

```rust
pub fn update_cpu(
    &mut self,
    target_y: f32,
    ball_is_approaching: bool,
    speed: f32
)
```

The method receives:

- A target vertical position.
- A boolean indicating whether the ball is approaching.
- The CPU movement speed.

If the ball is not approaching, the method returns without moving the paddle.

Otherwise, it calculates the difference between the target position and the paddle center.

The maximum movement for the current frame is limited by:

```rust
let max_movement = speed * delta_time;
```

The actual displacement is clamped to this maximum:

```rust
self.position.y +=
    difference.clamp(-max_movement, max_movement);
```

This prevents the CPU paddle from instantly teleporting to its target position.

### 10.3 Shared Position Constraints

Both player and CPU movement use the same private helper:

```rust
fn clamp_position(&mut self)
```

The vertical limits account for the paddle's height:

```rust
let min_y = GAMEPLAY_Y + COLLISION_MARGIN_TOP;

let max_y = min_y + COLLISION_HEIGHT - PADDLE_HEIGHT;

self.position.y = self.position.y.clamp(min_y, max_y);
```

This keeps the entire paddle inside the collision area rather than constraining only its top-left position.

### 10.4 Paddle Collision Rectangle

The collision rectangle uses the same dimensions as the rendered paddle:

```rust
Rect::new(
    self.position.x,
    self.position.y,
    PADDLE_WIDTH,
    PADDLE_HEIGHT,
)
```

The ball collision system retrieves this rectangle through `collision_rect()`.

This keeps paddle collision geometry centralized in the paddle module.

---

## 11. Gameplay Physics Update Flow

The `Gameplay` struct coordinates the physics objects and their interactions.

It owns the main gameplay entities and systems:

```rust
pub struct Gameplay {
    background: Texture2D,
    player_paddle: Paddle,
    cpu_paddle: Paddle,
    ball: Ball,
    score: Score,
    round_state: RoundState,
    countdown_timer: f32,
    serve_to_right: bool,
    cpu_config: CpuDifficultyConfig,
    cpu_reaction_timer: f32,
    cpu_target_y: f32,
    font: Font,
}
```

The physics system does not operate independently. It is updated through the gameplay state.

### 11.1 Active Round Update

The main update method dispatches behavior according to `RoundState`:

```rust
pub fn update(&mut self, audio_manager: &AudioManager) {
    match self.round_state {
        RoundState::Playing => self.update_playing(audio_manager),
        RoundState::Countdown => self.update_countdown(),
        RoundState::MatchOver => {}
    }
}
```

Only the `Playing` state updates the paddles and ball.

During `Countdown`, the timer is updated and the ball remains stationary.

During `MatchOver`, no further gameplay physics updates occur.

### 11.2 Playing Update Order

The active gameplay update follows a specific sequence:

```rust
fn update_playing(&mut self, audio_manager: &AudioManager) {
    self.player_paddle.update_player();

    self.update_cpu();
    self.update_ball(audio_manager);
}
```

The order is:

1. Update player paddle movement.
2. Update CPU tracking and movement.
3. Update ball movement and collision handling.
4. Process collision audio feedback.
5. Check whether a point has been scored.

This means the ball collision checks use the paddle positions after their updates for the current frame.

### 11.3 Ball Update and Collision Events

The gameplay layer calls the ball update method:

```rust
let (wall_collision, paddle_collision) =
    self.ball.update(&self.player_paddle, &self.cpu_paddle);
```

The returned boolean values indicate whether at least one collision of each type occurred during the ball update.

The gameplay layer then triggers the corresponding audio feedback:

```rust
if wall_collision {
    audio_manager.play_wall();
}

if paddle_collision {
    audio_manager.play_paddle();
}
```

This keeps sound playback outside the ball physics module.

The ball reports collision events, while `Gameplay` decides how those events affect the rest of the application.

### 11.4 Scoring Check Order

After processing collision feedback, the gameplay layer checks for a scoring event:

```rust
if let Some(player_scored) = self.ball.check_score() {
    self.handle_score(player_scored, audio_manager);
}
```

Therefore, scoring detection occurs after the ball movement and collision update for that frame.

The ball module determines whether a scoring boundary has been crossed. The gameplay module handles the resulting point.

---

## 12. CPU Interaction with Ball Physics

The CPU paddle is updated before the ball during the active gameplay frame.

Its tracking logic is implemented in `Gameplay::update_cpu()`.

### 12.1 Tracking Conditions

The CPU checks the ball position and velocity:

```rust
let ball_position = self.ball.position();
let ball_velocity = self.ball.velocity();

let ball_is_on_cpu_side = ball_position.x > CPU_SIDE_THRESHOLD;
let ball_is_approaching = ball_velocity.x > 0.0;
```

The CPU only updates its target when both conditions are true:

- The ball's horizontal position is greater than `300.0`.
- The ball is moving to the right.

The threshold is defined as:

```rust
const CPU_SIDE_THRESHOLD: f32 = 300.0;
```

This prevents the CPU from continuously tracking the ball when it is moving away.

### 12.2 Reaction Timer

The CPU uses a reaction timer to determine when to update its target:

```rust
self.cpu_reaction_timer -= get_frame_time();

if self.cpu_reaction_timer <= 0.0 {
    // Update target position
}
```

When the timer expires, the target is recalculated and the timer is restored using the selected difficulty's reaction interval.

If the tracking conditions are not met, the timer is reset to zero.

### 12.3 Target Position and Error

When recalculating its target, the CPU applies a random error:

```rust
let error = macroquad::rand::gen_range(
    -self.cpu_config.error_margin,
    self.cpu_config.error_margin,
);

self.cpu_target_y =
    ball_position.y + CPU_TARGET_OFFSET + error;
```

The target uses the ball's vertical position, a fixed offset, and a random error within the configured difficulty margin.

The target is passed to the paddle movement method:

```rust
self.cpu_paddle.update_cpu(
    self.cpu_target_y,
    true,
    self.cpu_config.speed,
);
```

The CPU therefore combines reaction intervals, target variation, and limited movement speed.

This is a rule-based tracking system rather than a predictive or learning-based AI.

More detail is available in [**04 — CPU Opponent AI**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/04-%E2%80%94-Pong-%E2%80%94-CPU-Opponent-AI).

---

## 13. Scoring, Round Reset & Serve Direction

The gameplay layer handles the transition from a scoring event to the next round.

This process is implemented through `handle_score()` and `prepare_next_round()`.

### 13.1 Score Registration

When the ball crosses a scoring boundary, `handle_score()` is called.

The first action is to play the point-scored sound:

```rust
audio_manager.play_brick();
```

The method then updates the appropriate score:

```rust
if player_scored {
    self.score.add_player_point();
} else {
    self.score.add_cpu_point();
}
```

The score system is separate from the ball physics implementation.

### 13.2 Match Completion

After updating the score, the gameplay layer checks whether the match has ended:

```rust
if self.score.is_match_over() {
    if player_scored {
        audio_manager.play_victory();
    } else {
        audio_manager.play_game_over();
    }

    self.round_state = RoundState::MatchOver;
    return;
}
```

If the winning score has been reached:

- The appropriate victory or defeat sound is played.
- The round state changes to `MatchOver`.
- The method returns without preparing another round.

The ball and paddles are not reset in this branch because no further rally will take place.

### 13.3 Preparing the Next Round

If the match is still active, `prepare_next_round()` is called.

The ball is reset:

```rust
self.ball.reset();
```

Both paddles are returned to their starting positions:

```rust
let player_position = Paddle::player_start_position();
let cpu_position = Paddle::cpu_start_position();

self.player_paddle
    .reset_position(player_position.x, player_position.y);

self.cpu_paddle
    .reset_position(cpu_position.x, cpu_position.y);
```

The next serve direction is then inverted:

```rust
self.serve_to_right = !self.serve_to_right;
```

Finally, the countdown begins:

```rust
self.countdown_timer = COUNTDOWN_DURATION;
self.round_state = RoundState::Countdown;
```

The countdown duration is:

```rust
const COUNTDOWN_DURATION: f32 = 3.0;
```

### 13.4 Countdown and Relaunch

During the countdown, `update_countdown()` decreases the timer:

```rust
self.countdown_timer -= get_frame_time();
```

When the timer reaches zero, the ball is launched:

```rust
if self.countdown_timer <= 0.0 {
    self.countdown_timer = 0.0;
    self.ball.launch(self.serve_to_right);
    self.round_state = RoundState::Playing;
}
```

The launch direction alternates after each point.

The initial `serve_to_right` value is `true`, but the first rally does not use it because the ball starts moving left directly from its constructor.

The first alternating serve direction is therefore used after the first point.

### 13.5 Round Lifecycle

The complete round lifecycle is:

```text
Gameplay Starts
      |
      v
Initial Playing State
      |
      v
Player / CPU / Ball Updates
      |
      v
Ball Crosses Scoring Boundary?
      |
      +---- No ----> Continue Playing
      |
      +---- Yes
              |
              v
        Register Point
              |
              v
        Match Over?
          /       \
        Yes        No
         |          |
         v          v
     MatchOver   Reset Ball
                    |
                    v
              Reset Paddles
                    |
                    v
             Reverse Serve
                    |
                    v
             3-Second Timer
                    |
                    v
                Launch
                    |
                    v
                Playing
```

This structure separates the physical event that produces a point from the gameplay decisions that follow it.

---

## 14. Physics and Gameplay Integration Considerations

The current implementation is intentionally lightweight and tailored to the requirements of a classic Pong game.

It provides predictable movement and collision responses without introducing the complexity of a general-purpose physics engine.

The following points describe the current implementation and possible future improvements.

| Area | Current Implementation | Possible Improvement |
|---|---|---|
| Collision detection | AABB rectangle overlap checks. | Swept collision detection for more demanding movement scenarios. |
| Movement integration | Frame delta time with substeps. | Recalculate remaining movement after a collision within the same frame. |
| Wall response | Direct vertical velocity inversion. | More generalized collision response if additional geometry is introduced. |
| Paddle response | Three discrete contact zones. | Continuous rebound-angle interpolation. |
| Ball speed | Hit-count-based speed tiers. | Configurable progression curves. |
| CPU tracking | Reaction timer, target offset, random error, and movement limits. | More advanced trajectory estimation. |
| Round progression | Explicit `RoundState` transitions and countdown timer. | More configurable round timing if additional game modes are introduced. |
| Physics engine | Custom implementation using Macroquad primitives. | External physics library if the project expands beyond simple arcade mechanics. |

These are potential extensions, not missing requirements for the current game.

### 14.1 Substep Movement Limitation

The movement increment is calculated before the substep loop.

When a collision changes the ball velocity, the remaining substeps continue using the original increment for that frame.

Recalculating the remaining displacement after a collision could improve consistency when multiple interactions occur within one frame.

### 14.2 Collision Event Aggregation

The ball update method returns two boolean flags rather than a collection of individual collision events.

This means the gameplay layer knows whether a wall collision or paddle collision occurred during the frame, but it does not receive the number or exact timing of those collisions.

As a result, each collision category triggers its corresponding sound at most once per call to `update_ball()`, even if multiple collisions of that category occur during the same frame.

This is sufficient for the current game, but a future event-based system could provide more detailed collision information.

### 14.3 Round Reset Scope

`prepare_next_round()` resets the ball and both paddle positions, reverses the serve direction, and starts the countdown.

It does not explicitly reset every CPU tracking field, such as the stored target position and reaction timer.

The CPU tracking logic resets its reaction timer when its tracking conditions are not met. A more explicit round initialization method could centralize these resets if the AI behavior becomes more complex.

---

## 15. Related Technical Documentation

This page focuses specifically on ball physics, paddle interaction, collision behavior, and their integration into the gameplay update cycle.

Other technical areas are documented separately:

- [**02 — Technical Architecture & Implementation:**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/02-%E2%80%94-Pong-%E2%80%94-Technical-Architecture-&-Implementation) Overall project structure, application flow, and system integration.
- [**04 — CPU Opponent AI:**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/04-%E2%80%94-Pong-%E2%80%94-CPU-Opponent-AI) CPU tracking behavior, reaction intervals, and difficulty configuration.
- [**05 — Audio & Settings Systems:**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/05-%E2%80%94-Pong-%E2%80%94-Audio-&-Settings-Systems) Audio feedback, background music, and volume configuration.

Together, these pages provide a more complete view of the game's implementation while keeping each technical subject independently documented.