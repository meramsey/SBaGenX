# Focus 11 listening examples

These examples use AI-assisted spectral analysis of personal copies. The two SyncCreation sequences let listeners compare the same exercise across SyncCreation editions. Each runs for 30 minutes with 15-second fades. Both target about 8% steady-state RMS per channel. They omit the original voice, ambience and changes in level.

| File in `examples/focus/` | What it represents |
| --- | --- |
| [`focus-11-synccreation-1.0.sbg`](focus-11-synccreation-1.0.sbg) | Access Channel, track 04 in the 1.0 copy. All 13 shared lines from 14:00–18:00, including 257/261 Hz. |
| [`focus-11-synccreation-2.0.sbg`](focus-11-synccreation-2.0.sbg) | Access Channel, track 03 in the 2.0 copy. A 26-line selection from 21:00–25:00 with the repeating low-frequency structure and three groups of ±40 Hz sidebands. |
| [`focus-11-a.sbg`](focus-11-a.sbg) | Earlier independent two-pair FLAC study with pink noise. |
| [`focus-11-b.sbg`](focus-11-b.sbg) | Earlier pink-noise audition emphasizing the three higher carrier groups. |
| [`focus-11-c.sbg`](focus-11-c.sbg) | Earlier alternative with the intermittent 175/179 Hz pair sustained for comparison. |

The earlier A/B/C files retain their tones and timings. Use `-R 100` for file output. At 44.1 and 48 kHz the stock 14.2.0 CLI rounds the buffer duration down to zero milliseconds with `-R 1000`, which aborts WAV export.

## Why two editions?

The 1.0 track labeled Focus 12 actually guides Access Channel. The Eleven cue is at 11:26, while track 03 in that copy guides Focus 10. The 2.0 track gives the Eleven cue at 15:45. These identifications apply to the copies measured.

Both matched samples contain tones near 198/202, 298/302 and 396.25/403.75 Hz in **both** channels. All six passed in every 20-second window of both four-minute samples at 18 dB above the nearby spectral background. The near-400 Hz pair was absent from the joint detections in the selected before and after controls. The 2.0 groups centered near 256.87, 323.63 and 384.87 Hz passed the carrier-plus-both-flanks test in 7/12, 12/12 and 12/12 windows respectively at 12 dB. None passed in the 102 full 1.0 track 04 windows. All three groups also occur in the 2.0 Expanded Awareness control. From 16:00–27:00 the shared 256.87 ±40 Hz group passes in 13/33 Access Channel windows and 22/33 Expanded Awareness windows. An opposite-polarity test misses it in both. The offsets alone cannot identify the exercise.

## What moves in the source audio

| Edition | Background evidence | Continuity |
| --- | --- | --- |
| 1.0, track 04 | Several spectral dips move together near 9.83 s from 16:40. The right pattern leads the left by about 1.9 s there. | Moderate. Across 14:00–18:00 the balance repeats at a 9.75 s lag (r = 0.83), but a single fit loses phase across halves (r = 0.185). |
| 2.0, track 03 | A pronounced dip travels through roughly 1.1–9.7 kHz and back in 12.50 s. The right pattern follows by about 1.56 s. | High. Across 21:00–25:00 the second half tracks the first-half model (r = 0.942). Expanded Awareness 2.0 also carries a 12.50 s cycle (r = 0.773). |

The offsets describe the timing of changes in spectral color. They do not specify a delay for an entire audio channel. The detailed offsets come from short passage fits. The longer test uses left-minus-right level in 40 bands between 500 Hz and 16 kHz, 0.5 s Hann frames every 0.25 s and a fixed six-harmonic prediction across halves. Lag r compares the data with a delayed copy. Both correlations describe the recordings.

The recordings support two distinct variants. The sideband spacings and the much slower background cycles are different quantities. Matching the pitches and average noise level alone can still leave a static-sounding result. Neither steady example should be treated as a recreation of those moving dips.

## How to compare

From the repository root, run both examples from the beginning with the default sbagenxlib sequence backend.

```sh
sbagenx -W -o sc1.wav examples/focus/focus-11-synccreation-1.0.sbg
sbagenx -W -o sc2.wav examples/focus/focus-11-synccreation-2.0.sbg
```

In 2.0, the first two seconds are silent. This initializes the relative phases of the flanks. Those around 256.87 Hz are shared, while those around 323.63 and 384.87 Hz have opposite polarity between channels. Summing to mono cancels the latter. The `M` voices combine two pitches in each channel at equal amplitude. Within the engine's 16-voice limit, this retains the five strongest lines near 50 Hz, four near 100 Hz, six common upper lines, two repeating lines near 259 Hz and all nine components of the three sideband groups. The 256.9065 Hz candidate failed the one-minute local-peak checks and is omitted. Repeating pitches use multiples of 44,100/328,553 Hz. The steady audition sustains all three triplets, including the less consistent 256.87 Hz group. The measurements describe recorded sound only.

## Validation

Checks used the POSIX build of SBaGenX 14.2.0. All five files passed `--dry-run`. Local checks rendered all five 30-minute stereo sequences at normal speed. Each output stayed below full scale. Two 60-second checks per new sequence, near the start and end, resolved all 13 and 26 selected pitches in both channels. The four opposing flanks measured within 0.01° of 180° across channels, while the other tones agreed within 0.01° of zero.
