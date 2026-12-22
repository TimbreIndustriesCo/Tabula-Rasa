# Tabula Rasa – Pinout for Firmware

This is the hardware map for writing your own firmware, using the **Tabula Rasa** face of the panel. The module is built around the **Electrosmith Daisy Patch SM**, and the pin names below are the Patch SM pin names used in [libDaisy](https://github.com/electro-smith/libDaisy) (`DaisyPatchSM::A2`, `DaisyPatchSM::C5`, …).

**Easiest route:** include [`firmware/tabula_rasa_hw.h`](firmware/tabula_rasa_hw.h). It names every control after its panel label (`POT_1`, `CV1`, `BUT_1`, `GATE_2` …) and handles the details below for you. For a complete working program, see the [starter patch](firmware/examples/starter).

## Panel overview

```
            TABULA RASA
  POT 1                     POT 8
              POT 5
  POT 2                     POT 9
              POT 6
  POT 3                     POT 10
              POT 7
  POT 4                     POT 11
        (LED)       (LED)
        BUT 1       BUT 2

 GATE 1    (LED) (LED)     GATE 2
              OUT
 IN L  CV1  CV2  CV3  CV4  OUT L
 IN R  CV5  CV6  CV7  CV8  OUT R
```

## Pots (11)

Every pot is wired between 0 V and 3.3 V, so it reads **0.0 fully counter-clockwise and 1.0 fully clockwise**.

| Panel label | Position | Wiring | Patch SM pin | PCB reference |
|---|---|---|---|---|
| POT 1 | Left column, top | Multiplexer channel 0 (Y0) | A2 via mux | MUX1 |
| POT 2 | Left column | Multiplexer channel 1 (Y1) | A2 via mux | MUX2 |
| POT 3 | Left column | Multiplexer channel 2 (Y2) | A2 via mux | MUX3 |
| POT 4 | Left column, bottom | Multiplexer channel 3 (Y3) | A2 via mux | MUX4 |
| POT 5 | Centre, top | Direct, ADC_10 | **A3** | ADC10 |
| POT 6 | Centre, middle | Direct, ADC_11 | **D9** | ADC11 |
| POT 7 | Centre, bottom | Direct, ADC_12 | **D8** | ADC12 |
| POT 8 | Right column, top | Multiplexer channel 4 (Y4) | A2 via mux | MUX5 |
| POT 9 | Right column | Multiplexer channel 5 (Y5) | A2 via mux | MUX6 |
| POT 10 | Right column | Multiplexer channel 6 (Y6) | A2 via mux | MUX7 |
| POT 11 | Right column, bottom | Multiplexer channel 7 (Y7) | A2 via mux | MUX8 |

### The multiplexer

The eight side pots share one ADC input through a 74HC4051 eight-channel multiplexer (U6). It runs from the Patch SM's 3.3 V supply.

| Multiplexer signal | Patch SM pin |
|---|---|
| Common output (Z) | **A2** (ADC_9) |
| Select S0 (least significant bit) | **D2** |
| Select S1 | **D3** |
| Select S2 | **D4** |

In libDaisy, set it up with `AdcChannelConfig::InitMux(A2, 8, D2, D3, D4)` and read channel *n* with `adc.GetMuxPtr(…, n)`. Because the Patch SM's default ADC setup doesn't include a multiplexer, you have to re-initialise the ADC yourself. `tabula_rasa_hw.h` does this for you.

## CV inputs (8)

These are the Patch SM's CV inputs, which scale Eurorack voltages down for the processor: roughly **−5 V to +5 V**, and **inverted in hardware**. Read them with `AnalogControl::InitBipolarCv()`, which undoes the inversion and returns **−1.0 to +1.0**. An unpatched input reads about 0.

| Panel label | Position | Patch SM pin | PCB reference |
|---|---|---|---|
| CV1 | Upper row, 2nd from left | **C2** | CV4 |
| CV2 | Upper row, 3rd from left | **C3** | CV3 |
| CV3 | Upper row, 3rd from right | **C4** | CV2 |
| CV4 | Upper row, 2nd from right | **C5** | CV1 |
| CV5 | Lower row, 2nd from left | **C9** | CV8 |
| CV6 | Lower row, 3rd from left | **C8** | CV7 |
| CV7 | Lower row, 3rd from right | **C7** | CV6 |
| CV8 | Lower row, 2nd from right | **C6** | CV5 |

> **Heads-up:** the panel labels don't follow the Patch SM's own CV numbering. Tabula Rasa CV1 is the Patch SM's CV_4 input (pin C2), and so on. The PCB references were numbered in mirror order to make the board easier to route. If you use libDaisy's `hw.GetAdcValue(CV_1)` directly, you'll be reading the jack labelled **CV4**. `tabula_rasa_hw.h` maps everything to the panel labels, so with it, `CV1` really is CV1.

## Gate inputs (2)

| Panel label | Patch SM pin | libDaisy |
|---|---|---|
| GATE 1 | **B10** | `hw.gate_in_1` |
| GATE 2 | **B9** | `hw.gate_in_2` |

`State()` is true while the gate is high. `Trig()` is true once, when the gate goes high.

## Buttons (2)

Each button connects its pin to **GND** when pressed. Use the internal pull-up; the pin reads low while the button is pressed.

| Panel label | Patch SM pin | PCB reference |
|---|---|---|
| BUT 1 | **B7** | SW1 |
| BUT 2 | **B8** | SW2 |

In libDaisy, `daisy::Switch` uses the pull-up and active-low reading by default: `button.Init(DaisyPatchSM::B7);`

## LEDs (4)

### BUT 1 / BUT 2 LEDs: bicolour red/green

Each LED above a button is a 2-lead red/green LED. The two colours are wired in opposite directions inside it, and it sits between two GPIO pins with a 330 Ω resistor in series.

| LED | Pin A | Pin B | PCB reference |
|---|---|---|---|
| Above BUT 1 | **D1** | **D10** | D3 (via R1) |
| Above BUT 2 | **D5** | **D6** | D4 (via R2) |

| Pin A | Pin B | Result |
|---|---|---|
| High | Low | One colour |
| Low | High | The other colour |
| Low | Low | Off |

Which direction gives green depends on how the LED was soldered. Check once and set `BICOLOUR_A_HIGH_IS_GREEN` in `tabula_rasa_hw.h`. Switching rapidly between the two directions mixes the colours (amber), and PWM dims them.

### OUT LEDs: single red, on the CV outputs

| LED | Driven by | Patch SM pin | PCB reference |
|---|---|---|---|
| Left OUT LED | `hw.WriteCvOut(CV_OUT_1, volts)` | **C10** | D1 |
| Right OUT LED | `hw.WriteCvOut(CV_OUT_2, volts)` | **C1** | D2 |

These are driven by the Patch SM's two CV outputs (0–5 V), so their brightness can be set smoothly. There's no series resistor; the outputs' 100 Ω impedance limits the current. **Stay at or below about 3.5 V** (about 15 mA). The CV outputs aren't available as jacks on this module.

## Audio

| Panel label | Patch SM pin | In the audio callback |
|---|---|---|
| IN L | **B4** | `in[0]` |
| IN R | **B3** | `in[1]` |
| OUT L | **B2** | `out[0]` |
| OUT R | **B1** | `out[1]` |

**IN R is normalled to IN L:** with nothing patched into IN R, it receives the IN L signal. A mono source in IN L therefore feeds both channels. To detect mono in software, compare the two inputs: they're identical when only IN L is patched.

## Power and unused pins

| Patch SM pin | Use |
|---|---|
| A1 | −12 V in |
| A5 | +12 V in |
| A4, A7 | GND |
| A10 | 3.3 V out (feeds the pots and the multiplexer) |
| A6, A8, A9, B5, B6, D7 | Not connected |

Pins D2–D6 normally carry the Patch SM's SD card signals. Here they're used for the multiplexer and an LED, so **there's no SD card support** on this board. The Patch SM's own USB port works as normal for flashing and for printing debug messages.

## First-build check

This map comes from the final schematic and PCB. Run the [starter patch](firmware/examples/starter) on your first build: it prints every pot, CV and gate over USB, so you can check that each one moves the value you expect.
