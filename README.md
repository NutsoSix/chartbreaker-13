# Chartbreaker 13

<img src="docs/icon.png" width="96" alt="Chartbreaker 13 icon">

**The hit-sound synth.** Chartbreaker 13 is a 16-voice Windows instrument (VST3
and a standalone app) with 13 original patches for the signature synth sounds
behind the hits of 1980 to 2010, plus 13 more for every year in between: 416
patches, 416 effect chains and 416 vocal presets. It also has a built-in **SAMPLE LAB**, so you
can record records, chop them and play them.

![Chartbreaker 13](docs/screenshot.png)

## The chart

| # | Year | Patch | Sound |
|---|------|-------|-------|
| 1 | 1980 | Saw Brass Stab | Analog polysynth |
| 2 | 1982 | String Machine Pad | DCO poly + BBD chorus |
| 3 | 1983 | FM Tine E.Piano | 6-operator digital FM |
| 4 | 1985 | Gated Tom Drop | Drum synth + gated room |
| 5 | 1986 | Orchestra Hit | 8-bit digital sampler |
| 6 | 1987 | Digital Bell Pad | Linear-arithmetic synth |
| 7 | 1988 | 808 Boom | Analog drum machine |
| 8 | 1990 | House Organ Bass | Digital workstation |
| 9 | 1991 | Hoover Rave | Rave PWM synth |
| 10 | 1993 | G-Funk Whistle | Portamento mono lead |
| 11 | 1999 | Trance Supersaw | Virtual analog |
| 12 | 2007 | Electro Saw Bass | Distorted mono bass |
| 13 | 2010 | Anthem Chords | Big-room supersaw stack |

Every patch was made from scratch on the synth's own engine. There are no
samples inside.

### 13 a year

![Year pages](docs/year_chart.png)

The year box above the list switches between the **TOP 13** above and a page
for every year from **1980 to 2010**, each with 13 more patches (403 in all).
- A year's patches are the designs nearest that era, re-tuned for it:
  - analog drift before 1990
  - sampler grit around 1986-1992
  - drive in the 2000s
  - their own cutoff, decay, detune, chorus and room
- Every one has its own original name.
- FX CHART and the TALK BOX vocal presets have the same year pages.
- Your DAW's program list holds all 416 patches.

- **Oscillators:** PolyBLEP saw, pulse, triangle and sine, a 7-voice supersaw,
  2-operator FM with an index envelope, and Sample.
- **Shaping:** a filter (LP24, LP12, BP, HP) with drive, two ADSRs and a delayed
  LFO. Poly, mono or legato, with glide.
- **Effects:** an era crusher (bits and sample rate), BBD-style chorus, a
  tempo-synced ping-pong delay and a reverb with an 80s gate.
- Everything is on one page.

## FX CHART

![FX CHART](docs/fx_chart.png)

A second tab of **13 era effect chains from 1980 to 2010**, for any patch:
Tape Slap & Plate, BBD Chorus Wash, Gated Drum Room, Digital Ping-Pong,
Robot Vocoder, 12-Bit Sampler Grit, Phaser Swirl, Talk Box Funk, Dub Echo
Chamber, Big-Beat Crunch, Trance Hall Gate, Sidechain Pump and Festival Wash.
One click changes the effect rack and keeps your sound. Two modules are new
for these chains: a six-stage **PHASER** and **DYNAMICS**, a one-knob
compressor plus a tempo-synced **PUMP** that locks to your DAW's bar.

## REF SYS

**REF SYS** plays the whole output on an ultra-high-end hi-fi rig in a
listening room: full-range towers near the front wall and ultra-linear amps,
with no compression and no added distortion. It is a house model, not any one
product, and the same one as in Aether NAM, SECTOR 3060, MPC 3060 and SECTOR-9.

- **ROOM**: early reflections from the side and back walls (7 to 27 ms).
- **STAGE**: width with a locked centre; the bass stays narrow.
- **WALL**: boundary bass from the front wall, 0 to +5 dB at 90 Hz.
- **MIX**, plus the On switch. Off by default.

It is the last stage, with zero latency, and it is global: patches and FX
chains leave it alone, so you can play through the whole chart on the same
speakers.

![REF SYS](docs/ref_sys.png)

## TALK BOX

The talk box gives you the "tube in the mouth" sound of the funk and G-funk
leads.

- **Talk box** mode: play the synth and talk or sing into a mic on the input
  or sidechain. The synth takes on the shape of your mouth while keeping its
  own pitch. It uses LPC cross-synthesis, and **SIBIL** lets your "s" and "t"
  sounds through.
- **Vocoder** mode: a classic channel vocoder for the robot voice. It has 12
  to 32 bands, **SHIFT** for formant shifting and **REACT** for the envelope
  speed.
- **VOICE**: either your mic or the SAMPLE LAB sample does the talking. Load
  a vocal or speech sample, play chords, and the synth speaks it with no mic.
  Since the Sample oscillator is part of the synth, a sample can also be the
  sound that gets vocoded.
- **Tune** mode: pitch correction for your voice, the mic or the LAB sample.
  - **KEY / SCALE**: Chromatic, Major, Minor, Penta, or **MIDI keys**, where
    your voice follows the notes you hold.
  - **SPEED**: 0 ms gives the hard robotic vocal; up to 400 ms is natural.
  - Breaths and consonants pass through untouched.

  ![Tune mode](docs/tune.png)
- **Harmony** mode: your voice plus up to four harmony voices.
  - **Scale-aware** voicings stay in key: 3rd up, 5th up, 3rd + 5th, 3rd
    down, Octaves, Triad + oct and Choir.
  - **MIDI keys**: the voice sings the chord you hold.
  - **LEAD** sets the level of your own voice.

  ![Harmony mode](docs/harmony.png)
- **Doubler** mode: double-tracked vocals, as if you sang the part two to
  four times. Each take lands a little late and drifts on its own, with its
  own level and tone.
  - **TAKES** (1 to 4) and **TIGHT**: tight and polished (about 8 ms) to
    loose and human (20 ms and more).
  - **WIDTH** spreads the takes in stereo; it is the only stereo TALK BOX
    mode. **LEAD** sets your own, undelayed voice.
  - No added latency, on the mic or the LAB sample.

  ![Doubler mode](docs/doubler.png)
- **Vocal chain** mode: a full studio vocal chain in one mode. Sing into the
  mic and it comes out mixed: high-pass, pitch correction (tuned styles),
  mud cut, de-esser, compressor, saturation, presence and air, and doubling.
  - **STYLE**: Pop, R&B, Rap, Rock, Radio, Lo-fi, Hard tune and Ballad.
  - **COMP**, **DE-ESS** and **AIR** for the three things you reach for most.

  ![Vocal chain mode](docs/vocal_chain.png)
- **FX rack** mode: two creative vocal effect slots in series (FX 1, then
  FX 2), one **AMT** knob each.
  - 13 effects: Slapback, Throw delay, Ping-pong, Plate, Chorus, Flanger,
    Octaver, Distortion, Bitcrush, Telephone, Gate chop, Reverse and Robot.
  - Delays, Gate chop and Reverse lock to the host tempo and beat.

  ![FX rack mode](docs/fx_rack.png)
- **Presets** mode: 13 ready-made vocal sounds, one per era from 1980 to
  2010 like the chart, from Slap Pop and Power Ballad to Trap Ad-libs and
  Festival Drop. Each is a Vocal chain style plus two FX rack effects.
  - **FX** sets how much of the preset's effects you hear (0 = dry Vocal
    chain, 50% = as designed).
  - **KEY / SCALE** for the tuned presets.

  ![Presets mode](docs/vocal_presets.png)
- **Stack** (harmony stack) mode: layered backing vocals, every harmony part
  sung several times like a stack of overdubs.
  - **STACK**: 3rds, 3rd + 5th, Gospel, Octaves, Power 5ths, Choir or Big
    chorus, all in key; or the chord you hold (SCALE = MIDI keys).
  - **LAYERS** (1 to 4) per part, each with its own detune, timing and
    stereo place.

  ![Stack mode](docs/harmony_stack.png)
- **Ad-libs** mode: call and response with yourself. After each phrase your
  last word comes back in the gap, on the next 1/8 of the host beat, 1-4
  times, quieter each time and on alternating sides.
  - **STYLE**: Echo, Chipmunk, Deep, Fifth up, Stutter, Reverse or Radio.
  - **GRAB**: 1/8 note to 1 bar.

  ![Ad-libs mode](docs/adlibs.png)
- **VOICE and CARRIER**: either side can be a recorded sample.
  - **VOICE** (what talks): your mic, the SAMPLE LAB sample, or any of the 13
    BANK slots.
  - **CARRIER** (what gets shaped, in Talk box, Vowel and Vocoder): the
    synth, the LAB sample or a BANK slot, played at the pitch of your keys.
  - Sing through a recorded choir, or make one recording speak through
    another with no mic and no synth.

  ![CARRIER](docs/carrier.png)
- **Vowel** mode: no mic needed. A formant filter glides through
  A - E - I - O - U, moved by hand, by the mod wheel, by the LFO or by a
  "wah-ow" on every note.

## SAMPLE LAB

![SAMPLE LAB](docs/sample_lab.png)

- **Record** the input (turntable, line in or the sidechain). There are three
  modes: Manual, On input (threshold trigger) and On play (follows the
  transport). Or drop in WAV, AIFF, FLAC, OGG or MP3 files.
- **Edit** the waveform:
  - undo/redo, cut, copy, paste, delete, trim
  - normalize, reverse, fades, gain, silence
  - DC fix, mono, trim silence, declick
- **Time stretch** (25 to 400%, pitch kept) and **pitch shift** (±24 st, length
  kept). There are three algorithms: Rhythmic and Smooth (WSOLA), and a
  phase-locked **phase vocoder** for full mixes, chords and big stretches. **Tape speed** (turntable-style)
  and **fit to host BPM** are also there.
- **Slice** by transient detection, evenly (4/8/16) or by hand. Set loop points
  and a start point.
- **BANK**: 13 slots for recorded takes. Store the LAB sample in a slot,
  recall it, or use it as the TALK BOX voice or carrier. All slots are saved
  with your project.
- **Real-time stretch** in the Sample oscillator: **STRETCH** Speed
  (0.25-4x) or Sync.
  - Sync locks the loop to **BEATS** at your DAW's tempo.
  - Keys change the pitch but not the length.
  - Two-grain WSOLA, no latency.
- **Play** it on the Sample oscillator:
  - **Keys**: pitched around a root key.
  - **Slices**: one slice per key.
  - **One-shot**: the original pitch on every key.
  - Loops can be forward or ping-pong.
- The sample is saved inside your project.

## New in 0.16.1: file windows open in front

- **Fixed:** file windows (load a sample, export WAV) now belong to the window they were
  opened from and come to the front. Before, one could open behind the DAW,
  and the plugin then looked frozen.
- A second click on the button shows the open file window again.
- The sound and saved sessions are unchanged.

## Download

Get **Chartbreaker13-0.16.1-Windows-Setup.exe** from the
[latest release](https://github.com/NutsoSix/chartbreaker-13/releases/latest).
The portable zip and the full source are on the same page, each with a `.sha256`
checksum.

## Install

Run the Setup.exe. It installs the VST3 to the folder you choose (default
`C:\Program Files\Common Files\VST3`), and optionally the standalone app. The
standalone uses ASIO first. Or unzip `Chartbreaker13-v0.16.1.zip` and copy
`VST3\Chartbreaker 13.vst3` to your VST3 folder. Close your DAW before
installing, then rescan plugins.

Requirements: Windows 10/11 x64.

## Source and license

The full source is `Chartbreaker13-0.16.1-source.zip` on the release page, with
build steps in `BUILD.md` (JUCE 9.0.1, CMake, Visual Studio 2022). Chartbreaker
13 is licensed under the **GNU AGPLv3** (see `LICENSE`); third-party notices are
in `THIRD_PARTY_LICENSES.md`.

Chartbreaker 13 is not affiliated with Billboard or with any instrument or
software maker. Instrument families are named only to describe a sound's style.
