<div align="center">
  <img src="assets/brand/elite-tabs-mark.svg" width="72" alt="Elite Tabs logo mark" />
  <h1>Elite Tabs</h1>
  <p><strong>From guitar audio and music files to a score you can review, edit, and practice.</strong></p>
  <p>
    <a href="https://elitetabs.zyther.dev">Visit Elite Tabs</a> ·
    <a href="https://elitetabs.zyther.dev/studio">Open the Studio</a> ·
    <a href="https://elitetabs.zyther.dev/players">Explore file readers</a> ·
    <a href="https://elitetabs.zyther.dev/docs">Format guide</a>
  </p>
</div>

![Guitar audio transformed into a score and tablature](assets/illustrations/audio-to-score.jpg)

Elite Tabs is a browser-based music workspace for guitarists. Open a compatible audio file to get note suggestions, or import an existing music score or tablature. Review the result, make corrections, practice with playback, and export your work.

> This repository is a public-facing introduction and resource collection. **The Elite Tabs product source code is maintained in a separate private repository and is not included here.** Public visibility of this repository does not grant permission to reuse the Elite Tabs name, logo, or artwork.

## What you can do

- **Explore and review music files:** Open MSCZ, MSCX, MusicXML/MXL, MIDI, Guitar Pro, PowerTab, and ABC files in your browser.
- **Turn guitar audio into a draft score:** Analyze compatible guitar audio and inspect suggested notes in tablature and standard notation. The transcription is a starting point to review, not a guarantee of perfect results.
- **Edit the score:** Adjust pitches, rhythm, strings, frets, tuning, capo, voices, and supported musical markings.
- **Practice a passage:** Play the original audio or score synth, adjust tempo, use a metronome, and loop a section.
- **Export your work:** Save a portable Elite Tabs JSON project or export MIDI, MusicXML, and PDF.

## Supported music formats

| Format | Common extensions | Import | Export |
| --- | --- |:---:|:---:|
| MuseScore | `.mscz`, `.mscx` | Yes | — |
| MusicXML | `.musicxml`, `.xml`, `.mxl` | Yes | Yes |
| MIDI | `.mid`, `.midi` | Yes | Yes |
| Guitar Pro | `.gp3`–`.gp8`, `.gpx`, `.gp` | Yes | — |
| PowerTab | `.pt2`, `.ptb` | Yes | — |
| ABC notation | `.abc` | Yes | — |
| Elite Tabs project | `.json` | Yes | Yes |
| PDF | `.pdf` | — | Yes |

Some features are adapted or omitted when the source format contains notation the editor does not support. Check the [format guide](https://elitetabs.zyther.dev/docs#formatos) for details before relying on a conversion.

## Get started

1. Visit the [Elite Tabs Studio](https://elitetabs.zyther.dev/studio).
2. Open a compatible audio file for analysis, or import a music file using the format import controls.
3. Review the notes, timing, tablature, and notation. Correct anything that does not match the source.
4. Use playback, tempo controls, and loop points to practice a passage.
5. Export the score or save an Elite Tabs JSON backup.

For a step-by-step walkthrough, see the [Usage Guide](docs/USAGE_GUIDE.md).

![A guitarist practicing with tablature, a metronome, and a looped measure](assets/illustrations/practice-session.jpg)

## Privacy and storage

Elite Tabs is designed to process audio and imported files in your browser. The original audio is not uploaded to the service, and it is not included in score exports. Scores are saved in the local storage of the browser on your device; they are not synced automatically between devices. Export a JSON backup if you want to keep a portable copy.

## Languages

The product interface is available in Portuguese (Brazil), English, and French.

## Project and ownership

Elite Tabs is created and maintained by **Zyther Dev**.

- Website: [elitetabs.zyther.dev](https://elitetabs.zyther.dev)
- Project owner: [Zyther Dev](https://zyther.dev)
- GitHub: [@zytherdev](https://github.com/zytherdev)

## Public repository contents

This repository contains a product overview, a user guide, and selected brand and illustration assets. It does **not** contain the Elite Tabs application source, build pipeline, models, or runtime dependencies. No open-source license is granted for the product branding or artwork by publishing these materials here.
