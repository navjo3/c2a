# Blood notes

Blood is young and unlike other languages; trust the compiler and working code over habit. `styles/golden_countryside/source/main.blood`, in this skill, is a full film to copy patterns from. Search the workspace's `engine/src` for real uses of a call.

- No semicolons. `let` variables can be reassigned. Private functions are `priv fn`.
- Every file in a film shares the namespace `bloodshot.<film>`, so helpers in `draw.blood` are visible in `main.blood`. Names must be unique across the film's files.
- Pass changing things with `mut` at the call as well: `oval(mut stage, ...)`, `bell(mut tr, ...)`.
- Numbers do not convert by themselves: `i.to_f32()`, `x.to_f64()`, `255u8`, `36` for counts. Picture time is `f32`, sound time is `f64`.
- A closure that uses outside variables cannot be stored in a `let`. Make a small `@derive(Copy)` struct with a method instead.
- `if` works as a value: `let a = if x { 1.0f32 } else { 0.0f32 }`.
- Colours are `rgb(255u8, 128u8, 0u8)`; fade with `.with_alpha(0.5)`; blend with `bloodshot.mix_color(a, b, u)`.
- Edges flagged `TRI_SHARP_*` are left un-softened. Flag edges shared by two triangles, or a hairline shows.
- Randomness is `rnd(id, seed)`: the same input gives the same answer, so every frame agrees.

Run films through `studio`, which loads the engine's libraries (on Windows a bare .exe stops with 0xc06d007e). Leave out Bloodshot's `master`, `social-x`, `prores` and `web-vp9` presets; they force 1920x1080.
