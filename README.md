# Kleurwiel fretboard

Mobile-first guitar fretboard for learning music theory. Every note has a fixed colour on a
12-note colour wheel (A = yellow at the top, clockwise = higher in pitch, tritone = complementary colour).

- Tune each of the 6 strings separately, or pick a preset (E/E♭/D/C♯/C/B/A standard, drop and open tunings), and save your own tunings
- Key and scale (major, minor, modes, harmonic/melodic minor, pentatonics, blues) with note names or intervals
- Diatonic chords (I ii iii IV V vi vii°, triads or sevenths): tap one to see its tones on the neck
- Colour order: chromatic or circle of fifths
- Optional piano strip in the same colours
- Practice quiz (frets 0–12, full screen): find a note, find an interval, find all octaves; timer, streak and records, and triad drills
- Triads view: every major, minor, diminished or augmented triad shape of one root on adjacent string sets, with lines through each shape; tap a note outside the triad to make it the new root
- Triad drills after the "D system" idea: start from the D shape on G-B-E, move the highest note an octave down onto the next lower string, three times (and back up); or turn major into minor by moving the third
- Full-screen view of the neck with the current scale or triad, and a compact bar to change root and scale
- Solo: backing tracks from YouTube for the chosen key and scale family (a fixed list in `backing.js`, collected from YouTube searches); the player loads only after a tap and keeps playing in full-screen view. Opened as a local file, a tap opens the track on YouTube instead, because YouTube does not play embedded videos on `file://` pages
- Real acoustic guitar samples: press to let a note ring, release to damp it

Plain HTML/CSS/JS in one file (`index.html`), with no build step. Backing tracks are listed in `backing.js`. Settings are stored in `localStorage`.

## Run locally

Sample loading needs HTTP. From a `file://` URL the page falls back to a built-in string synth.

```sh
python -m http.server 8000
```

## Install on a phone

Open the GitHub Pages URL in Safari (iOS) or Chrome (Android), then choose *Add to Home Screen*.
The app then opens without the browser bars.

## Credits

Guitar samples in `snd/`: [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments) by
Nicholaus P. Brosowsky, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
They were trimmed to 4.5 s, converted to mono and renamed by MIDI note number.
