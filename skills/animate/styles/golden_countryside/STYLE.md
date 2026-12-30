# golden_countryside
summary: Warm flat-shaded storybook countryside in late sun, with a cheerful cyclist, birds and rolling parallax hills.
From film `country_ride`, engine bfb26d3. Full code in `source/`, look in `frames.jpg`. Approved by the user on 2026-12-30.

## Feel
Breezy, kind, unhurried. A small everyday act gets a delighted reaction from the world. Ends on a wave, not a joke.

## Colours
- Sky: 70,156,205 at the top, 150,208,222 in the middle, 255,226,176 at the horizon. Sun 255,250,224 with a 255,221,150 glow.
- Far to near land: blue ridge 150,178,196; grey-green 126,166,164; green 134,178,112; meadow 116,164,82; hay 238,200,104 to 222,170,74; near verge 98,146,62 to 42,92,54.
- Road 126,124,136 to 88,88,106 with cream paint 240,232,214.
- Subject owns the saturated colours: coral coat 244,106,70, gold scarf 255,200,76, navy jeans 58,78,128, teal frame 28,158,146.
- Shadows and far limbs shift toward deep blue, never plain black.

## Shapes and faces
- No outlines. Every shape is a soft-cornered blob with a light-to-dark gradient from top to bottom.
- Real body proportions: 1.75 m to the top of the head, head radius 0.15 m, thigh 0.435, shin 0.415.
- Side-on face: pointed nose, one tall dark eye with a highlight, thin brow, blush, a smile that opens to a laugh.
- One or two storybook props carry charm: basket of flowers, bread, brass bell.

## Light and depth
- Sun low, behind and to the right. Ground shadow is a wide, soft navy glow.
- Scroll depths: ridges 0.03 and 0.06, hills 0.14, trees 0.24, field 0.55, fence 0.84, subject 1.0, near flowers 1.2.
- Subject is about half the frame height, wheels at 158 points above the bottom edge.

## Movement and timing
- Travel 800 points a second at 225 points per metre. Camera pushes in 13% over the film and tilts 30 points as eyes go up.
- Chain of cause and effect: bell 2.1 s, birds turn heads 0.02 s later, leave 0.1 to 0.3 s later, rider looks up 0.28 s after the bell, coasts at 3.3 s, waves from 3.8 s.
- `snap` for the look up and the arm raise; `ease` for the camera and coasting.
- Scarf and hair ripple at 11 radians a second; jacket puffs at 13; the bike trembles about 1 point.

## Sound
- `gc_tune` plucked strings at -13 dB, G major, 100 bpm; three quiet overlapping gusts of 380 to 820 Hz.
- Two bell strikes 0.17 s apart, brushed wing beats at about 16 a second, short bird calls between 2.9 and 4.7 kHz.
- Freewheel ticks at about 18 a second appear only once pedalling stops. Master at -16.

## Parts in parts.blood
- Scenery, back to front: `gc_sky`, `gc_clouds`, `gc_hills`, `gc_fence`, `gc_road`, subject, `gc_verge`. All take a `GcCam`; the moving ones take `dist`, points travelled.
- Whole cyclist: `gc_cyclist` with a `GcPose`. Recolour through `GcLook` from `gc_look()`.
- Other people: `gc_upper`, `gc_arm`, `gc_leg`, `gc_head`, `gc_torso`, placed with a `GcSpace`. `GcFace.helmet: false` shows hair.
- Birds: `gc_bird_sit`, `gc_bird_fly`, `gc_takeoff`. Single tree: `gc_tree`.
- Budget: `country_ride` hit the 4,096-triangle limit while it was being made; drop spokes, trees or the verge when adding a second character.
- The parts expect the kit's `draw.blood`. Character faces right.
