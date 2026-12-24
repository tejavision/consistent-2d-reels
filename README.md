# Consistent 2D Reels

**An instruction file for AI coding agents that plan and produce vertical 2D cartoon educational reels with characters that stay the same across episodes.** Not a renderer and not a video file: a skill prompt, a style guide and a reference contact sheet that an agent reads before it writes a script, builds reusable vector characters and animates them.

Built for short educational videos in Telugu or English, 60 to 90 seconds, 1080x1920.

![Style reference](references/style-contact-sheet.jpg)

*The reference contact sheet: character proportions, line weight, palette and staging, kept for visual reference only.*

## Use it

1. Copy this folder into your project's `.agent/skills/` directory if your agent version supports that location.
2. If it does not, open the folder in your workspace and ask the agent to read `SKILL.md` and its references.
3. Then ask for the video you want.

Example request:

> Read consistent-2d-reels/SKILL.md and follow it. Create an original 75-second Telugu educational animation about how the first telescope changed astronomy. Use reusable vector assets, save all source files, render a preview, then export the final reel. Reuse the approved character style for future episodes.

Keep approved assets in a persistent project folder and back it up. For later episodes, point the agent at that same folder so the characters stay consistent.

Rendering depends on the tools you have installed, your compute and your audio assets. The skill tells the agent to pick a renderer that exists rather than assume one.

## What is in it

- `SKILL.md` - the skill: workflow, rules, what to verify, what never to claim
- `references/style-guide.md` - the visual rules: proportions, palette, staging, captions
- `references/style-contact-sheet.jpg` - the visual reference sheet

The contact sheet is a visual reference from an uploaded video, not a reusable animation rig.

## License

MIT. See [LICENSE](LICENSE).

## Feedback

Tried it on a topic and the characters drifted, or the agent ignored the staging rules? [Open an issue](https://github.com/tejavision/consistent-2d-reels/issues/new) with the prompt you used.
