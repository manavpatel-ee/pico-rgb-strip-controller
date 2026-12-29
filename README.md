# Raspberry Pi Pico 5V RGB LED Strip Controller

A MicroPython project for driving a common-anode 5 V analog RGB LED strip from a Raspberry Pi Pico using a mixed NPN/MOSFET driver stage on an 830-point breadboard.

## Overview

Because Raspberry Pi Pico GPIO pins output 3.3 V logic and cannot sink high strip currents directly, each color channel uses a two-stage driver:
* **Red channel (`GP13`):** Non-inverting emitter-follower (`2N3904`) driving an NPN power transistor (`TIP31C`).
* **Green (`GP14`) & Blue (`GP15`) channels:** Common-emitter inverting stages (`2N3904` + `10 kΩ` pull-ups) driving N-channel MOSFETs (`IRFZ24`). PWM duty cycles for Green and Blue are inverted in software (`65535 - duty`) to compensate.

---

## Bill of Materials (BOM)

* 1× Raspberry Pi Pico (with headers) + Micro-USB / USB-C data cable
* 1× 830-point breadboard + jumper wires
* 1× 5 V common-anode RGB LED strip
* 1× 5 V DC power supply (≥ 2 A)
* 3× `2N3904` NPN transistors
* 1× `TIP31C` NPN power transistor
* 2× `IRFZ24` N-channel MOSFETs
* Resistors:
  * 1× `330 Ω`
  * 1× `100 Ω`
  * 2× `1 kΩ`
  * 3× `10 kΩ`

---

## Firmware Setup (Load Before Wiring)

1. Install [Thonny](https://thonny.org/).
2. Hold **BOOTSEL** on the Pico, plug it into your computer, release, and copy the latest MicroPython `.uf2` from [micropython.org](https://micropython.org/download/RPI_PICO/) onto the `RPI-RP2` drive.
3. Open Thonny, select the **MicroPython (Raspberry Pi Pico)** interpreter, and save the code below to the Pico as `main.py`.
4. Unplug the Pico before building the circuit.

### `main.py`

```python
from machine import Pin, PWM
import time

LEVEL = 0.3
red, green, blue = (PWM(Pin(n)) for n in (13, 14, 15))
for ch in (red, green, blue):
    ch.freq(1000)

def set_color(r, g, b):
    red.duty_u16(int(r * 257 * LEVEL))
    green.duty_u16(65535 - int(g * 257 * LEVEL))
    blue.duty_u16(65535 - int(b * 257 * LEVEL))

while True:
    for c in ((255, 0, 0), (0, 255, 0), (0, 0, 255),
              (255, 180, 0), (0, 255, 255), (255, 0, 255)):
        set_color(*c)
        time.sleep(1)
