# Filth Factory

A dubstep machine you play with big buttons, in manga style. It runs in the browser on a phone or a computer, with nothing to install.

**Play it:** https://sgt-percy.github.io/filth-machine/

Use headphones, and start with the volume down. The music pauses when you leave the page and picks up where it was when you come back.

## How to play

1. Press **Play**. Every set opens differently: an intro or a breakdown, with a new drop cued up. Then tap **Build-up**.
2. While it's building, tap a drop to pick it. Tap it again to drop early, or tap Build-up again to keep climbing. The build sizes itself so the drop lands on the start of an 8-bar section.
3. Hold **Stutter**, **Tape stop**, **Crush** or **Drown** to wreck it. They work together. Crush digs deeper on every beat you hold it. Hold Tape stop until it stops dead, and when you let go it spins back up and slams back in on the beat.

- **Hits** are one-shot growls, lasers and air horns that land on the beat.
- **Growl** is a live bass pad. Left to right sets the wobble speed, up opens the mouth, and extra fingers add notes.
- **Lab** lets you rewrite any drop step by step, pick its drum kit, or lock one you like.
- The red button records a take, which you can save as an MP3.

## Filthmas

From December 1 to January 6 the factory dresses up for Christmas: six new drops (Sleighed, Krampus, Naughty, Carol, Coal and a Gift box that's different every time), sleigh bells on everything, riffs from ten famous Christmas tunes, carols on the glockenspiel, timpani, a choir and church bells in the build-ups, reindeer hooves and a whip crack, a HO HO HO before the drop, a choir singing Joy, its own Growl voices (Krampus, Jingle and Choir), and a Santa hat on the DJ. Tap **Xmas** at the top left to switch it off or back on, any time of year.

## Auto DJ

Tap **Auto DJ** at the top left, or say yes when the Foreman offers, and he plays a continuous mix by himself: intros, breakdowns, builds and drops in a sensible order, with switch-ups, surprise drops and the odd stutter or tape stop. Every change still lands on the 8-bar phrase.

While he has the controls, play Hits, Growl and the effects over the top. Tap any section or drop and he plays your pick, then carries on from there. Tap Auto DJ again to take the controls back.

Intros, breakdowns and drops change every time you tap them, each new tune comes in its own key, and drops switch between five drum kits. Tapping Intro or Breakdown brings it in at the end of the current 8-bar phrase; tap again to go sooner.

On a computer: `Q` `W` `E` for intro, breakdown and build-up, `1` to `6` for drops, `A` to `;` for hits, hold `Z` `X` `C` `V` for effects, `M` for Auto DJ, and space to start or stop.

The screen flashes briefly when a drop lands. Turning on reduced motion on your device stops that.

## About the code

Everything is in `index.html`: nearly all the sounds are synthesised in the browser, plus a few public domain recordings like the air horn. It loads two fonts from Google Fonts, and an MP3 encoder (lamejs) only when you save a take.
