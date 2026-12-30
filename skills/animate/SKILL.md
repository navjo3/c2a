---
name: animate
description: Makes a finished animated video (MP4 with sound) from one prompt, by writing a Bloodshot film. Use when the user asks for an animation, animated video or motion piece, wants a change to a film in films/, or approves a look to keep as a style.
license: MIT
compatibility: Needs a shell with Bash (Git Bash on Windows), FFmpeg, a C compiler toolchain, about 1.5 GB of disk, and a model that can view images. Tested on Windows 11.
---

# Animate

You write the film as Blood code: a pure function of time that draws shapes and places sounds. Bloodshot compiles and renders it. The user is the reviewer: show them the work and take their notes.

`studio` below means `scripts/studio` in this skill's own folder, run in Bash by its full path (Claude Code: `"${CLAUDE_SKILL_DIR}/scripts/studio"`). `studio help` lists every command. Paths such as `films/` and `videos/` are inside the workspace that `studio doctor` prints.

Scope for now: 2D pictures and sound effects or music. On-screen text, narration and 3D are planned for later; when a prompt asks for one, make the rest and say so.

## Making a film

1. **Shot plan.** Run `studio doctor` and `studio styles`. If the engine is missing, tell the user it is a one-time download of about 1.5 GB, and run `studio setup` once they agree. Installing any tool doctor lists is their call too. Pick length, canvas and style from the prompt (unstated: 6 s, 1080x1920; landscape 1920x1080). Tell the user in a few lines what you picked and what happens beat by beat. Done when every beat has a time, a cause and a visible reaction, and the last beat changes something.
2. **Start.** `studio new <film> --size WxH --seconds N [--style NAME]`. It compiles as it stands: `main.blood` is the film, `draw.blood` and `sound.blood` are its own copy of the kit. Read all three, and read [reference/craft.md](reference/craft.md) before drawing.
3. **Draw and animate.** Replace the placeholder one layer at a time: background, subject, action, secondary motion. After each layer run `studio check` and `studio stills`, and open the sheet. When Blood rejects something, read [reference/blood.md](reference/blood.md).
   Done when `check` says CLEAN, you have viewed a still of every beat, a `studio motion` sheet across every fast action, and one full-size frame of each face and hand, with nothing left that you would point out as wrong.
4. **Key frames to the user.** Show `work/<film>/keys.jpg` once, one frame per beat, with your file-sending tool or its full path, and wait for their answer. Skip the wait when they asked for the video straight away or this is a small change to a film they have already seen.
5. **Sound.** Fill `soundtrack()` from the same time constants as the picture. Run `studio sound <film> name:seconds:lowHz-highHz ...` with one cue per visible event. Done when audio_qa says PASS and every cue is clear. (A cue is compared with the moment just before it, so a quick repeat at the same pitch reads BURIED; judge it by its first strike.)
6. **Render.** `studio render <film>`, in the background when the film is longer than 8 s (about 13 s of rendering per second of 1080x1920 video). Done when it prints `final:` and you have viewed frames from the finished MP4.
7. **Hand over.** Give them `videos/<film>.mp4` the same way. Say what happens in it, the weakest part, and that you measured the sound but cannot hear it. Ask what to change.

## After the user has seen it

- **They want a change:** edit the film, repeat from the step it touches, render again. The previous video moves to `videos/old/`.
- **They like the look:** offer to save it. On a yes, follow [reference/styles.md](reference/styles.md). Their approval is the only way a style enters the library.

## Fixed points

- `engine/` stays at its pinned version, unmodified. Add what you need inside the film; change the engine only when a film cannot do it, and ask first.
- Characters are original. Any added audio file is CC0 or Pixabay, with source and licence written in `films/<film>/credits.txt`.
