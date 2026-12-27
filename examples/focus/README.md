# Focus listening examples

These files are standalone stereo tone studies. The [Focus 11 examples](#focus-11-listening-examples) and the older lettered sequences keep their original settings. The ten additional examples below each play for 30 minutes at 44.1 kHz. They contain no source audio, narration, preparatory stages, return cues or background noise.

## Choosing a sequence

| Focus | File | What to listen for |
| --- | --- | --- |
| 18 | [Heart Space](focus-18-heart-space.sbg) | Four moving pairs from Gaia Step 4. The top pair is 365.2454 / 374.7461 Hz. |
| 18 | [Heartline Intro](focus-18-hl-intro.sbg) | Fixed left and right pitches, with a different 367.2471 / 376.7472 Hz pair. |
| 23 | [Lifeline Intro](focus-23-ll-intro.sbg) | Two low pairs. The weak 200.722 Hz right candidate is 24 dB below its left partner. |
| 23 | [Lifeline Free Flow](focus-23-ll-free-flow.sbg) | A stronger left bias near 50 Hz, with the right line near 201 Hz 18 dB below the left. Both right lines are uncertain. |
| 25 | [Lifeline composite](focus-25.sbg) | The 501.94 / 505.94 Hz pair, an upper trio, a low pair and a shared 2015.8 Hz carrier with 36 Hz amplitude modulation. |
| 27 | [Afterlife Landscape](focus-27.sbg) | Four moving pairs, including the reversed pair near 988 Hz. A separate moving group near 2349 Hz has unequal flanks. |
| 34–35 | [Interdimensional Home](focus-34-35.sbg) | The 48.5998 and 49.3992 Hz tones stay in both ears. Six higher pairs move, with gaps near 4, 4.3, 3.7 and 16.5 Hz. |
| 34–45 | [X27 Intro](focus-34-45.sbg) | Quiet, shared 2396.667 Hz carrier with 42 Hz modulation and two weak harmonics. This range is one recording label. |
| 42 | [Multidimensional Expressions](focus-42.sbg) | A provisional reference from the combined Gaia Step 9 exercise covering 42 and 49. A fixed low pair accompanies the moving 4 and 7.33 Hz groups. |
| 49 | [Return to Wholeness](focus-49.sbg) | Two fixed low pairs with 0.30 and 1.5008 Hz gaps, plus moving pairs near 4 and 10 Hz. |

The two Lifeline 23 files model the lower groups alone. The possible right partners are sustained at reduced levels for comparison. They were intermittent in the recordings. The older 23, 25 and 27 examples use different pitch sets.

## Playback and WAV export

Use the native `sbagenxlib` sequence backend. Start at the beginning to preserve phase initialization. With a POSIX build on the path, run these commands from the repository root.

```sh
export SBAGENX_SEQ_BACKEND=sbagenxlib
sbagenx --dry-run examples/focus/focus-18-heart-space.sbg
sbagenx examples/focus/focus-18-heart-space.sbg
sbagenx -W -o heartline.wav examples/focus/focus-18-hl-intro.sbg
```

Replace the filename with any link in the table. For comparison, listen after 00:15 for at least 60 seconds. Nine examples target approximately 8% steady RMS in the louder channel. The high-frequency X27 study deliberately peaks below −32 dBFS. Use a common playback gain so that the level differences remain audible.

## How the tones are placed

Each file lists the direct pitches in its header. For a conventional pair, `392-4` produces 390 Hz on the left and 394 Hz on the right. `392+4` reverses them. The Heartline and Lifeline 23 files use frequency-specific `-c` factors to retain unequal ear levels. In the 25, 27 and X27 files, some tokens pair a pitch with a silent zero-frequency sine. For example, `1007.9+2015.8` plays 2015.8 Hz only on the left. Its mirror supplies the same pitch to the right at a separate gain.

**Movement.** Heart Space and Gaia Steps 7–10 use mirrored voices. Their gains follow the square roots of (1 + 0.98 sin θ) / 2 and (1 − 0.98 sin θ) / 2. Each group uses its own starting phase. One-second gain points are joined by linear slides across 59 cycles of 30 seconds each. Pitch stays constant. The two members exchange prominence in opposite directions. The separately moving background in the recordings, including the 7.5-second upper texture, is outside these tone studies.

**Placement.** The 34–35 example starts with two silent seconds. A frequency slide during this silence sets the phase of each low-frequency copy relative to the direct signal. The copies trail by 26.25° and 23.35° and are 1.38 dB quieter. Playback then fades in over 13 seconds. Every other example fades in over 15 seconds. All fade out over the final 15 seconds.

**Modulation.** The 25 and X27 examples synthesize the center and both sidebands as separate lines. A shared carrier with flanks 36 or 42 Hz away has a changing amplitude in each ear. These offsets do not describe a frequency difference between ears. For 27, the four strongest components of the reference's combined amplitude and frequency modulation are 2265.31, 2307.31, 2349.31 and 2391.31 Hz. Each has its own stereo gains. This uses the remaining eight of 16 voices after the four moving pairs. Weaker components, including 2433.31 Hz, are omitted.

The reference settings come from [the two 18 profiles](https://github.com/txus/farfield/pull/2), [the Lifeline 23 profiles](https://github.com/txus/farfield/pull/4) and [the six 25–49 profiles](https://github.com/txus/farfield/pull/6). No external renderer is needed. The choices of steady groups and relative levels are approximations. Some signals occur in more than one exercise.

## Native checks for the ten additional examples

The POSIX CLI built from SBaGenX revision `56c0447` parsed each file with `--dry-run` and `-D` using the library backend. Each WAV contained 79,380,000 stereo frames at 44,100 Hz. No channel clipped. In two 90-second Hann analyses starting at 00:45 and 27:45, every retained pitch was within 0.001 Hz of its target. Integrated tone levels, measured relative to the common gain of each render, were within 0.05 dB of the modeled levels.

For each moving pitch, one-second left and right powers were compared using their difference divided by their sum. The correlation with the intended 30-second balance curve exceeded 0.999 in both excerpts. These checks compare the rendered examples to their synthesis targets. They do not measure how closely a whole recording was recreated.

## Focus 11 listening examples

These examples use AI-assisted spectral analysis of personal copies. Compare three tone-only Access Channel holds in stereo. Original Human Plus puts a different pitch in each ear for each pair. SyncCreation 1.0 and 2.0 include shared pitches in both ears. Each example runs for 30 minutes with 15-second fades and targets about 8% steady-state RMS per channel. All three omit narration, moving ambience and changes in the source mix.

| File in `examples/focus/` | What it represents |
| --- | --- |
| [`focus-11-original-human-plus.sbg`](focus-11-original-human-plus.sbg) | Original Human Plus. Three ear-specific pairs from the quiet 09:35–11:25 passage in Regenerate, aligned to the pitch reference in HP040 Sleep. |
| [`focus-11-synccreation-1.0.sbg`](focus-11-synccreation-1.0.sbg) | Access Channel, track 04 in the 1.0 copy. All 13 shared lines from 14:00–18:00, including 257/261 Hz. |
| [`focus-11-synccreation-2.0.sbg`](focus-11-synccreation-2.0.sbg) | Access Channel, track 03 in the 2.0 copy. A 26-line selection from 21:00–25:00 with the repeating low-frequency structure and three groups of ±40 Hz sidebands. |
| [`focus-11-a.sbg`](focus-11-a.sbg) | Earlier independent two-pair FLAC study with pink noise. |
| [`focus-11-b.sbg`](focus-11-b.sbg) | Earlier pink-noise audition emphasizing the three higher carrier groups. |
| [`focus-11-c.sbg`](focus-11-c.sbg) | Earlier alternative with the intermittent 175/179 Hz pair sustained for comparison. |

The earlier A/B/C files retain their tones and timings. Use `-R 100` for file output. At 44.1 and 48 kHz the tested POSIX CLI rounds the buffer duration down to zero milliseconds with `-R 1000`, which aborts WAV export.

## Original Human Plus

Regenerate gives the Eleven cue near 06:48 and starts closing the Access Channel near 11:57. Its upper pair lasts until about 12:09. The lower two pairs continue into the later hold. All three passed together in 22 of 22 five-second windows at 09:35–11:25. This example extends that quiet passage to a steady hold.

The cassette transfer varies in pitch. For each five-second frame, divide each pitch by the ratio of the middle pair’s midpoint to 169.35 Hz, the approximate midpoint in Sleep. The resulting channel medians are comparison estimates. This alignment does not establish the original tape speed.

| Pair | Left Hz | Right Hz | Right minus left Hz | Relative level |
| --- | ---: | ---: | ---: | ---: |
| Low | 108.33 | 106.76 | −1.57 | 0.00 dB |
| Middle | 167.36 | 171.36 | +4.00 | −0.56 dB |
| Upper | 412.39 | 405.00 | −7.39 | −0.71 dB |

The levels summarize the quiet passage, using one gain per pair. In the sequence a positive offset places the higher pitch on the left, opposite to the sign convention in the table. For example, `408.695+7.39` gives 412.39 Hz on the left and 405.00 Hz on the right.

The upper pair is the strongest timing marker in both copies. Test non-overlapping five-second Hann frames for a right-minus-left gap of −7.50 ± 0.25 Hz. Require each peak to exceed the nearby median by at least 12 dB and the other ear at that pitch by at least 6 dB. Speech can obscure these peaks.

| Recording | Access passage | Upper-pair detections | Outside that passage |
| --- | --- | ---: | ---: |
| Regenerate | 06:50–12:10 | 41/64 | 0/290 |
| HP040 Sleep | 06:55–12:25 | 48/66 | 0/294 |

**HP001 Attention** reverses all three pairs in the measured copy. At 06:55–12:25 its left/right medians were 106.76/108.31, 171.36/167.36 and 404.98/412.37 Hz. To audition that ear order, use this line in a local copy of the sequence. Reversing the three signs swaps the channels while retaining the Regenerate pitches and levels.

```text
hp11: 107.545-1.57/6.8496 169.360+4.00/6.4219 408.695-7.39/6.3120
```

The earlier `focus-11-a.sbg` retains its two pairs and pink noise. This separate three-pair example omits the roughly 12-second changes in background balance, pitch drift, return tones and ±40 Hz sideband groups.

## Why two SyncCreation editions?

The 1.0 track labeled Focus 12 actually guides Access Channel. The Eleven cue is at 11:26, while track 03 in that copy guides Focus 10. The 2.0 track gives the Eleven cue at 15:45. These identifications apply to the copies measured.

Both matched samples contain tones near 198/202, 298/302 and 396.25/403.75 Hz in **both** channels. All six passed in every 20-second window of both four-minute samples at 18 dB above the nearby spectral background. The near-400 Hz pair was absent from the joint detections in the selected before and after controls. The 2.0 groups centered near 256.87, 323.63 and 384.87 Hz passed the carrier-plus-both-flanks test in 7/12, 12/12 and 12/12 windows respectively at 12 dB. None passed in the 102 full 1.0 track 04 windows. All three groups also occur in the 2.0 Expanded Awareness control. From 16:00–27:00 the shared 256.87 ±40 Hz group passes in 13/33 Access Channel windows and 22/33 Expanded Awareness windows. An opposite-polarity test misses it in both. The offsets alone cannot identify the exercise.

## What moves in the source audio

| Edition | Background evidence | Continuity |
| --- | --- | --- |
| 1.0, track 04 | Several spectral dips move together near 9.83 s from 16:40. The right pattern leads the left by about 1.9 s there. | Moderate. Across 14:00–18:00 the balance repeats at a 9.75 s lag (r = 0.83), but a single fit loses phase across halves (r = 0.185). |
| 2.0, track 03 | A pronounced dip travels through roughly 1.1–9.7 kHz and back in 12.50 s. The right pattern follows by about 1.56 s. | High. Across 21:00–25:00 the second half tracks the first-half model (r = 0.942). Expanded Awareness 2.0 also carries a 12.50 s cycle (r = 0.773). |

The offsets describe the timing of changes in spectral color. They do not specify a delay for an entire audio channel. The detailed offsets come from short passage fits. The longer test uses left-minus-right level in 40 bands between 500 Hz and 16 kHz, 0.5 s Hann frames every 0.25 s and a fixed six-harmonic prediction across halves. Lag r compares the data with a delayed copy. Both correlations describe the recordings.

The two SyncCreation recordings support distinct variants. The sideband spacings and the much slower background cycles are different quantities. Matching the pitches and average noise level alone can still leave a static-sounding result. Neither steady example should be treated as a recreation of those moving dips.

## How to compare

From the repository root, run all three examples from the beginning with the default sbagenxlib sequence backend.

```sh
sbagenx -W -o hp11.wav examples/focus/focus-11-original-human-plus.sbg
sbagenx -W -o sc1.wav examples/focus/focus-11-synccreation-1.0.sbg
sbagenx -W -o sc2.wav examples/focus/focus-11-synccreation-2.0.sbg
```

In 2.0, the first two seconds are silent. This initializes the relative phases of the flanks. Those around 256.87 Hz are shared, while those around 323.63 and 384.87 Hz have opposite polarity between channels. Summing to mono cancels the latter. The `M` voices combine two pitches in each channel at equal amplitude. Within the engine's 16-voice limit, this retains the five strongest lines near 50 Hz, four near 100 Hz, six common upper lines, two repeating lines near 259 Hz and all nine components of the three sideband groups. The 256.9065 Hz candidate failed the one-minute local-peak checks and is omitted. Repeating pitches use multiples of 44,100/328,553 Hz. The steady audition sustains all three triplets, including the less consistent 256.87 Hz group. The measurements describe recorded sound only.

## Validation

All six Focus 11 files passed `--dry-run` with the POSIX build of SBaGenX (source revision `683c727`, GCC 14.2.0). The Original Human Plus WAV contained 79,380,000 stereo frames at 44,100 Hz. Each channel measured 8.00% RMS over the hold excluding fades. Peak magnitude was 0.196 of full scale. Two 100-second Hann spectra starting at 00:30 and 27:50 resolved all six assigned frequencies on a 0.01 Hz grid and reproduced the relative levels within 0.01 dB.

Earlier local checks rendered all five A/B/C and SyncCreation sequences at normal speed. Each output stayed below full scale. Two 60-second checks per SyncCreation sequence, near the start and end, resolved all 13 and 26 selected pitches in both channels. The four opposing flanks measured within 0.01° of 180° across channels, while the other tones agreed within 0.01° of zero.
