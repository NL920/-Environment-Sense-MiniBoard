# Environment-Sense-MiniBoard

![Environment-Sense-MiniBoard 3D view](pcb1.JPG)

A small BME280 environmental sensor breakout board designed in KiCad.

The board is designed to make it easy to connect a BME280 sensor to a microcontroller using the I²C communication interface.

## Project Overview

Environment-Sense-MiniBoard is a compact PCB project featuring:

- Bosch BME280 environmental sensor
- I²C communication interface
- 3.3V power supply
- On-board I²C pull-up resistors
- Power supply decoupling capacitors
- Two-layer PCB design with GND copper zones

The project was created as a learning exercise in electronic schematic design and PCB layout using KiCad.

![Environment-Sense-MiniBoard 3D view](pcb2.JPG)

## Features

- BME280 temperature, humidity and pressure sensor
- I²C communication
- Selectable I²C address configuration
- 4-pin external connector
- 4.7kΩ I²C pull-up resistors
- 100nF decoupling capacitors
- GND copper zones on both PCB layers

## Pinout

The board uses a 4-pin connector (J1).

| Pin | Signal | Description |
|---|---|---|
| 1 | 3V3 | 3.3V power supply |
| 2 | GND | Ground |
| 3 | SDA | I²C data |
| 4 | SCL | I²C clock |

**Important:** The board is designed for a 3.3V logic system.

## Main Components

| Reference | Component | Value / Description |
|---|---|---|
| U1 | BME280 | Environmental sensor |
| R1 | Resistor | 4.7kΩ |
| R2 | Resistor | 4.7kΩ |
| C1 | Capacitor | 100nF |
| C2 | Capacitor | 100nF |
| J1 | Connector | 1x04, 2.54mm |

## I²C Configuration

The BME280 is configured for I²C communication.

- CSB is connected to 3.3V.
- SDO is connected to GND.
- The resulting I²C address is **0x76**.

SDA and SCL have on-board 4.7kΩ pull-up resistors.

Depending on the microcontroller board and I²C bus configuration, additional pull-ups may not be necessary.

## PCB Design

The PCB was designed in KiCad as a two-layer board.

- Front copper layer: F.Cu
- Back copper layer: B.Cu
- Front ground zone: GND_Front
- Back ground zone: GND_Back
- Board outline: 25 × 25 mm (planned dimensions)

Both copper zones are assigned to the GND net.

## Project Status

**Design stage: PCB layout completed — prototype not yet manufactured or physically tested.**

The current KiCad Design Rules Checker reports:

- 0 violations
- 0 unconnected items
- 0 warnings

These results indicate that the current PCB passes the configured KiCad design checks. They do not replace a final manufacturing review or physical testing.

## Repository Contents

The repository is intended to contain:

- `Environment-Sense-MiniBoard.kicad_pro` — KiCad project file
- `Environment-Sense-MiniBoard.kicad_sch` — schematic
- `Environment-Sense-MiniBoard.kicad_pcb` — PCB layout
- `README.md` — project documentation

Additional screenshots and manufacturing files may be added later.

## Tools

- [KiCad](https://www.kicad.org/) — electronic design automation software

## License

License to be determined.

---

Created as a personal electronics and PCB design learning project.
