# TPA3255 Stereo Amplifier

Hey! This is my homemade high-power stereo amplifier board. It's built around TI's **TPA3255** Class-D chip and aims for about **150 W per channel**: plug in a phone or a music player, connect two speakers, and it should fill a room with plenty to spare.

I designed the whole thing in **KiCad 10**: schematic, 4-layer PCB, and all the files a factory needs to make it.

<img width="940" height="793" alt="image" src="https://github.com/user-attachments/assets/bd1d1c14-1db5-46c1-98ba-4436c6d6816c" />
<img width="940" height="649" alt="image" src="https://github.com/user-attachments/assets/955eadf3-e13a-4729-bb0f-047a55e9d5c2" />
---

## What it does, in plain words

Here's how a song gets from your phone to your speakers:

1. **Music comes in** through two RCA jacks (left/right) or a 3.5 mm AUX jack.
2. **A slide switch** picks RCA or AUX.
3. **A dual volume knob** (10k log pot) turns both channels down together.
4. **Two OPA1678 op-amps** clean up the signal and turn it into the balanced (differential) form the amp chip wants.
5. **The TPA3255** is the muscle. It switches the 48 V supply on and off about 450,000 times a second to drive the speakers. That's why it's efficient and doesn't need a giant heatsink.
6. **LC filters** (a 10 µH coil plus capacitors on each output) smooth that fast switching back into clean audio.
7. **Screw terminals** go out to your two speakers.


## Power, and how it protects itself

It runs from a single **48 V DC** supply (a laptop-brick style or bench supply that can deliver enough current for your volume level). Everything else is made on the board:

- **Fuse (10 A, slow-blow):** stops a short from turning into smoke.
- **Reverse-polarity protection:** a big MOSFET (IRFB4110) blocks the supply if you plug it in backwards. A 15 V zener protects the MOSFET's gate.
- **TVS diode (1.5SMC62A):** soaks up voltage spikes on the 48 V input.
- **Soft start-up:** the 12 V helper rail only turns on once the input rises above about **36 V** and turns off below about **34 V**, so the amp doesn't do weird things while the supply ramps up or down.
- **ESD protection** on the audio inputs, so static from a cable doesn't kill the op-amps.
- **The TPA3255's own safety features:** over-current, over-temperature, under-voltage and DC-on-speaker protection.

There are two little status lights and a button:

| Thing | What it means |
|---|---|
| Red LED | **Fault**: the chip shut itself down (short, overheating, bad supply). |
| Yellow LED | **Clipping or getting hot**: turn it down a bit. |
| Button | **Reset / mute**: hold it to mute, release it to clear a fault. |

## The board itself

| | |
|---|---|
| Size | **175 × 130 mm** |
| Layers | 4 (top 2 oz, two inner 1 oz, bottom 2 oz copper), 1.6 mm thick |
| Finish | ENIG (gold), green solder mask, white text |
| Mounting | 4 × M3 holes in the corners |
| Heatsink | **ATS-TI1OP-519-C1-R3**, the same one TI uses on its own TPA3255 evaluation board, held by 2 × M3 screws |

Most of the PCB is solid ground copper, stitched between layers with lots of little vias. The noisy high-power parts are on one side of the board and the quiet audio input parts are on the other, so they don't interfere with each other.

---

## What's in this repo

```
Amplifier.kicad_pro / .kicad_sch / .kicad_pcb   ← the KiCad project (open the .kicad_pro)
Amplifier.pretty/            ← custom footprints I drew from datasheets (RCA jacks, heatsink)
Amplifier.kicad_dru          ← extra design rules (e.g. wider spacing around 48 V copper)
Amplifier-BOM.csv            ← full parts list from the schematic
Amplifier-JLCPCB-BOM.csv     ← same list with real JLCPCB/LCSC part numbers and prices

```

