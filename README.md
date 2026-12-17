# Kleurwiel fretboard

Mobile-first guitar fretboard for learning music theory. Every note has a fixed colour on a
12-note colour wheel (A = yellow at the top, clockwise = higher in pitch, tritone = complementary colour).

- Tune each of the 6 strings separately, or pick a preset (E/E♭/D/C♯/C/B/A standard, drop and open tunings), and save your own tunings
- Key and scale (major, minor, modes, harmonic/melodic minor, pentatonics, blues) with note names or intervals
- Diatonic chords (I ii iii IV V vi vii°, triads or sevenths): tap one to see its tones on the neck
- Colour order: chromatic or circle of fifths
- Optional piano strip in the same colours
- Practice quiz (frets 0–12, full screen): find a note, find an interval, find all octaves; timer, streak and records
- Real acoustic guitar samples: press to let a note ring, release to damp it

Plain HTML/CSS/JS in one file (`index.html`), with no build step. Settings are stored in `localStorage`.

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
