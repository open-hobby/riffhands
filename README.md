# RiffHands

A piano, guitar and bass trainer in one web page. Open a MIDI, MusicXML or Guitar Pro file, connect your instrument, and play.

**Use it: <https://open-hobby.github.io/riffhands/>** Click **Connect piano** and allow MIDI access. Works in Chrome, Edge and Firefox-based browsers. Your files stay in your browser.

- Falling notes above a keyboard set to the size of your own (25 to 88 keys, or any custom range)
- Opens MIDI (`.mid`) and MusicXML (`.musicxml`, `.xml`, `.mxl`) files; repeats are played out, and fingering printed in the score is used
- Opens Guitar Pro tabs (`.gp`, `.gpx`, `.gp5`, `.gp4`, `.gp3`), with their playing marks
- Reads tabs and chord sheets written as plain text. Open the file, or copy the tab from a web page and paste it anywhere on this page
- **My songs** keeps every file you open in your browser, with search, your own names and one to five stars
- After a refresh, the song or exercise you had open is opened again
- **Wait for me** stops the song until you play the right notes
- Virtual hands with suggested fingering, on by default (**Show hands**, also in Settings), in full colour or as an outline
- **Show sheet** shows the written music below the keys (or at the top, in Settings), one row at a time like a page on a stand. A red line moves along the row (it can be hidden in Settings), the start of the next row is shown faded, and chord names stand above the notes
- **Exercises** opens a searchable list. Type any words, such as `pentatonic`, `left hand` or `bass slides`; the exercises for your instrument come first
- **Progress**: after each run you see accuracy, wrong and missed notes, timing, your last 20 tries and the bar to practise. A note within 0.1 s of the beat is on time. With *Wait for me* on, timing is measured from one note to the next. Results are kept in your browser, for exercises and your own songs
- **Level**: a pie next to every song and exercise fills up with how much of it you played, accuracy, timing and speed. 100% means all of it, without mistakes, on the beat, at full speed, with *Wait for me* off
- Eleven short two-hand coordination exercises for beginners, easiest first
- **Hanon**: the first 20 exercises of *The Virtuoso Pianist*, with the original fingering
- **Blues and jazz**: 12-bar blues, shuffle, walking bass, licks, 2-5-1 and jazz blues, plus two **jams** where the computer plays the band and the keys that fit are marked
- Practise both hands or one, at 25% to 180% speed

## Guitar

Choose **Guitar** under **Instrument** for a six-string fretboard. The fretting hand forms the chords, barres included, and the status line spells them out, for example `C: x 3 2 0 1 0`.

When single notes, picked one after another, belong to a common chord, the page recognises the chord, shows its name and lets the hand hold the usual shape from the first note. If a file asks for a stretch no hand can make, the notes out of reach are faded and the computer plays them.

A tab from Guitar Pro or MusicXML keeps its own strings, frets, tuning and capo. For other files the page works out where to play the notes. The playing marks are drawn on the falling notes, heard in the sound and acted out by the hand:

| Mark | Meaning | The hand |
| --- | --- | --- |
| H, P | Hammer-on, pull-off | The finger waits above the string and strikes, or snaps off it |
| Slanted line | Slide | The finger stays pressed and moves along the string |
| Curve with ½ or full | Bend | The fingers push the string sideways |
| Wavy line | Vibrato | The finger shakes the string |
| ↓ ↑ | Strum down or up | |
| PM, ×, ◇, T | Palm mute, dead note, harmonic, tap | |

The guitar exercises go from open strings and first chords to barre chords, slides, bends and a blues shuffle. A second set of 14 teaches the pentatonic scales: all five shapes of A minor, joining them along the neck, the major and blues versions, and a short solo.

Play along in one of three ways:

- **A real guitar:** click **Listen to my guitar** and allow the microphone or audio interface. The page checks the single notes and chords the song asks for, also while other strings ring on. If a chord is not right, it says which notes it could not hear. It can't tell which string you use for a note, and may let through a close relative of a chord, such as G7 for G. Use headphones, and tune first.
- **A MIDI guitar:** connect it and use **Settings → Set up my MIDI guitar**.
- **The mouse:** click the frets.

### Text tabs

The rhythm of a text tab comes from the counting line under the staff (`1 + 2 +` or `1 e & a`). Without one, it comes from where the frets stand in the bar. Hammer-ons, pull-offs, slides, bends, dead notes, triplets, repeats, tuning and capo are read. Chord sheets have no rhythm, so each chord gets one bar.

## Bass guitar

Choose **Bass guitar** under **Instrument** to see a four-string fretboard (E A D G) instead of the keyboard. The bass part of a MIDI file is picked for you, and each note gets a string, a fret and a finger. The column a note falls in is its fret, its colour is the string, and the letter is the note, which is also written on the fingertip that plays it. **Show sheet** shows bass clef with tab. Bass tabs show the same playing marks as guitar tabs. There are bass exercises, and the blues and jazz jams work on bass too.

Three ways to play along:

- **A real bass:** click **Listen to my bass** and allow the microphone or audio interface. Use headphones, so the page hears only you. The sound is not recorded and stays in your browser. Listening stays on after a refresh until you turn it off.
- **A MIDI guitar or bass:** connect it, then use **Settings → Set up my MIDI guitar** to match its octave and strings.
- **The mouse:** click the frets.

## Controls

| Key or mouse | Does |
| --- | --- |
| Space | Play or pause, wherever you are on the page |
| Enter | Use the selected button or setting |
| Up / Down | Scroll forward / back (hold to keep going) |
| Right / Left | Next / previous note |
| Mouse wheel or drag, on the falling notes | Scroll up (forward) / down (back) |
| Click or drag, on the sheet | Go to that note |
| Mouse wheel, on the sheet | Move back / forward |

To use it offline, download `index.html` and open it in Chrome or Edge. Put `guitar-pro.js` next to it if you want to open Guitar Pro files. Firefox-based browsers block MIDI for pages opened as a file.

Visits to the public site are counted with [GoatCounter](https://www.goatcounter.com), without cookies. It also counts which exercises and songs are played for 15 seconds or more. For people's own files it gets the title shown on the page and the instrument, never the file. It never gets sound or results. Turn it off under Settings, *Visitor statistics*. Offline copies and forks on another address are not counted.

Sheet music is drawn by [VexFlow](https://github.com/0xfe/vexflow) (MIT licence, included in the page).

Guitar Pro files are read by [alphaTab](https://github.com/CoderLine/alphaTab) 1.10.0 ([MPL 2.0](https://mozilla.org/MPL/2.0/)), in `guitar-pro.js`. The page loads it only when you open such a file.

Piano sound: [Salamander Grand Piano](https://archive.org/details/SalamanderGrandPianoV3) by Alexander Holm ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)), a selection of notes as MP3.

Bass sound: [Bass Guitar YR](https://freepats.zenvoid.org/ElectricGuitar/clean-electric-bass.html) by Andrea Biasior for FreePats (public domain, CC0).

The chord listening was tuned on recordings from [GuitarSet](https://zenodo.org/records/3371780) (CC BY 4.0). None of them are included.

Guitar sound: [FS Bridge Small](https://freepats.zenvoid.org/ElectricGuitar/clean-electric-guitar.html) from the FreePats project (public domain, CC0).
