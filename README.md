# Dynamic Comparator Visualizer

An interactive, browser-based simulator for a **CMOS Dynamic Latched Comparator** — demonstrating clocked operation, differential signal comparison, and regenerative positive feedback used in high-speed ADC architectures.

---

## Features

- **Real-time circuit animation** — transistors highlight as they switch ON/OFF across Reset and Evaluation phases
- **Regenerative latch simulation** — positive feedback modeled through cross-coupled PMOS pair (MPC1/MPC2)
- **Differential input control** — adjust VIN+ and VIN− independently (−500 mV to +500 mV)
- **Configurable clock** — frequency (100 MHz–2 GHz range) and duty cycle controls
- **Live waveform display** — scrolling CLK, OUT_P, OUT_N, and DECISION signals
- **Auto / Manual clock mode** — step through phases manually for pedagogical analysis
- **Transistor tooltips** — hover any device for role, operation, and phase description
- **Live status panel** — phase, clock state, output voltages, decision result, cycle counter

---

## Circuit Description

```
         VDD (1.8V)
          ├──────── MP1 ──────────── MP2 ────────┤
          │       (Reset PMOS)   (Reset PMOS)     │
          │         │                 │           │
          ├── MPC1 (Cross)    (Cross) MPC2 ───────┤
          │   (gate←OUT_N)   (gate←OUT_P)         │
          │                                       │
        OUT_P ─────────────────────────────── OUT_N
          │                                       │
         MN1 (VIN+)                         MN2 (VIN−)
    (Input NMOS)                         (Input NMOS)
          │                                       │
          └──────────── MNT (Tail) ───────────────┘
                       (gate = CLK)
                            │
                           GND
```

### Operating Phases

| Phase | CLK | Behavior |
|-------|-----|----------|
| **RESET** | 0 | MP1/MP2 ON → pre-charge OUT_P, OUT_N to VDD/2 (0.9 V). MNT OFF. |
| **EVAL** | 1 | MNT ON → current flows. MN1/MN2 pull differentially. MPC1/MPC2 regenerate. Decision latches. |

### Regenerative Feedback
During evaluation, the cross-coupled PMOS pair creates positive feedback:
- If VIN+ > VIN−: MN1 pulls harder → OUT_P falls → MPC2 turns on → OUT_N pulled HIGH → MPC1 turns off → OUT_P falls faster → **OUT_P = LOW, OUT_N = HIGH → Decision = HIGH**
- The rate of regeneration scales with |ΔV| = |VIN+ − VIN−|

---

## Usage

1. Open `index.html` in any modern browser (no build step or server needed)
2. Click **▶ RUN** to start the simulation
3. Adjust **VIN+** and **VIN−** sliders to set the differential input
4. Observe the circuit nodes change color (green = HIGH, blue = LOW, yellow = mid/transitioning)
5. Watch the waveform panel for time-domain signal history
6. Switch to **MANUAL** mode to step through CLK=0 and CLK=1 phases manually
7. **Hover transistors** to read their role and operating conditions

---

## Files

```
/
├── index.html   # Complete simulator (HTML + CSS + JS, single file)
└── README.md    # This file
```

---

## Concepts Demonstrated

- **CMOS Dynamic Latched Comparator** topology (Strong ARM style)
- **Reset Phase** pre-charging and **Evaluation Phase** decision-making
- **Regenerative Positive Feedback** through cross-coupled inverter pair
- **Differential Input Comparison** and sensitivity to ΔV
- **Metastability** (observable when VIN+ ≈ VIN−)
- **Comparator Timing Analysis** — speed vs. input overdrive trade-off
- **ADC Fundamentals** — comparator as the core building block of Flash and SAR ADCs
- **Mixed-Signal VLSI** design principles

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Markup | HTML5, SVG (inline circuit schematic) |
| Styling | CSS3 (custom properties, animations, scanline overlay) |
| Simulation | Vanilla JavaScript (RAF loop, exponential state model) |
| Fonts | Google Fonts — Orbitron, Rajdhani, Share Tech Mono |

No frameworks, no dependencies, no build tools.

---

## Keywords

`Analog VLSI` · `Mixed-Signal Circuits` · `Dynamic Comparator` · `ADC Fundamentals` · `CMOS Design` · `Regenerative Latching` · `Differential Pair` · `Reset Phase` · `Evaluation Phase` · `JavaScript` · `HTML` · `CSS` · `Interactive Visualization`
