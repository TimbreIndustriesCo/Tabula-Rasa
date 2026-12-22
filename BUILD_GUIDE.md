# Phantom Aura – Build and Soldering Guide

Phantom Aura is a 12HP stereo effects module built around the Electrosmith Daisy Patch SM: a DJ filter feeding a ping-pong tape delay and a plate reverb. The front panel is reversible. One face is **Phantom Aura**; the other is **Tabula Rasa**, a neutral layout for writing your own firmware.

Every part is through-hole, so this is a relaxed build. Allow 2–3 hours.

> **Before you start:** read the whole guide once. The order matters. Some parts end up underneath the Patch SM, and the LEDs are fitted with the panel in place.

## What you need

- Everything in the [BOM](BOM.md)
- A soldering iron (a temperature-controlled one at about 330 °C is ideal) and solder
- Flush cutters
- A multimeter with a continuity beep
- Isopropyl alcohol and a brush, for cleaning flux
- A computer with Chrome or Edge and a USB-C cable, for flashing the firmware

## Orientation used in this guide

- **Front** is the side of the PCB with the pots, jacks and buttons. It faces the panel.
- **Back** is the side with the power header and the Patch SM.
- Directions such as "top-right" assume you're looking at that side with the **power header at the top**.

## Overview of the build order

1. Back side, low parts: multiplexer U6 and capacitor C1
2. Front side, low parts: resistors R1 and R2
3. Back side: power header U2
4. Back side: Patch SM sockets
5. Front side, panel fitted: jacks, pots and buttons
6. Front side, panel fitted: LEDs
7. Clip, clean and inspect
8. Electrical checks
9. Fit the Patch SM, flash the firmware and test

---

## 1. Multiplexer U6 and capacitor C1 (back)

These sit under the Patch SM, so they have to be low and go in first.

**U6 – 74HC4051 (DIP-16)**

- Place it on the **back** of the PCB.
- Match the **notch** on the chip to the notch on the silkscreen. Viewed from the back with the power header at the top, the notch is on the **left**.
- Solder it **directly to the board**. Don't use an IC socket: a socket raises the chip too far, and the Patch SM won't fit over it.
- Push the chip fully down before soldering. Tack two diagonal corner pins first, check it's flat, then solder the rest.
- On the front, clip the legs flush.

**C1 – 100 nF**

- Back of the PCB, next to U6. It isn't polarised.
- Bend it over gently if it stands taller than U6.
- Clip the legs on the front.

## 2. Resistors R1 and R2 (front)

- 330 Ω (colour bands orange, orange, brown). Not polarised.
- Lay them flat against the front of the PCB.
- Clip the legs **flush on the back**. Part of this area ends up under the Patch SM.

## 3. Power header U2 (back)

- Shrouded 2×5 header on the **back**.
- Line up the **key slot** in the shroud with the silkscreen outline.
- **RED STRIPE** on the silkscreen marks the −12 V side (pins 1 and 2). The red stripe of your ribbon cable goes on this side.
- Make sure it sits flat and square before you solder all ten pins.

## 4. Patch SM sockets (back)

The Patch SM plugs in from the back using four 2×5 female headers, one for each pin block (A, B, C, D).

- To keep everything aligned, **plug the four headers onto the Patch SM first**, then set the whole assembly onto the back of the PCB.
- **Check the orientation now.** The Patch SM's power pins are in block A, and A1 is −12 V. Viewed from the back with the power header at the top, **block A is the top-right socket**. Use Electrosmith's Patch SM pinout diagram to find A1 on the module itself.
- Tack one pin of each header, check that everything is flat, then solder the rest.
- Lift the Patch SM off again and keep it somewhere safe until step 9.

> **Tip:** with your multimeter on continuity, the socket contact that beeps to the RED STRIPE pins of the power header is A1. Check this before you ever plug the module in.

## 5. Jacks, pots and buttons (front, panel fitted)

These parts are soldered with the panel in place, so everything lines up with the holes.

1. **Pots:** each Alpha pot has a small anti-rotation tab on the front face, next to the shaft. **Snap it off** with pliers. The panel has no hole for it. If there are no tabs, you can skip this step.
2. Place all **11 pots**, all **14 jacks** and both **buttons** on the front of the PCB. Don't solder anything yet.
3. Decide which face of the panel you want to use: **Phantom Aura** or **Tabula Rasa**. You can flip it later, so this isn't permanent.
4. Lower the panel over the parts and fit the **jack nuts** and **pot nuts**, finger-tight.
5. Check that every part is sitting square and that the buttons move freely in their holes.
6. Turn the assembly over and solder **one pin per part**. Check alignment, then solder the remaining pins, including the two mounting tabs of each pot.
7. Keep the panel on for the next step.

## 6. LEDs (front, panel fitted)

The panel has no LED holes. The LEDs shine **through** bare FR4 windows in the panel, so each LED should sit **right against the back of the panel**.

**D1 and D2 – red, output meters (above the jacks)**

- These are polarised. The **short leg (cathode)** goes in the **right-hand pad**, viewed from the front with the jacks at the bottom. That's the pad connected to ground.

**D3 and D4 – bicolour red/green, button LEDs (above the buttons)**

- Either orientation works electrically. Reversing one just swaps which colour shows for which state, and the firmware can flip that. For consistency, fit both the same way, with the longer leg on the left.

**Fitting all four**

1. Insert each LED from the front, but don't solder it yet.
2. With the panel still fitted, push each LED up until its top touches the back of the panel, centred under its window.
3. Solder one leg, check it's still against the panel, then solder the other leg.
4. Clip the legs flush on the back.

## 7. Clip, clean and inspect

- On the back, clip **all** leads flush. This matters most in the area under the Patch SM: jack and pot legs there must not touch its underside.
- Clean off the flux with isopropyl alcohol and a brush.
- With a bright light, check every joint for bridges, especially at the Patch SM sockets, U6 and the power header.

## 8. Electrical checks (Patch SM still unplugged)

Set your multimeter to resistance or continuity and measure at the power header:

| Measure between | Expected |
|---|---|
| +12 V (pins 9–10) and GND (pins 3–8) | Not a short |
| −12 V (pins 1–2) and GND | Not a short |
| +12 V and −12 V | Not a short |

If any of these beep as a short, **don't power up**. Find the bridge first.

## 9. Fit the Patch SM, flash and test

1. Plug the **Patch SM** into its sockets. Make sure **A1 is in the top-right socket**, as checked in step 4, and that every pin is seated.
2. Connect the power cable with the **red stripe on the RED STRIPE side** of the header. Connect the other end to your case, and power up.
3. Flash the firmware:
   - Download the `.bin` from the [firmware folder](firmware).
   - Connect the Patch SM to your computer over USB-C.
   - Put the Patch SM into DFU mode: **hold BOOT, tap RESET, release BOOT**.
   - Open the Daisy Web Programmer at <https://flash.daisy.audio/>, choose **DFU in FS Mode**, select the `.bin` and flash it.
   - Phantom Aura doesn't use the Daisy bootloader, so there's nothing else to install.
4. Test every control:
   - Each pot should sweep smoothly over its full range.
   - The OUT L and OUT R meters should light with audio.
   - The button LEDs should respond to the buttons.
   - Audio should pass from IN L/R to OUT L/R.
   - Patch a clock into CLOCK; the delay should lock to it.

## Troubleshooting

| Symptom | Check |
|---|---|
| Nothing works at all | Power cable orientation; the Patch SM fully seated and the right way round |
| One pot does nothing or controls the wrong thing | Solder joints on that pot. For the 8 side pots, also check U6 and its orientation. |
| All 8 side pots dead | U6 orientation (notch) and its solder joints; C1 |
| A meter LED never lights | D1/D2 polarity: the short leg goes in the right-hand pad |
| A button LED shows the "wrong" colour | Harmless: the LED is fitted the other way round. Flip the colour setting in the firmware, or swap the LED's orientation. |
| No audio on the right channel when only IN L is patched | That's normal. IN R copies IN L when nothing is patched into IN R, so both outputs get the left input. |

## Flipping the panel

Undo the jack and pot nuts, lift off the panel, turn it over and refit it. The holes and LED windows line up on both faces. The firmware doesn't change; on the **Tabula Rasa** side the controls are generic and numbered. See [PINOUT.md](PINOUT.md) for how those numbers map to the hardware.
