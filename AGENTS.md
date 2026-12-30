# Animate

This repo is one Agent Skill, `skills/animate`, packaged as a Claude Code plugin.

- **Asked to make or change an animation:** read `skills/animate/SKILL.md` and follow it.
- **Asked to change the skill itself:** keep it agent-neutral. Name a tool only as an example, reach files by paths relative to the skill folder, and keep `scripts/studio` working in Bash 3.2 and Git Bash.
- After changing `scripts/studio` or `kit/`, run `studio new smoke_test --seconds 2`, then `check`, `stills` and `sound` on it, look at the sheet, and delete the test film.
- `engine/`, `films/`, `videos/` and `work/` are each person's own workspace and stay out of git. A new engine version means changing `ENGINE_COMMIT` in `scripts/studio` and re-testing every saved style.
