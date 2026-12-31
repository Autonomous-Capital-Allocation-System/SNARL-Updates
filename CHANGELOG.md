# SNARL changelog

## 1.1.1 (2026-12-31)
- Trial: the 1.5 second mute now comes first after 10 seconds, then every 22.5 seconds, also in bounces. Your own wavetables need a license: the trial plays the built-in one, and your project keeps yours.
- Licensed SNARL and SNARL FX sound and work exactly as in 1.1.0. Projects and presets open as before.

## 1.1.0 (2026-12-18)
- **New: SNARL FX, included free with SNARL.** The whole SNARL chain as an effect: put it after any synth, or on any
  audio track, and your sound replaces SNARL's growl source. The Talk pad, wobble, mangle chain, Squash, Wub, sub and
  Snarl knob all work on it. An Input panel sets the level (AUTO keeps any source reacting the same), the pitch
  (DETECT follows what it hears, KEY for chords and noisy sources; MIDI notes always win) and the sub (SPLIT keeps your
  own low end, GEN adds SNARL's sine). Fold and Drive run 8x oversampled for clean highs, with an HQ switch for even
  cleaner ones (offline renders always use HQ). On Mac it is a MIDI-controlled effect, so Logic can send it notes.
  Your SNARL license unlocks it; the installer puts both plug-ins in place.
- **Your own wavetables:** drag a WAV or AIFF onto SNARL, or press LOAD in the Source panel. Use one held note
  rendered from any synth, a single cycle (a 4096-sample file counts as one cycle), or a wavetable WAV. The Wave knob
  sweeps through it and the whole chain works on it. It saves inside your project and in your own presets; BUILT-IN
  goes back.
- The user guide has two new pages (Your own wavetables, SNARL FX) and the Start here card has a SNARL FX step.
- Existing projects and presets sound exactly the same.

## 1.0.1 (2026-12-14)
- Wording: the Squash stage is now labelled "3-band squash", and its tooltips and the user guide describe it
  in our own words. The user guide has new screenshots to match.
- No sound changes: projects and presets sound exactly the same.

## 1.0.0 (2026-12-09)
The first full release. Thanks to our beta testers: almost everything new here comes from your notes.
- **Type exact values:** right-click any knob (or the big SNARL knob) and pick "Type value...", or
  Ctrl-click it (Cmd-click on Mac). Type in the knob's own unit: 45 (%), 1.5k (Hz), 2 s, -3 (dB).
  Double-click still resets a knob.
- **Rearrange the chain:** Fold, Talk, Comb, Metal, Drive and the new Smear can run in any order. Drag a
  stage by its name in the MANGLE rack, or use its arrows. The order saves with your project and presets,
  and changing it while a note plays never clicks. Squash and Wub always come last.
- **Choose what the SNARL knob pushes:** the new LINKS button under the knob turns its pull on Fold, Talk
  resonance, Grit, Comb, Drive and Squash on or off, one by one.
- **Comb + / - switch:** pick buzzy (+) or hollow (-) with one click; the knob sets how strong.
- **SMEAR,** a new stage: a chain of up to 24 allpass filters that turns every edge into a falling laser
  chirp and smears the attack. Freq sets where, Focus how sharp.
- **26 new presets (50 in all):** Reese, Sub, Pluck, Lead, Texture and FX sounds, plus more metallic pumps.
  The preset menu is now grouped by type, and the arrows next to it step to the previous / next preset.
- The wobble trace next to HOLD now follows the real wobble exactly, even while you turn knobs on a held
  note (it used to look erratic, especially in FL Studio). Turning Pitch Env up on a held note no longer
  makes the note swoop: the punch belongs to the next note.
- A new instance opens at your chosen window size, and buttons respond to the first click on Mac.
- Old projects and presets sound exactly the same: every new control starts neutral.
- Coming in 1.1: your own wavetables and extra drawable LFOs.

## 0.9.0-beta.7 (2026-11-03)
- DICE: roll a new sound in one click. Pick a style, speed and intensity, choose
  which parts may change, lock the ones you like. BACK undoes a roll, HOLD TO HEAR
  plays a note, Save as preset keeps it.
- Metallic pump sounds: PUMP (Duck, Swell, Pluck, Chop) pulses the growl with the
  beat while the sub stays steady; PITCH ENV (Punch, Dive); METAL ring modulation.
  Six new presets: Metal Pump, Zap Pluck, Chainsaw 32, Kick Punch Sub, Dive Bomb,
  Hold Shriek.
- HOLD: the shriek without the wobble; drag the H marker on the Talk pad.
- Window size menu (85-200 %), remembered per user.
- Help line and a Start here card. Old projects and presets sound the same.
