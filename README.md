# Slice & Balance

A minimalist HTML5 geometry puzzle game where you swipe across floating polygonal gems to slice them into exact target ratios (`1:1`, `1:2`, `2:3`, `1:3`, `1:4`, and more).

**[Play Live](https://yoriv.github.io/slice-and-balance/)**

## Screenshots

| Start Screen | Mid-Swipe Slicing | Balanced Result |
| :---: | :---: | :---: |
| [screenshots/start.png] | [screenshots/slicing.png] | [screenshots/result.png] |

## Features

- **Exact Polygon Slicing:** Real-time convex polygon half-plane clipping with shoelace area calculation and centroid labeling.
- **50 Progressive Levels + Endless Mode:** Progress from simple squares and triangles to rotated and stretched 3–8 sided gems.
- **Tactile Game Feel:** Glowing blade ribbon trail, live diamond intersection markers, slash flash, shockwaves, spring-separated pieces, and an interactive balance beam.
- **Synthesized Audio & Music:** Procedural Web Audio API sound effects and looping ambient soundtrack (`Cmaj7 → Am7 → Fmaj7 → G6`) with independent Music and Mute toggles.
- **Zero-Asset Single File:** Everything lives in a single `index.html` with no external media downloads, safe `try/catch` `localStorage`, and responsive mouse/touch controls.
- **Poki SDK Ready:** Includes `PokiAdapter` hooks for `gameplayStart`/`gameplayStop`, `commercialBreak`, and `rewardedBreak` with ad-blocker-safe fallbacks.

## Controls

| Action | Input |
| :--- | :--- |
| Slice shape | Mouse drag or touch swipe |
| Toggle Target Guide (hint) | `H` or Lightbulb button |
| Retry current cut | `R` or Retry button |
| Next level / Advance | `Space` or `Enter` |
| Toggle background music | `B` or Music button |
| Mute / Unmute all audio | `M` or Speaker button |

## Run Locally

Just open `index.html` in any modern browser—no build step or server required.

## Tech Stack

- HTML5 Canvas 2D
- Vanilla JavaScript
- Web Audio API
- Poki SDK v2
