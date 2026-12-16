# Gemini Animation Studio

A Gemini-native adaptation of the visual direction and production workflows from [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills).

**This repository is for the Gemini app only.** It does not require Claude Code, a terminal, Colab, a notebook, an MCP server, or an external renderer.

## Important difference from Claude Code

Claude Code can run local shell commands and execute the original project's Python/JavaScript/FFmpeg rendering pipeline. Gemini Apps Skills are reusable instructions and uploaded reference files; Google's documentation says scripts requiring internet access and scripts that perform external actions are not supported inside Skills.

Therefore this adaptation teaches Gemini the original project's 16 visual directions and a consistent video-production workflow. It uses Gemini's own native video-generation capability when available in the user's Gemini experience. It does **not** pretend that uploading a Skill installs or executes the original rendering engine. If native video generation is unavailable, Gemini can still prepare storyboards, shot prompts, narration, captions, and source files, but those are not a rendered MP4.

## Install in Gemini

1. Open https://gemini.google.com on the web.
2. Open **Customize → Skills**.
3. Choose **Create → Upload**.
4. Upload the root `SKILL.md` file (or a ZIP with `SKILL.md` at its top level).
5. Review the skill and click **Create**.

Google currently permits one skill per upload. Keep this as one master skill containing all styles. Official instructions: https://support.google.com/gemini/answer/17094296

## Included visual directions

Roblox-inspired 3D, PS2-era game, Sims-inspired life sim, cinematic horizon film, Vox-style editorial collage, low-poly/PS1-N64, Minecraft-inspired voxel, polished 3D explainer, Kurzgesagt-style science vector, Dan Koe-style minimal line art, stick-figure explainer, map-route animation, exploded-view breakdown, animated graph, minimalistic graphics, and the Zach D Films naming variant.

There are 16 named styles and 15 distinct visual directions because the Zach D Films variant shares the polished 3D explainer direction.

## Upstream attribution

- Original project: https://github.com/artemnovitckii/claude-animation-skills
- Original author: Artem Novitckii
- Upstream license: MIT. Retain the upstream copyright and license notice when redistributing substantial portions of upstream code.
- This project is an independent adaptation and is not affiliated with Google, Anthropic, Roblox, Sony, EA, Mojang, or the creators referenced by style names.

## Status

- [x] Gemini-native master skill with all 16 named styles.
- [x] Honest capability boundaries: no false claim of executing original renderer scripts.
- [ ] Validate import and skill invocation in Gemini Apps.
- [ ] Test a short video using the native video-generation features available to the user's account.
