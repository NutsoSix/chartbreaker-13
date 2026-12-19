# Changelog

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
