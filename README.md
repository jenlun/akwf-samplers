# AKWF for the E-mu E6400 and the Akai S6000

These are the [Adventure Kid Waveforms](https://www.adventurekid.se/akrt/waveforms/adventure-kid-waveforms/) (AKWF), 4,358 single-cycle waveforms, as playable presets for two hardware samplers:

- **E-mu E6400 Ultra** (EOS): 69 E4B banks, one preset per waveform.
- **Akai S6000 / S5000**: 4,358 `.AKP` programs with their WAVs.

Each preset is meant as a starting point for a new sound. It has a filter, envelopes and vibrato already set up for its kind of waveform.

The catalogue, [`AKWF Waveforms catalogue.pdf`](AKWF%20Waveforms%20catalogue.pdf), draws every waveform with its bank and preset number.

## Download

| What | Where |
|---|---|
| Ready-made disk images for ZuluSCSI / SCSI2SD | [Releases](../../releases): `AKWF-E6400-HD1.zip` (17 MB; EMU-fs, 256 MB unzipped) and `AKWF-S6000-HD1.zip` (24 MB; FAT16, 1.27 GB unzipped) |
| E-mu banks | [`emu/AKWF/`](emu/AKWF) |
| Akai programs and WAVs | [`akai/Adventure Kid Waveforms/`](akai/Adventure%20Kid%20Waveforms) |

To use an image on a ZuluSCSI, unzip it and rename `HD1_ISO.hda` to `HD<SCSI ID>_512.hda` on the SD card. Each image holds the whole set:

- **E6400:** folder `AKWF`, one bank per category. Organ, Osc Chip, Stereo and Video Game have two banks each, because an EOS bank holds at most 999 samples.
- **S6000:** folder `Adventure Kid Waveforms`, one folder per category, one program per waveform.

You can also copy the loose banks or programs onto disks of your own. The Akai image is large because each 1.2 KB WAV takes a whole FAT16 cluster; the audio itself is about 37 MB.

## How the presets are made

### Across the keyboard

A single cycle played across the whole keyboard turns harsh at the top. Its upper harmonics pass the sampler's Nyquist frequency and fold back down. So each waveform is played from eight band-limited copies, one per octave:

| Keys | Copy | Root |
|---|---|---|
| C-1–D2 | every harmonic, as drawn | D2 |
| D#2–D3 | harmonics up to 150 | D2 |
| D#3–D4 | up to 75, 2 cycles in the loop | D3 |
| D#4–D5 | up to 37, 4 cycles | D4 |
| D#5–D6 | up to 18, 8 cycles | D5 |
| D#6–D7 | up to 9, 16 cycles | D6 |
| D#7–D8 | up to 4, 32 cycles | D7 |
| D#8–G9 | the fundamental alone, 64 cycles | D8 |

- **Exact:** the copies are made by FFT. Each is a 600-frame loop with no harmonic above 22,050 Hz at the top key of its zone.
- **One level:** all copies of a waveform are scaled together, so the zones match in level.
- **Tuning:** AKWF cycles are 600 frames at 44.1 kHz, which is D2 + 2 cents. The zones are tuned 2 cents down to correct this.

### Starting patches

Each category gets one of six patches. All of them have a 4-pole low-pass filter with its own envelope, an amp envelope, and vibrato from LFO 1 on the mod wheel.

| Patch | Categories | Amp A/D/S/R | Filter | Filter env A/D/S/R, depth | Vel → filter | Key → filter |
|---|---|---|---|---|---|---|
| Synth | everything not below | 5 ms / 0.8 s / 80% / 0.3 s | 1500 Hz, res 15% | 5 ms / 0.7 s / 35% / 0.35 s, +3.5 oct | +1 oct | 0.5 |
| Plucked | guitars, pianos, clavinet, pluck algo | 2 ms / 1.8 s / 0% / 0.5 s | 900 Hz, 10% | 1 ms / 0.5 s / 15% / 0.4 s, +4 oct | +1.5 oct | 0.6 |
| Bass | DBass, electric bass | 2 ms / 0.6 s / 70% / 0.12 s | 300 Hz, 25% | 2 ms / 0.35 s / 20% / 0.15 s, +4 oct | +1.25 oct | 0.3 |
| Pad | strings, voices, granular, overtone, stereo | 350 ms / 1.5 s / 85% / 1.2 s | 1200 Hz, 10% | 0.6 s / 1.5 s / 60% / 1.2 s, +2 oct | +0.5 oct | 0.5 |
| Organ | organ, sine harmonics | 2 ms / 0.1 s / 100% / 60 ms | 8000 Hz, 0% | none | none | 0 |
| Wind | flute, oboe, clarinet, alto sax, theremin | 40 ms / 0.4 s / 90% / 0.2 s | 1800 Hz, 10% | 40 ms / 0.5 s / 60% / 0.25 s, +1.5 oct | +1.5 oct | 0.5 |

- **Vibrato:** 25 cents at full mod wheel, 5.2 Hz triangle. Wind patches have 50 cents, half of it without the wheel, after a 0.35 s delay.
- **The S6000** gets both envelopes, the filter and its envelope depth. The vibrato, velocity → filter and key tracking are on the E6400 only.

## Status

- **E6400:** the loops were checked by ear on an E6400 Ultra with sine tests. Single cycles show any error at the loop point as a buzz, so these banks store the loop end one frame later than the converter would write it.
- **S6000:** the programs and image are read back and checked, but have not been played on an S6000 yet.

Reports from other samplers that read E4B or AKP files (E4XT, E5000, Emulator 4 series, Z4/Z8, MPC4000) are welcome.

## Credits and licence

The waveforms are by **Kristoffer Ekstrand / Adventure Kid** ([adventurekid.se](https://www.adventurekid.se), [AKWF-FREE](https://github.com/KristofferKarlAxelEkstrand/AKWF-FREE)), released under CC0 1.0. These banks, programs, images and the catalogue are released under CC0 1.0 too; see [LICENSE](LICENSE).

They were built with [isosamp](https://github.com/jenlun/iso_to_samplers), using [mpc2emu](https://github.com/lentferj/mpc2emu) to write the E4B banks. The source and the details are in its [`docs/AKWF.md`](https://github.com/jenlun/iso_to_samplers/blob/main/docs/AKWF.md).
