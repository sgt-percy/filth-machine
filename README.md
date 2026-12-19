# Filth machine

A dubstep machine you play with big buttons, in manga style. It runs in the browser on a phone or a computer, with nothing to install.

**Play it:** https://sgt-percy.github.io/filth-machine/

Use headphones, and start with the volume down.

## How to play

1. Tap **Breakdown**, then **Build-up**.
2. While it's building, tap a drop to pick it. Tap it again to drop early, or tap Build-up again to keep climbing. The build sizes itself so the drop lands on the start of an 8-bar section.
3. Hold **Stutter**, **Tape stop**, **Crush** or **Drown** to wreck it. They work together.

- **Hits** are one-shot growls, lasers and air horns that land on the beat.
- **Growl** is a live bass pad. Left to right sets the wobble speed, up opens the mouth, and extra fingers add notes.
- **Lab** lets you rewrite any drop step by step, or lock one you like.
- The red button records a take, which you can save as an MP3.

Intros, breakdowns and drops change every time you tap them. Tapping Intro or Breakdown brings it in at the end of the current 8-bar phrase; tap again to go sooner.

On a computer: `Q` `W` `E` for intro, breakdown and build-up, `1` to `6` for drops, `A` to `;` for hits, hold `Z` `X` `C` `V` for effects, and space to start or stop.

The screen flashes briefly when a drop lands. Turning on reduced motion on your device stops that.

## About the code

Everything is in `index.html`: the sounds are synthesised in the browser, with no samples. It loads two fonts from Google Fonts, and an MP3 encoder (lamejs) only when you save a take.
