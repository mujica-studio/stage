# mujica-studio/stage (`mujica_stage`)

Reusable **Pion + Invar** GPU piano visualization & Piano Roll rendering engine:

- **`piano_layout`**: 88-key grand piano geometry (`key_rect`), black-over-white hit-testing (`hit_test_keyboard`), and QWERTY keyboard mapping.
- **`stage_canvas`**: Cinema-grade SeeMusic-style GPU Perform Stage (`build_stage_rects`, `build_stage_lines`) with 5-shell feathered aurora backdrop, falling note ribbons with velocity brightness & bloom halos, harmonic spark particles, active note beam glow, damper pedal strike-line shimmer, and interactive 88-key grand keyboard.
- **`roll_canvas`**: Piano Roll grid, CC 64 sustain lane, active note highlighting, playhead scrubbing, and click-to-add/remove hit-testing (`roll_hit_test`, `build_roll_rects`, `build_roll_lines`).

## Usage (`pion.toml`)

```toml
[dependencies]
mujica_stage = { git = "https://github.com/mujica-studio/stage.git", tag = "v0.1.0" }
```

## Test

```bash
pionc2 test .
```
