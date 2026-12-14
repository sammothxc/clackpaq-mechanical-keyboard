# CLACKPAQ Modern: Bill of Materials

Pulled from `pcb/clackpaq-modern/clackpaq-modern.kicad_pcb` (Rev A, 12-13-2026).

## Boards (PCBWay)

| Item | Qty needed | Notes |
| --- | --- | --- |
| Main PCB | 1 | `fab/clackpaq-modern-pcb-gerbers.zip`. 406.4 × 125 mm, 2 layers, FR4 1.6 mm, 1 oz |
| Switch plate | 1 | `fab/clackpaq-modern-plate-gerbers.zip`. 431.8 × 101.6 mm, FR4 1.6 mm, 1 oz copper (no net) under mask |

## Electronics

| Ref | Part | Qty | Package / notes |
| --- | --- | --- | --- |
| A1 | Raspberry Pi Pico (RP2040) | 1 | On pin headers |
| - | 1×20 male pin header, 2.54 mm | 2 | For A1; skip if the Pico comes with headers |
| D2–D91 | 1N4148 | 90 | DO-35 axial, 7.62 mm hole spacing |
| D1 | 1N5817 Schottky | 1 | DO-41 axial, 10.16 mm hole spacing; +5 V -> Pico VSYS |
| U1 | L7805 5 V regulator | 1 | TO-220; 12 V -> 5 V |
| C1 | 100 nF capacitor, >25 V (50 V preferred) | 1 | On +12 V. Footprint is radial, 5.0 mm lead spacing; a 5.08 mm ceramic disc/MLCC fits |
| C2 | 100 nF capacitor | 1 | On +5 V; same footprint |
| Q1, Q2 | 2N3904 NPN | 2 | TO-92; DATA/CLK open-collector drivers |
| R5, R6 | 1k | 2 | 1/4 W axial, 10.16 mm hole spacing |
| R3, R4, R9 | 4.7k | 3 | 1/4 W axial |
| R1, R2, R10 | 10k | 3 | 1/4 W axial |
| R7, R8, R11 | 22k | 3 | 1/4 W axial |
| J1 | 2×3 right-angle pin header, 2.54 mm | 1 | To the Compaq keyboard cable (GND, +12V, GND, RST, DATA, CLK) |

## Keys
| Item | Item | Qty |
| --- | --- | --- |
| MX-style switches, 3- or 5-pin | 91 | Plate-mount, so 3-pin and 5-pin both work |
| Kailh MX hotswap sockets | 91 |  |
| Plate-mount stabilizers, 2u | 5 | Backspace, Enter, LShift, numpad +, numpad Enter. Most kits have only 4 × 2u, so you need a spare 2u |
| Plate-mount stabilizer, 6.25u | 1 | Spacebar |
| Keycaps | 91 | Sizes below |

### Keycap sizes

My recommended set: [Carbon PBT Double Shot Retro Orange](https://www.amazon.com/dp/B0D14Z76RH)
| Size | Qty | Keys |
|---|---|---|
| 1u | 78 | Everything else (incl. RAlt, RCtrl, RFn) |
| 1.25u | 3 | LCtrl, LAlt, LCode |
| 1.5u | 2 | Tab, Backslash |
| 1.75u | 2 | Caps Lock, RShift |
| 2u | 1 | Backspace |
| 2u vertical | 2 | Numpad +, Numpad Enter |
| 2.25u | 2 | Enter, LShift |
| 6.25u | 1 | Space |

Check before buying: a standard ANSI set has a 2.75u RShift, not 1.75u (65%-layout kits often include a 1.75u one).
The vertical 2u numpad + and Enter come with any set that has a full numpad. LCode has no standard legend, so you can use a blank or novelty 1.25u.

## Assembly Hardware

| Item | Qty | Notes |
| --- | --- | --- |
| M2 standoff, 3 mm, female-female | 10 | PCB to plate |
| M2 × 3 mm screw | 10 | Plate side |
| M2 × 3.5 mm screw | 10 | PCB side |
| M2 washer, 0.4 mm | 10 | Under the plate-side heads |
| M3 × 8 mm screw + M3 nut | 1 | Bolts the 7805 tab down; no washer on the top side |
