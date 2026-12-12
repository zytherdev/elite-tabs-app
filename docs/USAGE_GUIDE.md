# Elite Tabs Usage Guide

This guide walks through the main ways to use Elite Tabs: opening existing music files, drafting tablature from guitar audio, reviewing a score, practicing, and exporting.

- [Open the Studio](https://elitetabs.zyther.dev/studio)
- [Browse supported readers](https://elitetabs.zyther.dev/players)
- [Read format details and limitations](https://elitetabs.zyther.dev/docs)

## 1. Choose a starting point

Elite Tabs supports two common starting points:

- **An existing score or tablature:** Import MSCZ, MSCX, MusicXML/MXL, MIDI, Guitar Pro, PowerTab, or ABC.
- **A guitar audio recording:** Open a compatible audio file in Studio and run audio analysis to generate note suggestions.

The original audio and imported files are processed in the browser. You do not need to create an account to try the Studio.

## 2. Import a music file

1. Open the [Studio](https://elitetabs.zyther.dev/studio).
2. Open the workspace tools and choose the import control for your file type.
3. Select the file from your device.
4. Wait for the import to finish, then inspect the resulting score and any warnings.

The importer creates an editable score from the musical information it recognizes. A file can contain notation details or effects that are not represented in the editor, so check the limitations for the format you are using.

### Format pages

- [MSCZ reader](https://elitetabs.zyther.dev/players/mscz)
- [MSCX reader](https://elitetabs.zyther.dev/players/mscx)
- [MusicXML reader](https://elitetabs.zyther.dev/players/musicxml)
- [MIDI reader](https://elitetabs.zyther.dev/players/midi)
- [Guitar Pro reader](https://elitetabs.zyther.dev/players/guitar-pro)
- [PowerTab reader](https://elitetabs.zyther.dev/players/powertab)
- [ABC reader](https://elitetabs.zyther.dev/players/abc)

## 3. Draft a score from guitar audio

1. Open the Studio and choose **New audio**.
2. Select a compatible audio file.
3. Run **Analyze audio** and wait for the note suggestions.
4. Review the generated notes against the recording. The analysis is a draft: noisy recordings, distortion, chords, strong polyphony, and full-band mixes can reduce accuracy.

Audio analysis does not identify the original string and fret with certainty. Treat suggested fingerings and techniques as editable starting points.

## 4. Review and edit notes

Select a note in the score to open its editing controls. Depending on the selected event and format, you can adjust:

- Pitch, duration, rhythm, and tempo-related details.
- Guitar string and fret, tuning, and capo.
- Voice or part assignment and supported articulations.
- Review or confirmation status for notes that need attention.

Switch between tablature and standard notation to compare views of the same score. Use Undo if an edit or import does not give the result you want.

## 5. Practice with playback

- Choose **Original** to listen to the audio you opened, or **Tab synth** to hear the score as notes.
- Adjust playback speed or the score tempo as needed; playback speed and score BPM are separate controls.
- Use the metronome and count-in to establish a steady pulse.
- Set loop points around a passage and repeat it while checking the score.

The tab synth plays note pitches and is not intended to reproduce realistic guitar tone or every articulation. A loop may have a small restart gap; it is a practice feature, not a gapless audio-editing tool.

## 6. Export or back up your score

Use the export controls in Studio to create:

- **Elite Tabs JSON** — a portable, editable project and score backup.
- **MIDI** — note and tempo data for supported tracks.
- **MusicXML** — notation and score structure supported by the exporter.
- **PDF** — a paginated score from the selected notation or tablature view.

Exports contain the score, not the original audio. MIDI and MusicXML preserve different kinds of musical information; check the [format guide](https://elitetabs.zyther.dev/docs#formatos) if you need a particular feature in another application.

## 7. Understand local saving

The Studio saves scores in the local storage of the browser on your device. This does not sync your score to another browser or device. Browser storage can be cleared, so export a JSON backup if the score matters to you. To continue audio-based work later, you may also need to reopen the original audio file.

## Troubleshooting

### My imported score looks different from the source

Review any import warnings and check the [format-specific limitations](https://elitetabs.zyther.dev/players). Unsupported or ambiguous musical features may be adapted or omitted. Keep the original file and verify an export in the application you plan to use next.

### Audio analysis missed notes or chose the wrong notes

Try a cleaner, shorter guitar recording where the instrument is prominent. Review the suggested pitches and timing while listening; complex mixes and chords can be difficult to analyze accurately.

### I cannot find my saved score on another device

Scores are stored locally in the browser and are not automatically synced. Export the score as Elite Tabs JSON on the first device and import that backup on the other device.

### I need to restore my original audio

Audio is not embedded in score exports. Keep the original audio file and reopen it when needed.

## Keyboard shortcuts

When focus is not inside a text field:

| Key | Action |
| --- | --- |
| `Space` | Play or pause |
| `N` | Insert a note at the composition cursor |
| `Delete` | Remove selected notes |
| `Ctrl/⌘ Z` | Undo |
| `Ctrl/⌘ Shift Z` | Redo |
| `↑` / `↓` | Transpose the selection |
| `←` / `→` | Move between score events |
| `Escape` | Close help or cancel a contextual panel |

## Need more detail?

See the [online documentation](https://elitetabs.zyther.dev/docs), [reader pages](https://elitetabs.zyther.dev/players), or [About Elite Tabs](https://elitetabs.zyther.dev/about).
