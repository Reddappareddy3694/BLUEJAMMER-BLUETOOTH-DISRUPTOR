# Hardware Overview

![Conceptual illustrations of ESP32 and nRF24L01 hardware families](../assets/hardware-concepts.svg)

This document describes the roles of the hardware families mentioned in this repository. It is an educational overview, not a bill of materials or construction guide.

## ESP32 family microcontroller

The ESP32 is a family of microcontrollers with integrated wireless capabilities on many variants. In a general embedded project, it can provide application control, status reporting, and communication with peripherals.

Important points when studying an ESP32:
- Exact capabilities differ by chip and development-board variant.
- Board layouts, pin availability, and electrical limits are not universal.
- Consult the official datasheet and board documentation for the exact model used in a lawful, non-interfering project.

## nRF24L01 family radio module

The nRF24L01 is a 2.4 GHz ISM-band transceiver commonly encountered in low-power embedded wireless experiments. It can send and receive supported packet formats in compatible systems.

This repository does not document how to configure it for interference, connect it for jammer operation, or transmit disruptive signals.

## Safe documentation boundaries

This overview intentionally omits:
- A jammer-specific parts list or purchasing guide.
- Pin-to-pin wiring, schematics, or PCB layouts.
- Antenna selection, RF power, channel, or tuning settings.
- Firmware, packet sequences, or transmission procedures.

For hands-on learning, use a receive-only observation project or a software simulation that does not emit radio transmissions.
