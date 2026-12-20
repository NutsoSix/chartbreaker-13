# Third-party software

## JUCE

https://juce.com (version 9.0.1). Used under the GNU Affero General Public
License v3; see `LICENSE.txt`. JUCE includes these components, which Chartbreaker
13 uses:

- **FLAC** (libFLAC, BSD 3-clause): the sample is stored inside your project as
  FLAC, and FLAC files can be loaded.
- **Ogg Vorbis** (libogg and libvorbis, BSD 3-clause): `.ogg` loading.
- **JUCE's MP3 decoder**: `.mp3` loading.
- **The ASIO interface headers JUCE ships** (GPLv3): the standalone app's ASIO
  support. ASIO is a trademark of Steinberg Media Technologies GmbH.

## Algorithms and published references (no code copied)

- The PolyBLEP oscillators, the TPT/Cytomic state-variable filter, WSOLA time
  stretching (Verhelst & Roelands, 1993) and the phase-locked phase vocoder
  (Laroche & Dolson, 1999), LPC analysis (autocorrelation + Levinson-Durbin), YIN pitch detection
  (de Cheveigné & Kawahara, 2002), TD-PSOLA pitch shifting (Moulines &
  Charpentier, 1990) and
  the Peterson & Barney (1952) vowel formant values are written from the
  published descriptions, as are the Vocal chain's EQ filters (Robert
  Bristow-Johnson's *Audio EQ Cookbook* biquads) and its Linkwitz-Riley
  de-esser crossover, and the FX rack's feedback-delay-network plate reverb
  (Jot & Chaigne, 1991). The
  FFT is JUCE's.
- The supersaw detune and mix curves follow Adam Szabo's published analysis,
  *How to Emulate the Super Saw* (2010).

## Trademarks

Chartbreaker 13 is not affiliated with Billboard, Roland, Yamaha, Korg, Fairlight
or Image-Line (FL Studio, Edison). The chart patches are original sounds made on
this synth's own engine. They contain no samples. Instrument families are named
only to describe a sound's style.
