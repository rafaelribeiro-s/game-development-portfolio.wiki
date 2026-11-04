# Pong — A Solo Game

## Audio & Settings Systems

This page documents the audio architecture and settings system implemented in the Pong project. It covers audio initialization, sound effect management, background music playback, volume controls, settings navigation, and the integration between audio and gameplay events.

The audio system is built around a centralized `AudioManager`, while the settings screen provides independent controls for sound effects and background music.

---

## 1. Audio System Overview

The Pong audio system is responsible for managing background music, sound effects, audio playback, and volume settings.

Audio functionality is organized under the `src/audio/` module:

```text
src/
└── audio/
    ├── mod.rs
    └── manager.rs
```

### 1.1 Audio Architecture

The project uses **Rodio 0.21.1** for audio playback.

The `AudioManager` provides a centralized interface for:

- Initializing the audio output stream.
- Loading and storing sound effect data.
- Playing background music.
- Looping the background music continuously.
- Playing individual sound effects.
- Controlling music volume.
- Controlling sound effects volume.
- Stopping background music.

The manager is initialized once in `main.rs` and passed to gameplay systems when audio playback is required.

### 1.2 Audio Manager Responsibilities

The `AudioManager` contains the following main components:

| Component | Responsibility |
|---|---|
| `stream` | Maintains the audio output stream. |
| `music_sink` | Stores the active background music playback sink. |
| `sound_effects` | Stores loaded sound effect data in a `HashMap`. |
| `music_volume` | Stores the background music volume. |
| `sound_effects_volume` | Stores the sound effects volume. |

The system separates music playback from sound effect playback, allowing both categories to use independent volume settings.

### 1.3 Audio System Integration

The audio manager is created during application initialization:

```rust
let mut audio_manager = AudioManager::new();
audio_manager.play_music();
```

The same manager is then used throughout the main game loop.

Gameplay receives an immutable reference to the audio manager:

```rust
gameplay.update(&audio_manager);
```

This allows gameplay events to trigger audio without creating additional audio managers or directly managing Rodio playback objects.

**Architecture principle:** Gameplay determines when an audio event occurs, while `AudioManager` determines how that event is played.

---

## 2. Audio Initialization and Asset Loading

Audio initialization is handled by `AudioManager::new()`.

### 2.1 Audio Output Initialization

The manager creates an audio output stream using Rodio's default output configuration:

```rust
let stream =
    OutputStreamBuilder::open_default_stream()
        .expect("Failed to open audio output");
```

The resulting stream is stored inside the manager and provides access to the audio mixer.

All music and sound effect playback is connected to this mixer.

### 2.2 Audio Asset Directory

The audio manager uses the following asset directory:

```text
projects/01-pong/assets/audio/
```

The directory contains the sound files used by the game:

```text
assets/
└── audio/
    ├── paddle.ogg
    ├── wall.ogg
    ├── brick.ogg
    ├── game_over.ogg
    ├── victory.ogg
    └── music.ogg
```

The sound effects are loaded during audio manager initialization.

Background music is loaded separately when `play_music()` is called.

### 2.3 Sound Effect Data Structure

Loaded sound effects are stored using the internal `SoundEffect` structure:

```rust
struct SoundEffect {
    channels: u16,
    sample_rate: u32,
    samples: Vec<f32>,
}
```

The structure stores:

| Field | Description |
|---|---|
| `channels` | Number of audio channels. |
| `sample_rate` | Audio sample rate. |
| `samples` | Decoded audio samples stored as floating-point values. |

This allows the manager to retain decoded sound data and create playback sources when an effect is triggered.

### 2.4 Sound Effect Loading Process

The `load_sound()` method performs the following operations:

1. Builds the audio asset path.
2. Opens the requested file.
3. Wraps the file in a `BufReader`.
4. Creates a Rodio decoder.
5. Reads the sample rate and channel count.
6. Collects the decoded samples into a `Vec<f32>`.
7. Returns a `SoundEffect` containing the decoded audio data.

The loaded effect is then inserted into the manager's `HashMap`.

The initialization process loads these five effects:

- `paddle`
- `wall`
- `brick`
- `game_over`
- `victory`

**Implementation detail:** Sound effect files are decoded and collected during initialization rather than decoded again every time the corresponding event occurs.

---

## 3. Background Music System

Background music is managed independently from sound effects.

The manager uses a dedicated optional `Sink`:

```rust
music_sink: Option<Sink>
```

This allows the application to track whether a music playback sink is currently active.

### 3.1 Music Playback

The `play_music()` method is responsible for starting background music.

Before creating a new playback sink, it checks whether `music_sink` already contains a value:

```rust
if self.music_sink.is_some() {
    return;
}
```

This prevents the application from starting another background music track when one is already active.

If no music sink exists, the method:

1. Opens `music.ogg`.
2. Creates a decoder configured for looping playback.
3. Connects a new `Sink` to the audio mixer.
4. Applies the current music volume.
5. Appends the decoded music source.
6. Stores the sink in `music_sink`.

The music source is created using:

```rust
Decoder::new_looped(BufReader::new(file))
```

This enables continuous background music playback.

### 3.2 Music Volume Application

The music sink receives its volume when playback starts:

```rust
sink.set_volume(self.music_volume);
```

The manager also updates the active sink whenever the music volume changes.

This means the music volume setting affects both:

- The initial volume of newly started music.
- The volume of music that is already playing.

### 3.3 Stopping Background Music

The `stop_music()` method stops the active music sink:

```rust
if let Some(sink) = self.music_sink.take() {
    sink.stop();
}
```

The `take()` operation removes the sink from the manager and returns it.

The manager then stops the playback.

Because `music_sink` becomes `None`, background music can be started again later.

### 3.4 Music State Behavior

The background music system follows this basic lifecycle:

```text
Audio Manager Initialization
          |
          v
      play_music()
          |
          v
  Music Sink Created
          |
          v
  Background Music Loops
          |
          v
      stop_music()
          |
          v
  Music Sink Removed
          |
          v
  Music Can Restart
```

The manager does not create a new music sink when an existing one is active.

---

## 4. Sound Effects System

Sound effects are managed through a shared playback method and dedicated public methods.

### 4.1 Sound Effect Playback

The internal `play()` method receives a sound effect identifier:

```rust
fn play(&self, filename: &str)
```

It looks up the requested effect in the `sound_effects` map.

If the effect exists, the manager:

1. Creates a `SamplesBuffer` from the stored audio data.
2. Connects a new `Sink` to the audio mixer.
3. Applies the current sound effects volume.
4. Appends the audio source.
5. Detaches the sink.

The source is reconstructed from the previously decoded samples:

```rust
rodio::buffer::SamplesBuffer::new(
    effect.channels,
    effect.sample_rate,
    effect.samples.clone(),
)
```

### 4.2 Detached Playback

Each sound effect uses its own playback sink.

After the source is appended, the sink is detached:

```rust
sink.detach();
```

This allows the sound effect to continue playing without the manager retaining the sink as a field.

The manager therefore does not maintain a separate persistent sink for every sound effect.

### 4.3 Public Sound Effect Methods

The audio manager exposes dedicated methods for each effect:

| Method | Sound Effect |
|---|---|
| `play_paddle()` | `paddle.ogg` |
| `play_wall()` | `wall.ogg` |
| `play_brick()` | `brick.ogg` |
| `play_game_over()` | `game_over.ogg` |
| `play_victory()` | `victory.ogg` |

These methods provide a simple interface for gameplay systems.

Gameplay does not need to know how audio files are opened, decoded, buffered, or played.

### 4.4 Sound Effect Volume

The sound effects volume is applied to each newly created playback sink:

```rust
sink.set_volume(self.sound_effects_volume);
```

Because each effect receives the current volume when its sink is created, subsequent effects use the latest configured value.

The manager stores sound effect volume separately from music volume.

---

## 5. Audio Event Integration

Gameplay events trigger audio through the `AudioManager`.

The event logic is implemented in `src/states/gameplay.rs`.

### 5.1 Gameplay Audio Update

During the playing state, gameplay updates the player paddle, CPU paddle, and ball.

```rust
fn update_playing(&mut self, audio_manager: &AudioManager) {
    self.player_paddle.update_player();

    self.update_cpu();
    self.update_ball(audio_manager);
}
```

The ball update returns two collision flags:

```rust
let (wall_collision, paddle_collision) =
    self.ball.update(&self.player_paddle, &self.cpu_paddle);
```

Gameplay uses these results to trigger the corresponding sound effects.

### 5.2 Collision Sound Events

| Gameplay Event | Audio Method |
|---|---|
| Ball collides with a wall | `play_wall()` |
| Ball collides with a paddle | `play_paddle()` |

The collision sounds are triggered only when the corresponding collision flag is true.

```rust
if wall_collision {
    audio_manager.play_wall();
}

if paddle_collision {
    audio_manager.play_paddle();
}
```

This keeps collision detection separate from audio playback.

### 5.3 Scoring Audio

When the ball reaches a scoring boundary, gameplay calls:

```rust
self.handle_score(player_scored, audio_manager);
```

The scoring handler plays the `brick` sound effect:

```rust
audio_manager.play_brick();
```

This occurs before the score is updated and before the match-over condition is evaluated.

The `brick` effect is therefore used as the scoring event sound in the current implementation.

### 5.4 Match Completion Audio

When the match reaches its end condition, gameplay selects the appropriate audio event.

| Match Result | Audio Method |
|---|---|
| Player wins | `play_victory()` |
| CPU wins | `play_game_over()` |

The selection is based on the `player_scored` value:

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

The match state is then changed to `MatchOver`.

### 5.5 Audio Event Flow

```text
Gameplay Update
      |
      v
    Ball Update
      |
      v
Collision Results
      |
      +---- Wall Collision ------> play_wall()
      |
      +---- Paddle Collision ---> play_paddle()
      |
      v
   Score Check
      |
      v
  Scoring Event
      |
      +---- Scoring Sound -----> play_brick()
      |
      v
 Match Over Check
      |
      +---- Player Wins -------> play_victory()
      |
      +---- CPU Wins ---------> play_game_over()
```

**Important:** Audio playback is triggered by gameplay events. The audio manager does not perform collision detection or determine match results.

---

## 6. Audio Volume Configuration

The audio manager maintains independent volume values for background music and sound effects.

```rust
music_volume: f32,
sound_effects_volume: f32,
```

Both values are initialized to:

```rust
1.0
```

This represents 100% volume in the manager's normalized volume range.

### 6.1 Normalized Volume Range

The manager accepts volume values as floating-point numbers.

Both volume setters clamp their input:

```rust
volume.clamp(0.0, 1.0)
```

The supported range is:

| Value | Meaning |
|---|---|
| `0.0` | Minimum volume |
| `0.5` | 50% volume |
| `1.0` | Maximum configured volume |

Values outside this range are clamped before being stored.

### 6.2 Background Music Volume

The music volume setter updates the stored value:

```rust
self.music_volume = volume.clamp(0.0, 1.0);
```

If a music sink is active, its volume is updated immediately:

```rust
if let Some(sink) = &self.music_sink {
    sink.set_volume(self.music_volume);
}
```

This allows music volume adjustments to take effect during playback.

### 6.3 Sound Effects Volume

The sound effects volume setter updates its stored value:

```rust
self.sound_effects_volume = volume.clamp(0.0, 1.0);
```

Unlike the music setter, it does not update existing sound effect sinks.

The current playback implementation applies the stored value when creating a new effect sink.

Consequently, changing the setting affects subsequent sound effect playback.

### 6.4 Independent Volume Channels

The audio system separates volume into two categories:

| Channel | Stored Value | Applied To |
|---|---|---|
| Background Music | `music_volume` | Music sink |
| Sound Effects | `sound_effects_volume` | Newly created effect sinks |

This allows the player to configure music and sound effects independently.

---

## 7. Settings System Overview

The settings screen is implemented in:

```text
src/states/settings.rs
```

The `Settings` structure manages the volume values, selected option, and font used by the settings screen.

```rust
pub struct Settings {
    pub sound_effects_volume: u8,
    pub background_music_volume: u8,
    selected_option: usize,
    font: Font,
}
```

### 7.1 Settings Options

The settings screen contains two adjustable options:

1. Sound Effects
2. Background Music

The selected option determines which volume value is modified.

The options are represented in the rendering logic as:

```rust
[
    ("SOUND EFFECTS", self.sound_effects_volume),
    ("BACKGROUND MUSIC", self.background_music_volume),
]
```

### 7.2 Default Volume

The settings system defines:

```rust
pub const DEFAULT_VOLUME: u8 = 100;
```

Both volume values are initialized to 100:

```rust
sound_effects_volume: DEFAULT_VOLUME,
background_music_volume: DEFAULT_VOLUME,
```

The initial selected option is:

```rust
selected_option: 0
```

Therefore, Sound Effects is selected when the settings screen is created.

### 7.3 Volume Step

The settings system defines:

```rust
pub const VOLUME_STEP: u8 = 5;
```

Each Left or Right input changes the selected volume by 5 percentage points.

The supported settings range is:

```text
0% to 100%
```

This creates 21 possible volume values, including both endpoints.

---

## 8. Settings Navigation and Volume Controls

The settings screen uses keyboard input.

### 8.1 Option Selection

The Up key selects the previous option:

```rust
self.selected_option =
    self.selected_option.saturating_sub(1);
```

The Down key selects the next option:

```rust
self.selected_option =
    (self.selected_option + 1).min(1);
```

The selected index is constrained to:

```text
0 = Sound Effects
1 = Background Music
```

The selection does not wrap around.

Pressing Up while Sound Effects is selected keeps the selection at the first option.

Pressing Down while Background Music is selected keeps the selection at the second option.

### 8.2 Volume Adjustment

The Left and Right keys modify the currently selected volume.

```rust
if is_key_pressed(KeyCode::Left) {
    self.change_volume(-1);
}

if is_key_pressed(KeyCode::Right) {
    self.change_volume(1);
}
```

The `change_volume()` method selects the appropriate field:

```rust
match self.selected_option {
    0 => &mut self.sound_effects_volume,
    1 => &mut self.background_music_volume,
    _ => return,
}
```

The volume is then adjusted using the configured step:

```rust
let new_volume =
    *volume as i16
    + direction as i16 * VOLUME_STEP as i16;
```

The result is clamped to the valid range:

```rust
*volume = new_volume.clamp(0, 100) as u8;
```

### 8.3 Settings Controls Summary

| Input | Action |
|---|---|
| Up | Select previous volume option |
| Down | Select next volume option |
| Left | Decrease selected volume by 5% |
| Right | Increase selected volume by 5% |
| Escape | Return to the previous settings state |

The settings screen does not directly play audio.

Instead, it updates the stored volume values, which are applied by the main application loop.

---

## 9. Volume Display and Settings Rendering

The settings screen uses a block-based volume indicator.

### 9.1 Volume Bar Configuration

The volume bar is configured with:

```rust
const BLOCK_SIZE: f32 = 12.0;
const BLOCK_GAP: f32 = 4.0;
const TOTAL_BLOCKS: usize = 20;
```

Each bar contains 20 blocks.

Each block represents 5 percentage points of volume.

The number of filled blocks is calculated using:

```rust
let filled_blocks = (volume / VOLUME_STEP) as usize;
```

Examples:

| Volume | Filled Blocks |
|---|---:|
| 0% | 0 |
| 25% | 5 |
| 50% | 10 |
| 75% | 15 |
| 100% | 20 |

### 9.2 Block Rendering

Each block is rendered as a rectangle.

Filled blocks use white:

```rust
WHITE
```

Unfilled blocks use dark gray:

```rust
DARKGRAY
```

The rendering loop checks whether the current block index is below the filled block count.

This creates a visual representation of the selected volume.

### 9.3 Volume Percentage

The settings screen also displays the numeric volume value:

```text
SOUND EFFECTS
[volume blocks] 100%

BACKGROUND MUSIC
[volume blocks] 100%
```

The percentage is rendered next to the volume bar.

This provides both a visual indicator and an exact numeric value.

### 9.4 Selected Option Indicator

The selected option is displayed using a `>` prefix.

The selected option uses white text, while the unselected option uses gray text.

This allows the player to identify which volume control will be modified by the Left and Right keys.

---

## 10. Settings and Audio Integration

The settings screen and audio manager are connected through the main application loop.

### 10.1 Settings Initialization

The settings screen is created during application initialization:

```rust
let mut settings = Settings::new(menu_font.clone());
```

The main application also stores the state to which the settings screen should return:

```rust
let mut settings_return_state = GameState::MainMenu;
```

This allows settings to be opened from different locations.

### 10.2 Opening Settings

From the Main Menu, selecting Settings performs two operations:

1. Sets the return state to `MainMenu`.
2. Changes the current state to `Options`.

```rust
settings_return_state = GameState::MainMenu;
state_manager.change(GameState::Options);
```

From the Pause Menu, selecting Settings performs the same process, but the return state is set to `PauseMenu`.

```rust
settings_return_state = GameState::PauseMenu;
state_manager.change(GameState::Options);
```

### 10.3 Applying Volume Changes

While the application is in the Options state, the main loop updates the settings screen.

It then applies both volume values to the audio manager:

```rust
audio_manager.set_sound_effects_volume(
    settings.sound_effects_volume as f32 / 100.0
);

audio_manager.set_music_volume(
    settings.background_music_volume as f32 / 100.0
);
```

The settings values are converted from the 0–100 range to the normalized 0.0–1.0 range.

For example:

```text
Settings value: 75
Audio value:    0.75
```

The music setter updates the active music sink when one exists.

The sound effects setter stores the value used by subsequent sound effect playback.

### 10.4 Returning from Settings

When Escape is pressed while the application is in the Options state, the main loop changes back to the stored return state.

```rust
if is_key_pressed(KeyCode::Escape) {
    state_manager.change(settings_return_state);
}
```

This allows the settings screen to return to either:

- Main Menu
- Pause Menu

The settings object is retained by the application, so its volume values remain available after leaving the screen.

---

## 11. Audio Behavior Across Game States

The main application loop coordinates background music with the current game state.

### 11.1 Main Menu

While the application is in the Main Menu state, the main loop calls:

```rust
audio_manager.play_music();
```

The manager's existing-sink check prevents duplicate music playback.

### 11.2 Gameplay

When the application enters Gameplay, it calls:

```rust
audio_manager.stop_music();
```

The background music is stopped before the gameplay update is processed.

Gameplay then uses the audio manager to trigger collision, scoring, and match completion effects.

### 11.3 Pause Menu

The Pause Menu does not call `play_music()` or `stop_music()` in the provided main loop.

Since music is stopped when Gameplay is processed, opening the Pause Menu leaves the music stopped.

The Pause Menu can also open Settings, where the volume values can be adjusted.

### 11.4 Game Over

The Game Over state does not explicitly start or stop background music.

When the match ends, gameplay triggers either the victory effect or the game over effect.

The Game Over Menu then handles player input for replaying or returning to the Main Menu.

Returning to the Main Menu allows the main loop to call `play_music()` again.

### 11.5 Audio State Summary

| Game State | Background Music | Sound Effects |
|---|---|---|
| Splash Screen | No explicit playback call in this state | No state-specific effect |
| Main Menu | `play_music()` called | No state-specific effect |
| Difficulty Select | No explicit playback call | No state-specific effect |
| Options | Volume values applied | Volume values applied |
| Gameplay | `stop_music()` called | Gameplay events trigger effects |
| Pause Menu | No explicit playback call | No state-specific effect |
| Credits | No explicit playback call | No state-specific effect |
| Game Over | No explicit playback call | Victory or game over effect triggered by gameplay |
| Quit | Main loop exits | No additional state-specific effect |

**Note:** This table describes explicit audio calls in the supplied main loop and gameplay code. It does not imply that every state has a dedicated audio track or state-specific sound effect.

---

## 12. Current Audio System Limitations & Possible Improvements

The current audio implementation provides centralized playback and independent volume controls, but several areas could be extended in future versions.

### 12.1 Current Implementation

| Feature | Current Behavior |
|---|---|
| Audio output | Uses Rodio's default output stream |
| Sound effect loading | Decodes effects during manager initialization |
| Sound effect storage | Stores decoded samples in a `HashMap` |
| Music playback | Uses a dedicated optional sink |
| Music looping | Background music uses a looped decoder |
| Music volume | Adjustable from 0% to 100% |
| Sound effects volume | Adjustable from 0% to 100% |
| Volume step | 5 percentage points |
| Settings persistence | Values remain in the settings object during the application session |
| Audio event routing | Gameplay calls the manager's public playback methods |

### 12.2 Audio System Boundaries

The current architecture separates responsibilities:

| System | Responsibility |
|---|---|
| `AudioManager` | Audio output, asset loading, playback, and volume |
| `Settings` | Volume values, option selection, keyboard controls, and rendering |
| `Gameplay` | Detecting gameplay events and requesting sound effects |
| `main.rs` | Initializing audio and coordinating it with game states |

This separation makes the audio system easier to maintain without coupling gameplay logic directly to Rodio.

---

## 13. Related Technical Documentation

- [**02 — Game Architecture & State Management:**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/02-%E2%80%94-Pong-%E2%80%94-Technical-Architecture-&-Implementation) Application states, state transitions, and main loop coordination.
- [**03 — Physics & Collision System:**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/03-%E2%80%94-Pong-%E2%80%94-Physics-&-Collision-Systems) Ball movement, wall collisions, paddle collisions, and collision event generation.
- [**04 — CPU Opponent AI:**](https://github.com/rafaelribeiro-s/game-development-portfolio/wiki/04-%E2%80%94-Pong-%E2%80%94-CPU-Opponent-AI) CPU behavior and gameplay update logic.
