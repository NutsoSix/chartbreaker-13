# Changelog

## 0.16.1 (2026-12-22)

- **Fixed:** file windows (load a sample, export WAV) now belong to the window they were
  opened from and come to the front. Before, one could open behind the DAW,
  and the plugin then looked frozen.
- A second click on the button shows the open file window again.
- The sound and saved sessions are unchanged.

## 0.16.0 (2026-12-21)

- **REF SYS**: a new section (row 3) that plays the whole output on a
  reference hi-fi system in a listening room. It is a house model of an
  ultra-high-end rig, not a measurement of any product: towers with deep
  extension (18 Hz), +0.6 dB at 180 Hz, -1 dB at 2.8 kHz and +1.5 dB of air
  from 11 kHz, driven by ultra-linear amps (no compression, no added
  distortion).
  - **REF SYS** Off / On, **ROOM** (early reflections, 7 to 27 ms), **STAGE**
    (width with a locked centre, Side x0.85 to x1.35), **WALL** (0 to +5 dB at
    90 Hz) and **MIX**.
  - It is the last stage, after DYNAMICS and VOLUME, with zero latency.
  - It is global: patches and FX chains leave it alone. Off by default, so
    older projects sound as before.
  - It is the same model as Aether NAM 0.15.0's Cab stage and the REF SYS in
    SECTOR 3060, MPC 3060 and SECTOR-9.
- Five new host parameters (`refOn`, `refRoom`, `refStage`, `refWall`,
  `refMix`), after all the existing ones.

## 0.15.0 (2026-12-19)

- **13 a year**: 13 synth patches, 13 FX chains and 13 vocal presets for every
  year from 1980 to 2010, on top of the Top 13. That is 416 of each.
  - THE CHART and FX CHART have a year box (**<** TOP 13 **>**, the mouse
    wheel, or a menu by decade).
  - The TALK BOX Presets page has a **YEAR** menu; its PRESET menu lists that
    year's names.
  - The DAW program list holds all 416 patches.
  - Each year's set is the 13 designs nearest that era, re-tuned for the year,
    with original names.
- **Real-time stretch** in the Sample oscillator.
  - **STRETCH** Off / Speed / Sync, **SPEED** 0.25-4x, **BEATS** 1-32.
  - Keys set the pitch, and the length stays the same on every key.
  - Sync locks the loop to the host tempo (and to its beat while the
    transport runs).
  - Two-grain WSOLA, no latency.
- **Sample BANK**: 13 slots of recorded samples in the SAMPLE LAB.
  - Store the LAB sample in a slot, recall a slot into the LAB, or clear it.
  - All slots are saved with the project.
- **TALK BOX VOICE** can now be Input, LAB or Slot 1-13.
- New **CARRIER** (Synth, LAB or Slot 1-13) for Talk box, Vowel and Vocoder.
  - A recorded sample can be what gets shaped, played at the pitch of the
    keys.
  - Voice and carrier can both be samples.
- Generated envelope times display rounded (no more "445.347 ms").
- The Gated Drum Room FX chain's gate time is now the intended 260 ms. It was
  stored out of range and played as 1 s.

## 0.14.0 (2026-12-19)

- **Ad-libs** mode for the TALK BOX: call and response with yourself.
  - After each phrase, the last word comes back in the gap, starting on the
    next 1/8 note of the host beat, 1-4 times, quieter each time and on
    alternating sides.
  - **STYLE**: Echo, Chipmunk, Deep, Fifth up, Stutter, Reverse, Radio.
  - **GRAB** 1/8 note to 1 bar, **THROWS** 1-4, **LEVEL**.
  - No latency.

## 0.13.0 (2026-12-19)

- **Stack** (harmony stack) mode for the TALK BOX: layered backing vocals.
  - Up to four in-key harmony parts (7 voicings: 3rds, 3rd + 5th, Gospel,
    Octaves, Power 5ths, Choir, Big chorus) or the held MIDI chord.
  - **LAYERS** 1-4 per part, each with its own detune, wandering timing and
    stereo place.
  - KEY / SCALE on the page; WIDTH from the Doubler page, LEAD from the
    Harmony page.

## 0.12.0 (2026-12-19)

- **Presets** mode for the TALK BOX: 13 ready-made vocal sounds, 1980 to
  2010, each a Vocal chain style followed by two FX rack effects.
  - **FX** scales the effects (0 = the Vocal chain alone, 50% = as designed).
  - **KEY / SCALE** on the page for the tuned presets.
  - The TALK BOX header shows the preset's year and name.
- Menu names that still don't fit end with "..." at a readable size.

## 0.11.0 (2026-12-19)

- **FX rack** mode for the TALK BOX: two creative vocal effect slots in
  series (FX 1 -> FX 2), one AMT knob each.
  - 13 effects: Slapback, Throw delay, Ping-pong, Plate, Chorus, Flanger,
    Octaver, Distortion, Bitcrush, Telephone, Gate chop, Reverse and Robot.
  - Delays, Gate chop and Reverse lock to the host tempo and beat. Ping-pong,
    Plate and Chorus come out in stereo.
  - Only the Octaver adds latency.

## 0.10.0 (2026-12-19)

- **Vocal chain** mode for the TALK BOX: a complete studio vocal chain.
  - High-pass, pitch correction, mud cut, de-esser, compressor, saturation,
    presence and air EQ, and doubling, in that order.
  - **STYLE**: Pop, R&B, Rap, Rock, Radio, Lo-fi, Hard tune and Ballad.
  - **COMP** (with automatic make-up), **DE-ESS** (Linkwitz-Riley split,
    only acts when the top dominates) and **AIR**.
  - Tuned styles follow the Tune page's KEY and SCALE.
- Long names in the menus now shrink to fit on one line instead of being cut
  off.

## 0.9.0 (2026-12-19)

- **Doubler** mode for the TALK BOX: artificial double tracking.
  - The lead voice plus 1-4 takes. Each take's delay wanders on its own,
    which gives natural timing and a few cents of pitch drift, plus small
    level and tone differences.
  - **TIGHT** ranges from about 8 ms (polished) to 20+ ms (loose).
  - **WIDTH** spreads the takes in stereo. The talk box now has a stereo side
    path into the effects, so the takes stay in place through the delay and
    reverb.
  - No latency.
- LEAD (now called "Lead Level") is shared by Harmony and Doubler.

## 0.8.0 (2026-12-19)

- **Harmony** mode for the TALK BOX: your voice plus up to four harmony
  voices.
  - **Scale-aware harmonies** follow KEY and SCALE (diatonic thirds, fifths
    and so on) and keep the singer's own pitch wobble.
  - Voicings: 3rd up, 5th up, 3rd + 5th, 3rd down, Octaves, Triad + oct and
    Choir.
  - **MIDI keys:** the voice sings the chord you hold.
  - **LEAD** sets the level of your own voice.
- Tune and Harmony now share one pitch-detection and PSOLA core.
- Long menu names squeeze to fit instead of being cut off.

## 0.7.0 (2026-12-19)

- **Tune** mode for the TALK BOX: pitch correction for the voice (mic or
  LAB sample).
  - YIN pitch detection plus a pitch-synchronous PSOLA shifter.
  - **KEY / SCALE** (Chromatic, Major, Minor, Penta, or **MIDI keys**, which
    follows the notes you hold) and **SPEED** (0 ms is the hard robotic snap;
    up to 400 ms is natural).
  - Breaths and consonants pass through.
- SIBIL is dimmed in the modes that don't use it.

## 0.6.0 (2026-12-19)

- **FX CHART**: a second tab next to THE CHART with 13 era effect chains
  (1980-2010), from Tape Slap & Plate to Festival Wash. One click puts a
  chain on any patch and keeps the sound. The active chain shows in the
  header and is saved with the project.
- New **PHASER**: six-stage, with resonance.
- New **DYNAMICS**: a one-knob compressor and a tempo-synced PUMP
  (1/2, 1/4, 1/8) that locks to the host bar.
- The VOICE section moved next to the FILTER.

- **Vocoder** mode for the TALK BOX: a classic channel vocoder with 12, 16, 24
  or 32 bands (4th-order band-passes) and carrier levelling. **SHIFT** moves
  the formants by up to 12 semitones, and **REACT** sets the envelope speed
  from 2 to 200 ms. Sibilance passes through, and there is no latency.
- **VOICE** setting (Input / Sample) for Talk box and Vocoder: the SAMPLE LAB
  sample can do the talking, so no mic is needed. It restarts at each phrase
  and follows START and LOOP. The synth, including the Sample oscillator,
  is the carrier.
- In Vowel mode the TALK BOX shows the vowel controls. In the other modes it
  shows VOICE / BANDS / SHIFT / REACT.

## 0.5.0 (2026-12-19)

- New **TALK BOX** section, the talk box sound:
  - **Talk box** mode: talk or sing into the input or sidechain and the synth
    takes on the shape of your mouth. It uses LPC cross-synthesis
    (Levinson-Durbin) with sibilance pass-through.
  - **Vowel** mode: an A-E-I-O-U formant filter, no mic needed. It can be
    moved by hand, by the mod wheel, by the LFO or by a per-note envelope.
- The patch description now appears as a tooltip on each chart row. The voice
  counter moved to the header.
- This release also includes the 0.4.0 phase vocoder, which was not released
  on its own.

## 0.4.0 (2026-12-19, not released separately)

- New **Phase vocoder** mode for STRETCH, PITCH SHIFT and FIT TO HOST BPM: an
  FFT phase vocoder with identity phase locking (Laroche & Dolson). Transients
  reset the phases, and the stereo channels share their phase processing.
  It works best on full mixes, chords and large stretches.
- The algorithm menu is now Rhythmic / Smooth / Phase vocoder.

## 0.3.0 (2026-12-19)

- SAMPLE LAB **time stretch** (25 to 400%, pitch kept) and **pitch shift**
  (±24 st in 1-cent steps, length kept), using WSOLA. There are two modes:
  Rhythmic (30 ms frames, for drums and breaks) and Smooth (85 ms, for pads and
  vocals).
- **TAPE SPEED** changes pitch and length together, like a turntable (+4.98 st =
  33 to 45 RPM).
- **BPM + FIT TO HOST** stretches a loop to the session tempo.
- All of these work on the selection or the whole sample, move the slices along,
  can be undone, and run in the background.

## 0.2.0 (2026-12-19)

- **SAMPLE LAB** tab:
  - Record the audio input (Manual, On input threshold or On play), up to 90 s,
    with an input meter and monitoring.
  - Load or drop WAV, AIFF, FLAC, OGG or MP3 files. Export WAV.
  - Waveform editor with undo/redo, cut, copy, paste, delete, trim, normalize,
    reverse, fades, gain, silence, DC fix, mono, trim silence and declick.
  - Slices: transient detection, even 4/8/16, or set by hand. Loop handles and a
    start point.
- **Sample** oscillator mode for Osc A/B. Play modes are Keys (pitched around a
  root key), Slices (one slice per key) and One-shot, with forward or ping-pong
  loops.
- The sample is saved inside the project (FLAC).
- New plugin inputs: a main stereo input and a Sidechain input.

## 0.1.0 (2026-12-19)

- First release: a 16-voice synth with 13 original chart patches for the
  signature sounds of 1980 to 2010.
- Oscillators: saw, pulse, triangle, sine, supersaw and 2-op FM.
- Filter (LP24, LP12, BP, HP) and two ADSRs.
- Effects: era crusher, chorus, tempo delay and gated reverb.
- VST3 and a standalone app (ASIO).
