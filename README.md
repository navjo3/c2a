# Animate: turn a text prompt into an animated video

A plugin for Claude Code and other AI coding agents. Describe a scene, and your agent draws it, animates it, adds sound and gives you an MP4.

<img src="docs/country_ride.gif" width="240" alt="A cyclist rings a bell, birds take off from a fence, and the rider waves at them">

> "A person riding a bicycle down a plain road, 6 seconds"

<img src="docs/misty_forest_frame.jpg" width="240" alt="Sunbeams spilling past a large tree trunk into a misty forest with ferns">

> "make an animation where we are in a forest. It is a shot where we are very close to the woods. We are inside the woods. From the woods, we slowly move the camera from right to left, and you see the sun slowly spilling through the trees. That will be the shot. It is a very moody, natural looking aesthetic where the sunshine light should look like it is going through the mist, so you can see the light refraction happening, and it should be in a short format with a 6-second loop. It doesn't have to be a loop."

![Six frames of the forest film: the sun comes out from behind a trunk, dims behind a thin tree, then opens up again](docs/misty_forest.jpg)

Your AI coding agent writes the film as code: every shape, movement and sound. [Bloodshot](https://github.com/anomalyco/bloodshot) turns that code into an MP4. No video-generation service, stock footage or image files are involved, so every detail can be changed by asking.

It works as a **Claude Code plugin** and as a standard **Agent Skill** for other agents, such as Codex, Cursor, GitHub Copilot and Gemini CLI.

## What you need

- **Windows 11.** This is the only system it has been tested on. Bloodshot also supports macOS (Apple Silicon) and Linux, and the scripts allow for them, but nobody has tried this there yet.
- **An agent that can run commands and look at images.** It checks its own drawings, so a text-only model will do poorly.
- About **2 GB of free disk** for the engine, plus these free tools:

| Tool | Why |
|---|---|
| [Git for Windows](https://git-scm.com/download/win) | Downloads the engine and provides Bash |
| [LLVM](https://github.com/llvm/llvm-project/releases) 19 or newer | Compiles films |
| [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with "Desktop development with C++" | Compiles films |
| [Vulkan SDK](https://vulkan.lunarg.com/sdk/home) | Compiles graphics code |
| [FFmpeg](https://ffmpeg.org/download.html), on your PATH | Makes and checks the MP4 |

On macOS or Linux, follow Bloodshot's [setup guide](https://github.com/anomalyco/bloodshot/blob/dev/docs/setup.md) for the tools.

## Install

### Claude Code

```
/plugin marketplace add navjo3/c2a
/plugin install animate@c2a
```

Then start a new session.

### Other agents

Copy the `skills/animate` folder into your agent's skills folder. `.agents/skills/` inside your project works for Codex, Cursor, GitHub Copilot and Gemini CLI:

```bash
git clone https://github.com/navjo3/c2a
mkdir -p my-project/.agents/skills
cp -r c2a/skills/animate my-project/.agents/skills/
```

Restart the agent so it finds the skill.

**Agent has no skills support?** Clone the repo, open it in your agent and say: *"Read skills/animate/SKILL.md and follow it to make: ..."*

### First run

The first time, your agent offers to download the engine (about 1.5 GB, once). To do it yourself:

```bash
skills/animate/scripts/studio setup
skills/animate/scripts/studio doctor
```

`doctor` lists anything missing.

## Use it

In Claude Code:

```
/animate:animate a paper boat sailing down a rainy street, 8 seconds
```

In any agent, plain words work too: *"Make an animation of a paper boat sailing down a rainy street."*

1. The agent tells you the length, shape and story it picked.
2. It draws and animates, checking its own frames.
3. It shows you the key frames once and waits for your OK.
4. It adds sound, renders and gives you the MP4.
5. You ask for changes in plain words. Earlier versions are kept.

If you don't say otherwise, you get 6 seconds of vertical 1080x1920 video at 60 frames a second. Ask for any length, or for widescreen. On a mid-range laptop (Ryzen 5 5600H, GTX 1650), rendering takes about 13 seconds per second of video, on top of the time the agent spends drawing.

### Styles

When you like a look, say *"save this style"*. Later: *"a kid flying a kite, in the golden_countryside style"*. One style is included:

![Five frames of the golden_countryside style](docs/golden_countryside.jpg)

Without a style, the agent designs a look from your prompt.

### Where things go

Everything lands in a workspace folder: `~/animate-studio`, unless you work inside a folder that already has an `engine`, or set `ANIMATE_HOME`.

| Folder | Contents |
|---|---|
| `videos/` | Finished MP4s; replaced versions in `videos/old/` |
| `films/` | The code of each film |
| `work/` | Previews, safe to delete |
| `engine/` | Bloodshot |

## Limits

- 2D only. On-screen text, narration and 3D are not included yet.
- Each frame holds 4,096 triangles, so very crowded scenes need simplifying. The checker catches this.
- The agent can measure sound but not hear it. Listen before you publish.
- Quality varies by subject and by model. Characters are drawn fresh unless a style already has them.

## Commands

Your agent runs these for you, and you can too. `studio help` shows all of them.

| Command | Does |
|---|---|
| `studio new <film>` | Starts a film from a small working one |
| `studio check <film>` | Compiles it and checks every frame |
| `studio stills <film> 0 1.5 3` | Draws those moments |
| `studio sound <film>` | Makes and tests the soundtrack |
| `studio draft <film>` | Quick half-size video |
| `studio render <film>` | Final video, checked |

## How it is packaged

```
.claude-plugin/plugin.json        makes the repo a Claude Code plugin
.claude-plugin/marketplace.json   lets people install it from GitHub
AGENTS.md                         entry point for any agent opening the repo
skills/animate/SKILL.md           the workflow, in the open Agent Skills format
skills/animate/scripts/studio     the command behind every step
skills/animate/kit/               drawing and sound helpers, and the starter film
skills/animate/reference/         craft and language notes, read when needed
skills/animate/styles/            saved looks
```

**Publishing a change:** edit, raise `version` in `plugin.json`, commit and push. People get it with `/plugin marketplace update c2a` and then `/plugin update animate@c2a`.

## Credits and licence

[MIT](LICENSE). The engine is [Bloodshot](https://github.com/anomalyco/bloodshot) (MIT) and its language is [Blood](https://blood-lang.org/). `studio setup` downloads them, and the libraries they need, from their own sources; this repo contains none of them. They keep their own licences.
