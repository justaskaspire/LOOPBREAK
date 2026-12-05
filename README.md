# LOOPBREAK — The Fractured Dimension

A portrait-first, mobile-friendly arcade roguelite built with vanilla HTML, CSS, and JavaScript. No framework, build step, external assets, or server required.

## Play

After GitHub Pages is enabled, the game will be available at:

https://justaskaspire.github.io/LOOPBREAK/

## Controls

- Touch and drag anywhere in the arena to move the energy core.
- The core automatically targets and attacks the nearest enemy.
- Collect cyan fragments dropped by enemies to gain XP.
- Choose one of three mutations whenever you level up.
- Avoid enemies, survive reality shifts, and beat your best score.
- Use the pause button to pause or end a run.

## Current prototype: v0.1

Included:
- Portrait mobile layout and touch controls
- Automatic targeting and projectile combat
- Normal and heavy enemies
- Health, XP, levels, and three-choice upgrades
- Eight upgrade types, including chain shots and orbiting shards
- Periodic reality-shift announcements and visual effects
- Score, kills, run timer, and locally saved personal best
- Pause, resume, restart, and game-over screens

## Technology

- HTML5 Canvas
- CSS
- Vanilla JavaScript
- Browser LocalStorage for the personal-best score

## Run locally

Open `index.html` in a modern browser. No install or build command is needed.

## GitHub Pages setup

Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub will publish the site.

## Notes

This is an early playable prototype. Reality shifts currently announce a new phase and add visual effects; they do not yet change the physics or arena rules. Permanent between-run progression, audio, daily challenges, and deeper enemy patterns are planned for later versions.
