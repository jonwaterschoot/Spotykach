# Bugs found in the firmware

Working notes on bugs in the upstream code (Synthux-Academy/Spotykach), found while working on other features. Line numbers refer to `main` at `010b7f8` (v1.4.2).

| # | Bug | Present in | Status |
|---|---|---|---|
| 1 | Synced random LFO outputs an extra value | v1.0.1 to v1.4.2 | Fixed in `259ca5f`, [PR #30](https://github.com/Synthux-Academy/Spotykach/pull/30). Test build `77639b7` runs on hardware; output not scoped |
| 2 | Synced LFOs almost stop after an external clock reset | v1.3.1 to v1.4.2 | Fixed in `49bf210`, [PR #34](https://github.com/Synthux-Academy/Spotykach/pull/34). Bug and fix confirmed on hardware |
| 3 | MIDI CCs on an unused channel change other controls | v1.1.0 to v1.4.2 | Fixed in `0e22457`, [PR #32](https://github.com/Synthux-Academy/Spotykach/pull/32). Bug and fix confirmed on hardware |
| 4 | Flux clocked delay stays at 120 BPM | v1.3.1 to v1.4.2 | Fixed in `ee2ad89`, [PR #33](https://github.com/Synthux-Academy/Spotykach/pull/33). Bug and fix confirmed on hardware |
| 5 | Flux type switch counts three types, there are two | v1.3.1 to v1.4.2 | Fixed in `cc36383`, [PR #33](https://github.com/Synthux-Academy/Spotykach/pull/33). Harmless cleanup |

## 1. Synced random LFO outputs an extra value

**Where:** `src/core/random.lfo.h:18`, `RandomLFO::reset()`

**What happens:** With the deck A mod switch on random and clock sync on (Alt + Cycle), the CV sometimes jumps to one random value and 1 to 2 ms later to another. The first one is a glitch. Free-running, the LFO is fine.

**Cause:** In sync the clock resets the LFO once per cycle, right around the moment its phase wraps. If the wrap comes first, the LFO has already taken its new value. `reset()` then clears `_flip`, so the next sample counts as another new step and takes a second value.

**Fix:** Leave `_flip` alone.

```diff
-    void reset() { _phase = 0; _flip = false; }
+    void reset() { _phase = 0; }
```

If the reset comes first, `_flip` still belongs to the second half of the cycle, so the new value is taken as before.

**How often:** Simulated on the computer with the firmware's own clock, divider and LFO code, 6 tempos from 87 to 174 BPM and 4 sync divisions:

| Clock | Cycles with an extra value | Average length |
|---|---|---|
| Internal | 26 to 30 % | 1.0 to 1.1 ms |
| MIDI, ±0.5 ms jitter | 38 to 40 % | 1.2 to 1.3 ms |
| Either, with the fix | 0 % | |

**To check on hardware:** Scope the deck A mod output with random and sync on, before and after the fix.

## 2. Synced LFOs almost stop after an external clock reset

**Where:** `src/core/driver.cpp:163`, `Driver::_divider_reset_counts()`

**What happens:** With an external clock (TS4 or MIDI), a reset such as MIDI Start can slow clock-synced LFOs to a near stop until the next 1/16 note. It only happens when the reset arrives within 4 ms after a clock pulse that isn't on a key tick. Both decks are affected.

**Cause:** Two arguments are swapped. The signature is `_send_tick(is_common_tick, is_quarter, tempo)`, but the call passes the tempo second. `is_quarter` still ends up true, and the tempo becomes 1 BPM.

**Fix:** Done in `49bf210`, [PR #34](https://github.com/Synthux-Academy/Spotykach/pull/34).

```diff
-        _send_tick(true, _clock.tempo(), true);
+        _send_tick(true, true, _clock.tempo());
```

**Evidence:** Found by reading the code while working on the random LFO fix.

**How often:** More than the 4 ms suggests. Many DAWs and sequencers keep sending clock while stopped, so a Start often lands right after a pulse. The firmware handles MIDI once per 2 ms audio block, and a Start before the clock pulses of the same block. A Start sent together with a pulse therefore misses the window. One about 2 ms after the pulse hits it.

**Tested on hardware:** Deck A's mod output, a square LFO synced at 1/32 (Alt + Cycle fully right, Cycle LED turquoise), patched into deck A's gate in, so each LFO cycle triggers a slice. Deck A stopped, in mono Slice. MIDI clock at 20 BPM from the computer over USB, with a MIDI Start every 5 s, 2 to 3 ms after a pulse halfway between 1/16 notes. `mid_ps_a` and `mid_ps_b` at 0, so a Start only reset the clock:

- On `0e22457`, which doesn't have the fix: almost every Start was followed by a gap in the hits. One gap between pauses was about twice as long, probably a Start that missed the window.
- On `49bf210`: the hits stayed steady through all 11 Starts.

With MIDI play/stop on, the test doesn't work. A MIDI Stop runs `Deck::_stop()`, which cuts every sounding voice, so it leaves a gap with or without the fix.

## 3. MIDI CCs on an unused channel change other controls

**Where:** `src/ui/core.midi.cpp:143`, `CoreMIDI::_process_cc()`

**What happens:** A CC on a channel that neither deck listens to (by default anything but 1 and 2) still reaches the deck controls. Instead of being ignored, it changes something else:

| CC | Effect in a v1.4.2 build |
|---|---|
| 3 (Crossfade) | Works from any channel, as it has no deck |
| 85, 86 (Fwd, Rev) | Toggles recording on deck A: external for 85, internal for 86 |
| 14, 15 (Rec) | Resets all controls to their power-on values, tempo to 120 BPM |
| 20–28, 89, 90, 103, 104, 106–109 | Sets another control, mostly on deck A: CC 20 (Start) sets Offset, CC 90 (Glow) the click mix |
| 102, 105 (Grit on, Flux on) | Writes about 5 KB past the decks, into the UI's LED ring data |

Other CC numbers are ignored, as they should be. In v1.1.0 only the record and play CCs were affected. The control CCs followed in v1.2.0.

**Cause:** When the channel matches neither deck, `ref` stays `Deck::Count` (2). Unlike `_process_note_on()`, `_process_cc()` doesn't drop the event. It passes `ref` on to `_on_cc`, `_on_play` and `_on_record`, which index arrays that hold only A and B (`_pos`, `_ply_cue`, `_rec_cue` and so on) and call `_core.deck(ref)`. Index 2 is the next member in memory: `_ply_cue[2]` is `_rec_cue[0]`, `_rec_cue[2]` is the UI `_state`, `_pos[2]` is `_pos_offset[0]`, `_mod_amp[2]` is `_click_mix`.

**Fix:** Drop the CC when no deck matches, except CC 3. Done in `0e22457`, [PR #32](https://github.com/Synthux-Academy/Spotykach/pull/32). The PR asks Vlad whether CC 3 should stay channel-free.

```diff
     if (event.channel == c.midi_channel(Deck::A)) ref = Deck::A;
     else if (event.channel == c.midi_channel(Deck::B)) ref = Deck::B;
+    if (ref == Deck::Count && event.control_number != CC::CrossFade) return;
```

**Evidence:** Found by reading the code while working on the manual. The effects come from member offsets measured with the firmware compiler (arm-none-eabi-g++ 10.2) on a v1.4.2 build. It's undefined behaviour, so another build can hit other targets.

**Tested on hardware:** Over USB MIDI, with the decks on channels 1 and 2:

- On test build `77639b7`, which doesn't have the fix: CC 85 = 127 on channel 3 armed recording on deck A. Rec flashed, waiting for sound.
- On `0e22457`: the same CC did nothing. A CC 3 sweep on channel 3 still moved the crossfade from A to B and back.

CC 3 sets the mix until the fader moves again, so a sweep that ends at 0 leaves the mix on deck A even with the fader in the middle. That's how v1.4.2 already works.

## 4. Flux clocked delay stays at 120 BPM

**Where:** `src/core/fx/fx.flux.cpp:109`, `Flux::set_tempo_bpm()`

**What happens:** The clocked delay (Flux's second type, `flux` + `tap`) spaces its echoes as if the tempo were always 120 BPM. A 1/4 is always 0.5 s, whatever the internal, tap or external tempo.

**Cause:** `set_tempo_bpm()` is declared and defined but never called, on any branch or tag. `_tempo_bpm` keeps its default of 120 (`fx.flux.cpp:12`), and `_apply_time()` works out the divisions from it (`fx.flux.cpp:54`).

**Fix:** Done in `ee2ad89`, [PR #33](https://github.com/Synthux-Academy/Spotykach/pull/33). Pass the clock tempo on. The driver already calls `Deck::set_tempo()` for both decks on every 48 PPQN clock tick (`driver.cpp:125`), so the deck can hand it to its Flux:

```diff
 void Deck::set_tempo(const float value) 
 {
     _tempo = value;
+    _fx.flux().set_tempo_bpm(value);
     if (_generator.is_speed_mode(SpeedMode::Digital) && _record_tempo > 0) {
```

The fix also needs a limit. The echo buffer holds 5 s (`kDelayMaxSeconds`), and `DeLine::SetDelay()` wraps a longer delay round instead of clamping it (`deline.h:47`). Below 48 BPM one bar is longer than 5 s: at 40 BPM it's 6 s, which would play as 1 s. The PR halves the delay until it fits, which keeps the echoes on the beat. The clock keeps the tempo at 10 BPM or above, so the loop ends.

```diff
             time_s = kof * (60.f / _tempo_bpm);
+            while (time_s >= kDelayMaxSeconds) time_s *= .5f;
             break;
```

The PR offers Vlad capping at 5 s instead, if he'd rather keep the length than the beat.

**Evidence:** Found by reading the code while working on the manual. Confirmed on hardware with v1.4.2: changing the tempo doesn't change the echo spacing.

**Tested on the computer:** The real `Flux` code, a click through the clocked delay at feedback 0. The first echo came at 1, 0.5 and 0.33 s for a 1/4 at 60, 120 and 180 BPM, 4.8 s for one bar at 50 BPM, and 3 s for one bar at 40 and at 10 BPM. Without the halving, those last two came at 1 s and 4 s.

**Tested on hardware:** On `cc36383`, deck A in Slice through the clocked delay, with MIDI clock sent from the computer over USB:

- 1/4 at 60 BPM, then 180 BPM: echoes 1 s apart, then 0.33 s.
- One bar (`pitch` fully right) at 40 BPM: echoes about 3 s apart.
- 120 BPM with each pulse up to ±1 ms, then ±2 ms off the grid: the echoes stayed steady, with no wobble. `set_tempo_bpm()` skips changes under 0.002 BPM, and the clocked delay's 10 ms lag smooths the rest.

## 5. Flux type switch counts three types, there are two

**Where:** `src/core/fx/fx.flux.cpp:82`, `Flux::switch_mode()`

**What happens:** Nothing you can hear. `flux` + `tap` switches between the tape and the clocked delay as it should.

**Cause:** `mode_count` is 3, but the array lists two modes. As `mode_count` isn't a constant, `modes` is a variable-length array, a GCC extension in C++. GCC fills the third element with 0, which is `Mode::FreeDelay`, so from `ClockedDelay` the loop still lands on `FreeDelay`. It works by luck, not by design.

**Fix:** Done in `cc36383`, [PR #33](https://github.com/Synthux-Academy/Spotykach/pull/33). Count the real modes, as `Grit::switch_mode()` does:

```diff
-    auto mode_count = 3;
-    Mode modes[mode_count] = { Mode::FreeDelay, Mode::ClockedDelay };
+    static constexpr auto mode_count = 2;
+    static constexpr Mode modes[mode_count] = { Mode::FreeDelay, Mode::ClockedDelay };
```

**Evidence:** Found by reading the code while working on the manual. MSVC refuses to compile the old code ("expression did not evaluate to a constant"). With the fix, the switch went from the tape delay to the clocked delay on hardware, and in the computer test back to the tape delay.