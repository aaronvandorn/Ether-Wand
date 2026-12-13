# Ether Wand

A motion theremin for your phone. Tilt and twist the phone to play: aim it up and down for pitch, turn your wrist for volume, and hold the pad with your thumb to sound. It runs entirely in the browser (Web Audio API) and is part of the same set of apps as Logic Rhythm, Boolean Melody Machine, Choir and Tape Loop Deck.

**Play it:** https://aaronvandorn.github.io/Ether-Wand/

## Getting started

1. Open the page on your phone and press **Start**. On an iPhone, allow motion access when asked. Motion sensors only work over `https://`.
2. Hold the phone however feels natural and press **Set center**. That position is the middle of the pitch range.
3. Hold the pad with your thumb and move the phone.

Press **Full screen** (or turn on your phone's rotation lock) so the screen doesn't flip as you tilt it. The screen stays awake while the app is open.

With no motion sensors (a laptop, or if you decline access), the pad takes over: drag up and down for pitch, left and right for volume.

## Play

- **Pitch trace:** a scrolling line of the last few seconds over a ladder of notes. The line gets thicker as it gets louder, the root note is highlighted, and the meter on the right shows volume.
- **Gate:** **Hold** sounds while your thumb is on the pad. **Latch** toggles with a tap. **Always** leaves it open, so volume alone shapes the sound.
- **Free / Scale / Steps:** Free plays every pitch in between. Scale (the default) lingers on the notes of the scale and slides smoothly through the gaps, so a steady sweep still glides with no jumps; **Pull** on the Sound tab sets how long it lingers. Steps lands exactly on scale notes, and Glide sets the slide between them.

## Motion

The Motion tab shows every source live, with a bar for each.

**Positions**, measured from where you pressed Set center:

- **Aim:** tipping the top of the phone up or down.
- **Twist:** turning your wrist like a dial.
- **Sweep:** swinging the phone left or right across the room (uses the gyro heading; it can drift slowly on some phones).

**Speeds and velocities**, which settle back to zero when you stop moving:

- **Aim speed, Twist speed, Sweep speed:** how fast you're making each of those moves, and which way.
- **Turn speed:** how fast you're turning in any direction.
- **Thrust, Slide, Lift:** how fast the whole phone is moving through the air along its length, across it, and out of the screen.
- **Motion:** how hard you're moving at all. As a volume control it works like bowing the air.

**Pad:** the thumb's position left/right or up/down on the pad.

Pitch and volume can each use any source (volume can also be **Fixed**, which frees your hands for other routes). **Throw** sets how far you move for the full range, or for speeds and velocities how hard you have to move; **Reverse** flips the direction; **At center** sets the volume at rest; **Steadiness** smooths out hand shake.

### More routes

Four extra routes send any source to **tremolo depth, tremolo speed, vibrato depth, brightness, drive, pitch bend (±1 octave), volume, pan, echo or reverb**. Each has an **Amount** (negative pushes the other way) and its own **Throw**, and routes to the same place add together. For example, set Volume to Fixed and send Twist to Tremolo depth, or send Thrust to Pan so pushing the phone sweeps the sound across the stereo field.

The app reads tilt, turning and short bursts of movement, not the phone's position in the room: the sensors only give acceleration, and turning that into position piles up error within a second or two. That's why the velocity sources fade back to zero.

## Sound

- **Tone:** each one is its own patch, and most change character with volume as well as pitch:
  - **Etherwave:** the classic theremin, a rounded tone that grows edgier as it gets louder.
  - **Pure sine:** a clean sine with an open filter.
  - **Vox:** two detuned saws through vowel formants that open from "oo" when soft to "ah" when loud, with a little breath.
  - **Reed:** hollow, odd-harmonic and nasal, like a clarinet or oboe.
  - **Bowed:** three saws (one an octave down) with bow noise and a slow attack; the filter opens as you lean in.
  - **Glass:** FM bell tones with an inharmonic partial; louder adds more shimmer.
  - **Saw lead:** a detuned saw synth with a sub, whose resonant filter sweeps open with volume.
  - **Whistle:** a near-pure tone over pitched breath noise.
  - **Deep:** sine plus a sub-octave square, for bass lines.
- **Lowest note** and **Range** (½ to 4 octaves), **Glide**, **Brightness** (a filter that follows pitch and opens with volume), **Drive**.
- **Vibrato:** depth, rate and delay, so it fades in after each note starts.
- **Tremolo:** depth and speed. Leave the depth at zero and route a motion to it to play the tremolo by hand.
- **Scale:** key and mode (the same twelve modes as Boolean Melody Machine) and the Pull amount for Scale mode.
- **Space:** echo timed to the BPM (1/8 to 1/2, dotted options), repeats, reverb and level.

Settings are remembered in the browser.

## MIDI

- **MIDI out:** one held note plus pitch bend, so a synth glides the way the wand does. Bend range ±2, ±12, ±24 or ±48 (sent as RPN 0 as well; set the synth to match). When the pitch moves past the bend range the wand slides to a new note, sending the new note before releasing the old one. Volume goes out as CC 11, 7, 2 or 74, or not at all.
- **Notes mode** (Send as → Notes) is for synths that ignore pitch bend, such as the Roland J-6: a new note each time the pitch crosses to the next note, with velocity from how loud you're playing. Use Steps on the Play tab so the wand's display matches what the synth plays.
- **Play the wand's own sound too:** untick it to hear only the synth (for example when the phone's audio also runs into the synth over USB).
- **MIDI learn:** every slider, plus Set center and the gate (a CC above 63 holds it open).
- Needs a browser with Web MIDI (Chrome on Android or desktop) and a USB MIDI connection. iPhone Safari has no Web MIDI.

## Jam Link and export

- **Jam Link** (tab at the bottom): shares tempo, start/stop, key and mode, and scenes with the other apps. The transport row has Play/Stop, BPM and an optional click. See [JAM-LINK.md](JAM-LINK.md).
- **Export:** saves the last stretch, or records the next, as WAV (exactly what was heard) and/or MIDI. With the transport running it works in bars; otherwise in seconds.
- **Tape Loop Deck** can capture clips from the wand like any other app.

## Files

- `index.html` is the whole app. The Jam Link and Jam Clips modules are pasted into it between `<script id="jam-link">` and `<script id="jam-clips">`; `jam-link.js` and `jam-clips.js` are the source copies, shared with the other apps.
- `peerjs.min.js` (PeerJS 1.5.4, MIT licence) is used by Jam Link's online rooms and has to be uploaded with `index.html`.

Dark and light themes. Nothing is uploaded; all audio stays in your browser.
