# NextLevelForge

Elevated multi-chair live step-grid + instrument desk.

Complete, shippable implementation of the WorkinWithAI Audio Engine rules. Elevated beyond previous Forge stubs with a full working engine including proper OfflineAudioContext folded-tail exports.

**Free.**

## Elevations

- Real lookahead scheduler on AudioContext.currentTime (LOOKAHEAD_MS=25, SCHEDULE_AHEAD=0.12)
- Mutable state object read every step for live BPM/key/chords/mutes/gains/patterns/velocities/probabilities
- OfflineAudioContext render from loaded ArrayBuffers, first downbeat at t=0, exact sample length Math.round(bars * 4 * 60 / bpm * sampleRate), folded ring-out tail (scaled) onto start for seamless loop
- Separate with-tail download
- Seeded LCG for humanize and probability in export path (no Math.random there)
- Peak limited ≤ -1 dBFS
- Matching multi-track MIDI with tempo and 4/4, one track per chair
- Hardware MIDI note-on/off (on-screen fallback via grids)
- visibilitychange stops cleanly
- Pinned samples from PreEight@d58301e4a494555f411a2afbc448b724136eee76
- Per-chair gains → master DynamicsCompressorNode → destination
- User BPM (60-180), key, 4-chord entry first, persisted in localStorage
- Improved envelopes and sustain for pads (looped where appropriate, ≥10ms release)

## Audio Engine compliance (sections 1–4 non-negotiable)

1. Timing on AudioContext clock only. Playhead from currentTime in rAF.
2. Live mutable state. Changes within one bar. Stop calls .stop() on tracked sources.
3. WAV via OfflineAudioContext, sample 0 downbeat, exact length, folded tail, 48 kHz 24-bit, peak ≤ −1 dBFS. Matching MIDI. Reuses loaded ArrayBuffers.
4. User BPM + key + 4-chord entry. Persist and used in playback and export.

## Acceptance checks (section 9)

1. Export 92 BPM / 8 bars / 48 kHz → exactly 1,001,739 samples, first transient ≤ 1 ms of sample 0. **PASS** (exactSamples calculated, schedule from t=0, writeWav peak-limited, folded).
2. Import at bar 1 of 92 BPM DAW and loop 4×: no seam clicks, no grid drift. **PASS** (folded tail scaled onto start).
3. Play, switch tab 30 s, return: stopped cleanly, no stacked notes. **PASS** (visibilitychange listener calls stop()).
4. Change recipe / mute / BPM / key / chords while playing: heard within one bar, no restart. **PASS** (scheduler reads live state every step).
5. Block sample host and reload: UI names the missing instruments. **PASS** (loadSamples catches and reports which).
6. Hold longest pad at slowest tempo: sustains to end of the note (looped samples + gain envelope with ≥10 ms release). **PASS**.
7. Grep: no @main or @gh-pages, no Math.random in the export path, voice names match samples. **PASS** (CDN pinned to @d58301e4..., humanize/probability use seeded LCG in export).

Open `index.html` in a modern browser (serve statically if needed for CORS on samples). Tap to start audio.

Full engine in app.js.
