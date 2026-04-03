# ratios

A browser-based polymodulated sequencer inspired by **wake**, tehn's sequencer for the monome grid / norns platform. Built to explore the same modulation architecture in the browser, without any hardware.

- Source instrument: [wake.lua](https://codeberg.org/tehn/iii-scripts/raw/branch/main/grid/wake.lua) by [tehn](https://nnnnnnnn.co)
- Docs: [monome.org/docs/iii/library/wake/](https://monome.org/docs/iii/library/wake/)

## What wake does

wake is a variation of [awake](https://l.llllllll.co/awake) where a primary note sequence is continuously **modulated** by four independent secondary sequences. The secondary sequences each control a different parameter of the output note — offset, octave, length, and velocity — and each runs at its own speed and loop length.

The key insight is that all five sequences run *simultaneously but asynchronously*. Because their loop lengths and clock divisions differ, they drift in and out of phase with each other, producing an evolving pattern that doesn't repeat for a very long time despite being built from short, simple sequences.

## How it works

### The five sequences

| Seq | Color | Role | Values | Center/default |
|-----|-------|------|--------|----------------|
| 0 | amber | **NOTE** — trigger gate + scale degree | 0 (rest) or 1–7 | — |
| 1 | cyan | **OFFSET** — shifts the note ±3 scale steps | 1–7 | 4 (neutral) |
| 2 | blue | **OCTAVE** — shifts the note ±3 octaves | 1–7 | 4 (neutral) |
| 3 | pink | **LENGTH** — note duration | 1–7 | varies |
| 4 | lime | **VELOCITY** — output velocity | 1–7 | varies |

Seq 0 is a gate + pitch sequencer: a step value of `0` is a rest, and values `1–7` select a scale degree to play. Seqs 1–4 are always-active modulators — they have no "off" state, and their current value is sampled at the moment seq 0 fires.

### The modulation formula

When seq 0 steps onto a non-zero value, a note is computed by combining the current values of all five sequences:

```
nn   = poff + (7 - seq0) + (4 - seq1) + (4 - seq2) × 7
midi = diatonicScale[nn]
len  = noteLengths[seq3] × seq0.div   (in ticks)
vel  = (7 - seq4) × 21 + 1
```

`nn` is an index into a pre-built diatonic scale table (`noteTable[]`). The table is centered at the root note (`noteTable[0]` = root), extends upward through positive indices, and downward through negative ones.

Breaking down `nn`:

- `poff` — global scale offset (set in the UI, normally 0)
- `(7 - seq0)` — the primary note contribution. Seq 0 value 7 → index 0 (root), value 1 → index 6 (7th degree). Higher visual position in the grid = lower scale degree.
- `(4 - seq1)` — note offset. At the neutral value of 4 this contributes 0. Value 5 → +1 step, value 3 → −1 step, range ±3.
- `(4 - seq2) × 7` — octave offset. At neutral (4) this contributes 0. Multiplied by 7 because a diatonic octave spans 7 scale steps. Range ±3 octaves (±21 steps).

The length and velocity formulas:
- `noteLengths = [16, 12, 8, 4, 3, 2, 1]` — index 0 is the longest, index 6 the shortest. Multiplied by `seq0.div` to express duration in ticks regardless of the primary sequence's clock division.
- `vel = (7 - seq4) × 21 + 1` — value 1 → velocity 127 (loudest), value 7 → velocity 1 (softest). Range 1–127.

### The diatonic scale table

The scale table is built from a root note, base octave, and modal offset:

```
diatonic = [2, 2, 1, 2, 2, 2, 1]   (Ionian/major step pattern in semitones)
noteTable[0] = (octave + 1) × 12 + root
noteTable[i] = noteTable[i-1] + diatonic[(i + mode - 1) % 7]   for i > 0
noteTable[i] = noteTable[i+1] - diatonic[((-i - 1 + mode) % 7]  for i < 0
```

Mode rotation shifts which interval falls first in the pattern, producing Dorian, Phrygian, Lydian, etc.

### Why varied lengths produce complex patterns

The default configuration uses deliberately mismatched loop lengths:

| Seq | Loop length | Division |
|-----|-------------|----------|
| 0 | 16 steps | ÷4 |
| 1 | 7 steps | ÷6 |
| 2 | 11 steps | ÷8 |
| 3 | 9 steps | ÷4 |
| 4 | 6 steps | ÷3 |

Seqs 1 and 2 also tick at different rates relative to seq 0 (÷6 and ÷8 vs ÷4). This means the "alignment" between seq 0 firing and the modulator values shifts on every pass. The full cycle before the pattern exactly repeats is the LCM of all effective step durations — in this default setup, thousands of ticks.

## Using the demo

### Requirements

A modern browser. No server needed — open `index.html` directly from disk. Audio requires a user gesture (click the audio button) per browser autoplay policy.

### Controls

**Transport**
- `▶ play` / `⏸ pause` — start and stop the sequencer
- `⟳ reset` — return all playheads to their loop start positions
- `bpm` slider — set tempo (40–200 BPM)
- `space` — keyboard shortcut for play/pause
- `r` — keyboard shortcut for reset

**Scale**
- `root` — chromatic root note (C through B)
- `oct` — base octave for `noteTable[0]` (3, 4, or 5)
- `mode` — diatonic mode (Ionian through Locrian), which rotates the interval pattern
- `offset` — global `poff` value added to every `nn` calculation, shifting the entire output up or down by 1–2 scale steps

**Audio**
- `⊗ audio off` / `◎ audio on` — toggle the built-in synth. Uses Web Audio API: a sawtooth oscillator through a resonant low-pass filter with a short attack and velocity-scaled cutoff frequency.

### Editing sequences

Each of the five rows shows 16 steps as cells. The height of the filled bar inside a cell represents its value (1–7 scale, taller = higher value).

- **Seq 0 (NOTE):** click a cell to toggle it between rest (empty) and value 4 (middle degree). Drag up or down after clicking to adjust the scale degree.
- **Seqs 1–4:** drag any cell up or down to set its value. Values always stay in the 1–7 range.

Steps outside the current loop range are dimmed. The active playhead is shown by a bright border on the current step. When a note fires, all five active cells flash simultaneously to make the sampling moment visible.

### Per-row settings

Each row has two controls on the right side:

- **DIV** — clock division: how many master ticks elapse before this sequence advances one step. Options: ÷1, ÷2, ÷3, ÷4, ÷6, ÷8, ÷12, ÷24. A higher division makes the sequence move more slowly relative to the master clock.
- **LEN** — loop length: how many steps are active (1–16). Steps beyond this point are dimmed and skipped. Changing this is the primary way to create phase drift between sequences.

### The formula display

The info panel at the bottom shows the calculation from the most recent note trigger, with each input value color-coded to its source sequence. This makes it possible to watch how different combinations of modulator values produce different `nn` indices and therefore different output notes.

The **last note** panel shows the output note name with velocity and length. The **history** panel shows the seven most recent notes as a fading list with a bar indicating relative velocity.

## Differences from wake

ratios takes the core modulation concept from wake but diverges in several places:

- **No MIDI output.** The original wake sends MIDI note on/off messages and can follow an external MIDI clock. This demo uses the Web Audio API for an internal synth only.
- **No pset (preset) system.** The original stores and recalls up to seven snapshots to flash memory.
- **Negative noteTable indices go down.** In wake.lua, the negative side of the table is generated by *adding* intervals (so `noteTable[-1] > noteTable[0]`), which creates a mirror-scale effect when the octave modulator pulls `nn` below zero. In this demo, negative indices go *down* the scale for more intuitive behavior when dragging the octave row.
- **No note-off tracking.** The original queues note-off events using a per-tick countdown. This demo fires one-shot Web Audio nodes that expire on their own.
- **Loop range is set by length only.** The original supports setting an arbitrary start + end point by hold-dragging on the grid. Here the loop always starts at step 0 and the length slider sets the end point.
- **No grid hardware.** The original runs on norns with a 16×8 monome grid and maps button regions to edit pages, psets, clock, and scale views. The UI here exposes the same parameters through standard web controls.

## File structure

```
wakeful-seq/
└── index.html    single-file app — HTML, CSS, and JS
```

No build step, no dependencies, no npm. Google Fonts (Syncopate, Share Tech Mono) are loaded from CDN; the sequencer itself works offline if the fonts fall back to system monospace.
