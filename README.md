# Gemini Animation Skills

A Gemini-first adaptation of the 16 procedural animation workflows from [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills).

**Status: foundation / adaptation in progress.** This repository is not yet a drop-in replacement for the original Claude Code plugin. Gemini Skills provide instructions; they do not run the original Claude shell commands or execute its renderer. The intended architecture separates:

1. **Gemini Skill** — creative direction, story beats, continuity, production specs and code generation.
2. **Google Colab renderer** — installs dependencies, builds scenes, renders previews/final MP4s and exports files.
3. **Shared animation engines/assets** — adapted from the MIT-licensed upstream project, with attribution and upstream license retained.

## Included styles

Roblox, PS2, Sims, Anthropic horizon film, Vox paper collage, low-poly, Minecraft, Zach 3D Films, Kurzgesagt, Dan Koe, stick figure, map route, exploded breakdown, graph and minimalistic graphics. The upstream `zach-d-films` name is an alias of `zach-3d-films`, so there are 15 distinct visual workflows across 16 named skills.

## Gemini installation

The master skill is in `gemini-skill/SKILL.md`.

1. Open Gemini on the web: https://gemini.google.com
2. Open **Settings & help → Personalization → Skills** (the exact label may vary by rollout).
3. Choose **Create → Upload**.
4. Upload `gemini-skill/SKILL.md` or a ZIP containing it at the ZIP root.
5. Review the imported skill and choose **Create**.

Google currently documents that Skills are available in the Gemini web app and that uploaded skills can include a `SKILL.md` or a ZIP/folder containing one. Skills that require Internet access are not supported inside the Gemini Skills execution environment. Use Colab for rendering and dependency downloads. See [Google's instructions](https://support.google.com/gemini/answer/17094296).

## Rendering

Rendering is not available merely by uploading a Skill. The companion Colab notebook and renderer are being added separately. Do not expect the Skill alone to produce an MP4.

## Upstream

- Original project: https://github.com/artemnovitckii/claude-animation-skills
- Original author: Artem Novitckii
- Upstream license: MIT. See `LICENSE` when included in this repository.
- This adaptation is independent and is not affiliated with Anthropic, Google, Roblox, Sony, EA, Mojang, or any other referenced brand.

## Roadmap

- [x] Confirm upstream structure and 16 skill names.
- [x] Create Gemini master skill with routing across all styles.
- [ ] Adapt and package the individual style instructions.
- [ ] Bring over the required renderer and asset engines with attribution.
- [ ] Build a restart-safe Colab notebook.
- [ ] Test Roblox preview end-to-end before enabling the other styles.
