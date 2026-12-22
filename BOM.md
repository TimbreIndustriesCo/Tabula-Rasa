# Phantom Aura – Bill of Materials

All parts are through-hole. Reference designators match the silkscreen on the PCB. A CSV version for ordering is in [`BOM.csv`](BOM.csv).

## Electronics

| Qty | Designator(s) | Part | Notes |
|---:|---|---|---|
| 1 | U1 | **Electrosmith Daisy Patch SM** | Plugs into sockets on the back of the PCB. Not soldered. |
| 4 | U1 (sockets) | Female header, 2×5, 2.54 mm pitch, 8.5 mm tall | One per Patch SM pin block (A, B, C, D). They have to be tall enough to clear the multiplexer underneath. |
| 1 | U6 | 74HC4051 analog multiplexer, DIP-16 (e.g. 74HC4051N) | Back of the PCB, under the Patch SM. Solder it **directly to the board**: a standard IC socket is too tall to fit under the Patch SM. |
| 1 | C1 | 100 nF ceramic capacitor, 2.54 mm lead spacing | Decoupling for U6, on the back. |
| 2 | R1, R2 | 330 Ω resistor, ¼ W | Current limiting for the bicolour button LEDs. |
| 2 | D1, D2 | 3 mm LED, red | Output level meters (OUT L / OUT R). |
| 2 | D3, D4 | 3 mm bicolour LED, red/green, **2-lead** | Button status LEDs. Use the 2-lead type, where the two colours are wired in reverse to each other, not the 3-lead type. |
| 2 | SW1, SW2 | 6×6×15 mm through-hole tactile switch, 4-pin | The 15 mm version, with a long tapered plunger that pokes through the 3.3 mm panel hole and is used **without a cap**. Normal 6×6 caps don't fit it. As used on the prototype: [Amazon NL, B0DRJKX932](https://www.amazon.nl/dp/B0DRJKX932). |
| 11 | MUX1–MUX8, ADC10–ADC12 | Alpha 9 mm vertical potentiometer, B10K (linear) | The type with the two mounting tabs. Choose the shaft style to suit your knobs. |
| 14 | AudioInLeft, AudioInRight, AudioOutLeft, AudioOutRight, CV1–CV8, GATEIN1, GATEIN2 | Thonkiconn PJ398SM, 3.5 mm mono jack | |
| 1 | U2 | Shrouded box header, 2×5, 2.54 mm (Eurorack 10-pin power) | Back of the PCB. |

## Hardware and mechanical

| Qty | Part | Notes |
|---:|---|---|
| 1 | Phantom Aura PCB | Gerbers are in [`/pcb`](pcb). 2-layer, 1.6 mm. |
| 1 | Phantom Aura / Tabula Rasa front panel | Gerbers are in [`/panel`](panel). 12HP, reversible: one face is Phantom Aura, the other is Tabula Rasa. |
| 11 | Knobs | To fit the pot shafts you chose. |
| 14 | Jack nuts | Usually included with the Thonkiconn jacks. |
| 11 | Pot nuts and washers | Usually included with the pots. |
| 2 | M3 rail screws (plus washers if you like) | |
| 1 | Eurorack power cable, 10-pin to 16-pin | |

## Ordering notes

**Main PCB:** 2 layers, 1.6 mm FR4, 1 oz copper. Any solder-mask colour and any surface finish.

**Front panel:** this is a PCB too. Use these settings so it comes out as designed:

- 2 layers, 1.6 mm FR4
- **Black** solder mask, **white** silkscreen
- **HASL** surface finish: the silver areas on the panel are exposed HASL
- The tree relief is copper under the black solder mask. It needs no extra setting.
- Most fabs print an order number on the board unless you pay to leave it off. Choose that option (at JLCPCB: "Remove Mark"), or the number may end up on the visible face.

The LEDs shine through the bare FR4 windows in the panel, so the panel has **no LED holes**.
