# Craft

## Movement
- Every action is anticipation, action, overshoot, settle. `snap` gives the overshoot, `ease` the calm moves. Fast parts take 4 to 10 frames.
- Tie motion to its cause: wheel angle is distance / radius, a foot stays planted while the body passes over it, knees and elbows come from `joint`.
- Keep every value continuous: a pose that switches between two frames renders as a double image. Start a landing wobble from zero with `sin`.
- Offset the parts. Body leads, head follows 2 to 4 frames later, hair and cloth (`Ribbon`) after that.
- Something small is always alive: breathing, blinking, drifting cloud, a swaying plant. Give each its own rhythm.
- A character reacts with the face as well as the body: brows, eyes and mouth change on the beat.

## Picture
- Compose for a phone: subject 40 to 60% of the frame height, light behind dark or dark behind light.
- One light direction, 5 to 7 colours, gradients top to bottom on every large shape. Far layers paler and nearer the sky colour.
- Build people and animals from `blob` and `limb` outlines with real proportions; a face needs brow, eye with highlight, nose, mouth and cheek.
- Parallax sells depth: give each layer its own `plane(t, depth)` and scroll distance `speed * depth * t`. Things that touch (road and its grass, feet and ground) share one plane.
- Extend ground, sky and near layers past the frame so camera moves never uncover an edge.

## Triangle budget
4,096 per frame. Past it, shapes painted last vanish; `studio check` reports this as `dropped_shapes`. To cut: skip anything off screen, use fewer sides on small ovals, swap a chain of ovals for a `Ribbon`, replace glows with a gradient `band`.

## Sound
- Each visible event gets a sound at the same constant, slightly different every time it repeats.
- Effects sit on top; music sits under them. `Score` strings mixed near -13 dB leave room for effects.
- Beds (`gusts`) stay quiet. Let the film breathe: a gap before a big hit makes it land.
- Worked example with music, bell, wings and freewheel: `styles/golden_countryside/source/main.blood` in this skill.
- More instruments and effects: `engine/skills/bloodshot/references/sound.md`.
