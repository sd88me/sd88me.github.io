---
name: sd88me-release
description: Checklist for developing or releasing an SD88ME plugin, module or tool. Use whenever a new SD88ME plugin is created, renamed, made public or released, so the website (sd88me.github.io), its sigil and the asset pack are updated together.
---

# Releasing an SD88ME plugin

Every new plugin, Schwung module or tool gets a sigil and a place on the website. Do these steps as part of the release, not afterwards.

## 1. Assign a sigil
- The sigil is a Lissajous figure set by a ratio `a:b` (coprime, 1–9). Every plugin has a unique ratio.
- Check the ratios already taken in `brand/assets/sigils/sigils.json` in sd88me.github.io and pick an unused one.
- An Ableton Move (Schwung) version of an MPC plugin shares the MPC plugin's sigil.
- Generate SVGs in ink `#17140F`, cream `#F6EBDD` and orange `#FF5A1A` (100×100 viewBox, stroke 4) plus 128 px PNGs, using the same formula as the existing files:
  `x = 50 + 40·sin(a·t + φ)`, `y = 50 − 40·sin(b·t)`, `φ = π/(2b+1)` (`π/4` when a = b).
- Add the entry to `sigils.json` (`name`, `file`, `ratio`, `status`: `upcoming` or `released`) and rebuild `brand/SD88ME-assets.zip` with a single top folder `SD88ME-assets/`.

## 2. Use the sigil in the plugin
- Put the sigil in the plugin's MPC skin (next to the name or in a corner): cream on dark screens, orange for the active state.
- Use `brand/assets/skin/png/badge-*.png` for the SD88ME corner badge.
- Keep the folder name `sd88me - VST - <Name>`.

## 3. Update the website
In `index.html` of sd88me.github.io:
- Add an entry to the `MPC` list (or `SCHWUNG`) with `n`, `cat` (circuit, emulator, synth, effect, sequencer, tool), `origin` (original, or port with `by:` crediting the engine), `method` label, `r:[a,b]` matching the sigil, `img`, `repo` and a one-line `l` description.
- Add a screenshot to `img/` as WebP, 960 px wide.
- For originals: add a feature page (`P[...]`) and a manual (`MANUALS[...]`, plus its key in `MANUAL_KEYS`).
- Optionally update `FEATURED` and `HEROES` at the top of the script.
- Copy style: short, plain, no hype; never explain the name.

## 4. Ship
- Commit on a branch, check the page renders (no console errors, no horizontal scroll on a phone), merge to `main`.
- Note the release in the plugin's README with a link to its page on sd88me.github.io.
