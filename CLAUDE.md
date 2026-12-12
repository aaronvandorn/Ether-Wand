# Ether Wand — notes for Claude

Motion theremin for phones. Device orientation (alpha/beta/gamma → rotation matrix) gives Aim (elevation of the phone's top edge), Twist (roll about that axis) and Sweep (heading), all relative to the Set center reference; devicemotion gives a Motion envelope. Pitch and volume each map from one of these. Tones are voice patches in `VOICES` (oscillators at pitch ratios, optional FM, breath noise, vowel formants or a peaking band), all driven by one ConstantSource frequency (`A.freq`) and rebuilt on Tone change; `voiceFrame()` moves filter cutoff, drive heat, FM depth and formants with pitch and volume each frame. Shared chain after the voice: drive → lowpass → VCA → tempo echo and convolution reverb. Scale mode bends pitch through an S-curve between neighboring scale notes (`snapSemi`), so it lingers on notes but stays continuous. Hold/Latch/Always gate on the pad. MIDI out is one held note plus pitch bend (legato note changes past the bend range) and a volume CC. Falls back to the touch pad when no sensor events arrive.

## Ecosystem rules (shared by all of Aaron's music apps)

- This app is one of a set of single-file web apps on GitHub Pages (`aaronvandorn.github.io/<Repo>/`): Logic-Rhythm, Boolean-Melody-Machine, Choir, Tape-Loop-Deck, Mixing-Desk, Drum-Foundry, Axis-Stack, P-6, Ether-Wand, plus the planned Logic-Groove-Box. Everything lives in `index.html`. There is no build step.
- Shared modules are pasted into `index.html` between marker comments, and the repo keeps a source copy: Jam Link (`jam-link.js`, see JAM-LINK.md) and Jam Clips (`jam-clips.js`). Edit the source copy, paste the same block into every app that uses it, and check that the copies match. Don't change a module in one app only. Jam Link's APP_NAMES has no entry for `wand` yet, so the dock shows "wand"; adding it means updating every app's copy.
- Look: Tape Loop Deck hardware-console style, light by default, Light/Dark toggle on `<html data-theme>`. The light theme uses Logic Rhythm's light palette, with blue as the accent in place of amber. Clock colors `--c0`–`--c5` are the same in both themes. Fonts are Archivo Narrow and Space Mono.
- Every app has Jam Link transport (40–240 BPM, 4 beats to the bar), Jam Clips MIDI + WAV export, and MIDI-learnable major controls, and follows Form Link where it applies (quantize to the bar's `scale`).
- Key & mode go over Jam Link as `{ root: 0–11, mode: id }` with Boolean Melody Machine's mode ids (`major`, `minor`, `dorian`, … `chromatic`).
- US English spelling in UI text and docs.
- Push finished changes to this repo unless Aaron says a change is only a test.
- Motion sensors need https and don't work inside the claude.ai artifact preview; test on the Pages site.
