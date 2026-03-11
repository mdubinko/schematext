---
name: schematext
description: >
  Generate, read, validate, and explain electronic circuit diagrams in SchemaText
  — a plain-text schematic notation using bracket components [R1], power symbols
  (┯/┷), gate glyphs, and a structured NETLIST section. Trigger whenever the user
  wants to: draw an electronic circuit as embeddable text (chat, Slack, email,
  docs, source control); create a text-based or ASCII schematic; validate or debug
  a SchemaText diagram's connections; read or interpret a circuit diagram in any
  format; or generate a SchemaText NETLIST for a circuit. Trigger even without the
  "SchemaText" name — "text schematic", "ASCII circuit", "plain text diagram",
  "paste into Slack/email", "sketch this circuit", or "write out the schematic"
  all apply when the subject is an electronic circuit. Does NOT apply to: SPICE
  simulation files; EDA exports (KiCad, Eagle); software flowcharts; pure
  calculation scripts; or circuit theory Q&A with no diagram output.
---

# SchemaText Skill

SchemaText is a constrained plain-text notation for electronic schematics —
**not** freehand ASCII art. Its key rule is that topology (what connects to what)
is encoded precisely through character adjacency: a terminal is connected only if
a wire character directly touches the terminal glyph. Visual proximity is not
connection.

The full specification lives in `references/schematext-spec.txt`. Read it when
you need details on specific component symbols or notation rules. The summary
below covers the rules that matter most for generation.

---

## Critical rules (read these before drawing anything)

**Contact rule (§4.4):** A terminal is wired only if a wire character *directly
touches* the terminal glyph on the correct side. A single space breaks the
connection. This is the most common failure mode — don't eyeball it.

**Power and ground symbols (§3):**
- `┯` sits at the TOP of a supply line; the wire hangs *down* from it.
- `┷` sits at the BOTTOM of a return path; the wire connects *up* to it.
- Both connect via *vertical* wires only. `--┷` (horizontal wire into ground) is
  always wrong. `┯--` (supply feeding a horizontal wire) is always wrong.

```
Correct:          Wrong:
   ┯                 --┷       ┯--
   |
  [R1]
   |
   ┷
```

- `┯` and `┷` are used for ALL power rails and grounds (VDD, VCC, +5V, GND,
  0V, VSS…). Never use port-style labels like `VDD>---` for a supply rail —
  that syntax is for *signal* ports only.

**Port tagging (§5):**
- Signal inputs: `IN>----` — the name is on the LEFT, `>` marks the entry, dashes
  extend to the right into the circuit. Inputs always enter from the left.
- Signal outputs: `----<OUT` — dashes extend from the circuit, `<` marks the
  exit, name is on the RIGHT. Outputs always exit to the right.
- Never reverse these: `----<IN` and `OUT>----` are both wrong.

**Layout — horizontal first (§4.5):** For passive (2-terminal) chains, use
horizontal layout by default. Reserve vertical orientation for transistors, where
the side-entry gate is cleaner than a gate above or below.

```
Horizontal voltage divider (preferred):
  VIN>--[ R1 ]--+--[ R2 ]--+
                |            |
                +---<VOUT    ┷
```
Note the `+` at every branch point — junctions must be marked even when the wire
continues in the same direction (§4.2).

**Centering (§6.0):** For vertical 3-terminal components, the drain/source axis
runs through the *center character* of the bracket. For `[ Q1]` (5 chars:
`[`, ` `, `Q`, `1`, `]`), the axis column is `Q`. Every `|`, `▼`, `┷`, and `┯`
on that axis must land on the exact same column — count characters, don't
estimate.

**Gate glyphs (§6.3):** `╢` left of bracket = gate enters from left; `╟` right
of bracket = gate exits right. Always separate gate wire from bracket with
dashes: `----╢[ Q1]` or `[ Q1]╟----<CTRL`. No space between glyph and bracket.

**FET pin names (§10):** `g` (gate), `s` (source), `d` (drain).
**BJT pin names (§10):** `b` (base), `c` (collector), `e` (emitter).

**Arrow = source (§6.3):** `▼` marks source, points toward lower potential.
N-channel: `▼` below component (source → GND). P-channel: `▼` above component
(source → VDD).

---

## Generation workflow

Working netlist-first forces you to commit to topology before touching any
drawing characters. This prevents the "ASCII sketch" failure mode where the
diagram *looks* connected but isn't.

### Step 1 — Plan topology verbally

List every node: name it, say which pins meet there. Example:
> VDD (┯), GND (┷), IN> signal port, <OUT signal port,
> node_base: R1.2, R2.1, Q1.b, C1.2

### Step 2 — Write the NETLIST first

Commit to connectivity before drawing. Every net line must have at least one
component pin — never write an empty `GND>` or `VDD>` line with nothing after it.
Use `┷` and `┯` as net names where they appear in the diagram:

```
NETLIST
-------
┯> R1.1 R3.1
> R1.2 Q1.b R2.1 C1.2
IN> C1.1
> Q1.c R3.2 C3.1
OUT> C3.2
> Q1.e R4.1 C2.1
┷> R2.2 R4.2 C2.2
```

### Step 3 — Choose component orientations

- **Passives:** horizontal by default (`VIN>--[ R1 ]--[ R2 ]--+`).
- **Transistors:** vertical by default (gate enters from the side).
- For complex amplifiers, use a **vertical power spine**: `┯` at top, `┷` at
  bottom, two vertical wires (bias path and signal path) hanging off the supply,
  then components branching horizontally. See the `[preamp]` example in §11 of
  the spec for a correct BJT common-emitter layout.

### Step 4 — Compute axis columns (vertical components only)

For each vertical component, identify the axis column (the center character of
the bracket). Write it down as an integer. Then verify every wire above and below
lands on that exact column before placing any character.

### Step 5 — Draw the diagram row by row

- Start from the top (supply), work downward.
- Place `┯` first; hang the vertical supply wire down from it.
- At each branch point, mark with `+` — every T-junction, even when the main
  wire continues straight through.
- Place each component; verify axis alignment explicitly.
- After placing any gate glyph, confirm zero spaces between glyph and bracket.

### Step 6 — Validate (§13 checklist)

1. Every 3-terminal component has exactly 3 terminals visible.
2. Both same-axis terminals land on a continuous wire.
3. The perpendicular terminal's glyph directly touches the bracket.
4. Every named net in the NETLIST corresponds to one connected region in the
   diagram.
5. Every component pin in the NETLIST is visibly reachable in the diagram.

Also check: no `┷` at the end of a horizontal wire; no `VDD>---` for power rails;
all inputs enter from the left; all outputs exit to the right.

---

## Output format

```
[section_name]          ← header (or SYSTEM for top level)
==============

  <diagram>             ← monospace art, NO TABS

  KEY
  ---
  Q1: 2N7002 NMOS      ← values and descriptions
  ┯: VDD, +3.3V
  ┷: GND, 0V

  NOTES                 ← optional design intent
  -----
  ...

  NETLIST              ← connectivity
  -------
  ┯> R1.1
  ...
```

Wrap output in a code block so whitespace is preserved.

---

## Quick reference: common component forms

```
Passive chain (horizontal):
  VIN>--[ R1 ]--+--[ R2 ]--+
                |            |
                +---<VOUT    ┷

Vertical NPN BJT (collector up, emitter down):
        ┯
        |
       [R3]               <- collector load
        |
    -b[ Q1]               <- base enters from left
        ▼
       [R4]               <- emitter degeneration
        |
        ┷

Vertical NMOS (drain up, source down):
        ┯
        |
      [ R1]               <- drain load
        |
      [ Q1]╟----<CTRL     <- gate from right
        ▼
        |
        ┷
```

For full symbol tables, P-channel forms, diodes, op-amps, ICs, zener notation,
and the complete BJT amplifier example, read `references/schematext-spec.txt`
(especially §11 `[preamp]` for a correctly formatted multi-component layout).
