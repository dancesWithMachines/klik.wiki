# Introduction
![Klik logo](https://raw.githubusercontent.com/dancesWithMachines/dancesWithMachines.github.io/main/assets/klik/klik_logo.png) is a modular, open source, assistant-controlled physical button clicker.
The project is based on Raspberry Pi-Pico W, and utilizes [Adafruit IO](https://io.adafruit.com/) API and [IFTTT](https://ifttt.com/explore) for integration with assistants. Source code is written in C.

![Klik](https://raw.githubusercontent.com/dancesWithMachines/dancesWithMachines.github.io/main/assets/klik/klik_uncolored.png)

## Usage
The basic idea for Klik is to be attached to some kind of device (electric or analog) and physically control it. Klik is equipped with servo, that with use of swing-arm, can click, un-click or tap the buttons (currently single servo is supported).

## Component approach, open source
Klik was designed to be adapted for user needs, so think of each component as an example rather than ready solution. For example: you can completely ditch the proposed form of Klik and design your own, while keeping the PCB and the firmware.

## Zero-waste, preserving existing solutions
The main goal is to preserve the stuff you already own. Why change something working, just to get the same thing but with the internet connection. This produces both unnecessary cost and waste.

The great example are Roomba(s). The older models are still perfectly capable but lack the option for "remote start". You can attach Klik to Roomba's dock (or even to the cleaner itself) and start it with your preferred assistant.

## Cheap and simple
Klik uses basic electronic components: headers, buttons, servo, resistors, led diode and Raspberry Pi-Pico W as it's core. The case and swing-arms examples are no larger than 10x10x10cm, so they can be reproduced on the smallest 3d printers. PCB can be easily etched at home, and all components mount onto it.

The firmware is released as binary file so you don't have to go through a hustle of preparing programming environment.
Drag and drop the file to Pi-Pico, and you are ready to go.

# Links

Learn more about Klik, visit [docs / article on my website](https://dancesWithMachines.github.io/klik).

[💾 Download Klik - binary](https://github.com/dancesWithMachines/klik/releases)

[💾 Download source code](https://github.com/dancesWithMachines/klik)

[💾 Download case and swing arms](https://www.thingiverse.com/thing:5632625)

[💾 Download Schematic and PCB design](https://oshwlab.com/timax_/klik)

# Additional notes
The license posted on this page applies only to single component component. Refer to [docs / article on my website](dancesWithMachines.github.io/klik) for individual components licensing.

# About
Klik 2022 by M.Kusiak (timax).