# Mist

*Produced by gypsycake using Claude Opus 5.5, 30 December 2026.*

A calm touch-and-sound toy for phones. The screen is black; touch it and soft mist fizzes around your finger, drag and you leave coloured trails of cloud, and every finger plays its own gentle note.

## Play

- **Start screen:** https://gypsycake.github.io/mist/ (choose Intro, Mist, Mist together or Mist dance)
- **Guided introduction:** https://gypsycake.github.io/mist/mist_introduction.html
- **Mist:** https://gypsycake.github.io/mist/mist.html
- **Mist together (play with others):** https://gypsycake.github.io/mist/mist_together.html
- **Mist dance (hold the phone and move):** https://gypsycake.github.io/mist/mist_dance.html

Best on a phone, in Chrome or Safari, with the sound up (or headphones). Tick **Mic features** on the start screen to use the "shhh" and singing controls; the microphone is never used otherwise.

## How it plays

- **Size of the shape you trace** sets the volume.
- **Speed** sets how fast the sound breathes.
- **Height** makes notes brighter towards the top.
- **The right-hand side** brings in a soft shush.
- **Moving up and down** spreads each note into wider intervals; side to side keeps it tight.
- **Holding still and rocking a finger** adds vibrato.
- **Flicking a finger off the screen** lets its note glide on and fade.
- **Tapping** rings a bell and ripples the black; resting fingers on the screen raises the note you tap.
- **More fingers** add higher notes that always harmonise (up to ten).
- **Saying "shhh"** brings mist up from the bottom with a wind sound (softly for a wisp, louder for a rush).
- **Singing while drawing a V** switches on a pan flute that follows your voice and moves the notes into your key; singing while drawing a ^ switches it off.
- **Tilting the phone** rolls the mist downhill and plays a brass note for each side (two together at the corners).

The microphone and tilt features are off until you tick **Mic features** or **Tilt features** on the start screen. The silent angle for tilt slowly follows how you hold the phone.

Mist together has no microphone or tilt features.

Mist dance: hold the phone flat and tap to start (that sets where tilt is silent). Tilt rolls the mist and plays brass, as in Mist. Quick moves ring bells: the corner or side that's lowest just before the flick sets the note, whichever way you flick; with the phone nearly flat, the direction of the flick sets it instead. Face down, moving makes the sound of wind. Hold a thumb on the screen and the phone's movement draws with its note; swiping another finger up (or down) the screen moves all the notes up (or down) a step; more fingers resting still add their notes and draw with the same movement. Bells stay silent while any finger is down. Add `#debug` to see the readings.

## Files

- `index.html` – start screen
- `mist.html` – Mist
- `mist_introduction.html` – step-by-step introduction
- `mist_together.html` – Mist together (multiplayer)
- `mist_dance.html` – Mist dance
- `mist_dance_dev.html` – Mist dance, development version
- `mist_lite.html` – test page for the sound and visual quality levels
- `soundtest.html` – sound test page

Each page is a single self-contained HTML file (Mist together loads PeerJS to connect players).
