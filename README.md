# Breadboard Simulator

![Breadboard Simulator preview](docs/preview.svg)

A browser-based breadboard simulator for digital logic lab practice. Place
74-series gate ICs on a virtual breadboard, wire them to the power rails
exactly like a real lab setup, and watch the LED respond — no physical
breadboard, ICs, or jumper wires needed.

Built as a single self-contained HTML file: no build step, no server, no
dependencies to install.

## Features

- **Realistic breadboard** — 24 columns, split centre channel, and
  positive/negative power rails, just like the board used in the lab.
- **74-series gate ICs** — 7400 (NAND), 7402 (NOR), 7404 (NOT), 7408 (AND),
  7432 (OR), 7486 (XOR), and 7474 (D flip-flop), with correct pinouts
  including VCC (pin 14) and GND (pin 7).
- **5V battery and power rails** — wire the battery to the rails, then feed
  each IC and give inputs by wiring pins to the VCC rail (logic 1) or the
  GND rail (logic 0).
- **Coloured jumper wires** — 8 wire colours, with soft curved routing so
  circuits stay readable. Drag either end of a wire to move it to another
  hole without redrawing it.
- **LEDs and resistors** — 4 LED colours and 220 Ω resistors; the LED lights
  up live when the circuit output is high.
- **Movable ICs** — drag an IC to another column; the circuit and LED update
  instantly, and overlapping placements are blocked.
- **Undo and clear** — step back through changes or wipe the board and start
  again.
- **Save / open circuits** — download your circuit as a file or copy it as
  text, then reopen it later by choosing the file or pasting the text back.
- **Convert to FPGA** — turn a finished breadboard circuit into a virtual
  Digilent Nexys 4 DDR (Artix-7) board: inputs become slide switches, the
  output drives an LED, and the minimized Boolean expression of your circuit
  is detected and shown automatically.

## How to use

1. Open `index.html` in any modern browser (or serve the folder with any
   static host).
2. Pick a gate IC from the **Gate IC** panel and click the board to place it
   across the centre channel.
3. Use **Add wire** to connect the battery to the power rails, the IC's VCC
   and GND pins to the rails, and the input pins to VCC (1) or GND (0).
4. Add a resistor and an LED on the output pin, with the LED's other leg
   going to GND.
5. Move input wires between the rails to change input values and observe
   the LED. When the circuit is ready, try **Convert to FPGA** to test it
   with slide switches.

## Tech stack

- HTML, CSS, and vanilla JavaScript
- Canvas 2D rendering for the board, wires, and components
- A small logic simulator that evaluates gate outputs, flip-flop state, and
  LED state on every change
- Quine–McCluskey minimization for the Boolean expression shown in FPGA mode

## Project structure

```
.
├── index.html        # the whole simulator (markup, styles, and logic)
└── docs/
    └── preview.svg   # preview image used in this README
```

## Author

**Mostakim Hossain** — Computer Science and Engineering, Khulna University of
Engineering & Technology (KUET).

Made for digital logic design (DLD) lab practice.

## Contributors

- [Mostak1m](https://github.com/Mostak1m) — Mostakim Hossain
- [meta-muse-ai](https://github.com/meta-muse-ai) — Muse AI
