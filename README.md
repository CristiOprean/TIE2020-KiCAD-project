# AR Light Engine — Rigid-Flex PCB Design (TIE 2020)

A **6-layer rigid-flex PCB** for an augmented-reality goggle light engine, designed in **KiCad**. The board integrates a DLP light-engine subsystem: processor, PMIC, MEMS projector, RGB LEDs, and SPI flash onto a single rigid-flex substrate.

The project implements the **TIE 2020 (Online Edition)** contest subject, an electronic-module design challenge by TIE and Cisco. **It was completed as a semester project, not as a contest entry**.

## The Task

The contest provides a schematic and a set of requirements for an AR light engine, and asks the designer to produce the complete PCB and manufacturing package. The work is split into three parts: schematic and library creation, PCB technology definition and component placement, and PCB routing and completion.

The main challenge is that the unit must fit inside a curved goggle housing, so it has to be built as a **rigid-flex board** with four rigid zones (A, B, C, D) joined by flexible sections. On top of the mechanical constraints, the design has to meet controlled-impedance, length/skew, power-integrity, and thermal requirements around a fine-pitch processor and a MEMS projector.

### System blocks
- **DLPC2020** — main processor 
- **DLPA2020** — PMIC, supplying low voltages to the processor and high voltages (VOffset, VReset, VBias) to the projector
- **DMD2020** — MEMS optical projector on an AXT540124 connector
- **OSRAM RGB LEDs** — light sources
- **SPI Flash (W25Q32)** — storage

Interconnects: a BT656 parallel video bus, an SPI interface, and high-speed differential LVDS links between the processor and the projector.

## The Solution

The board was designed in KiCad following the contest requirements.

### Stack-up
A 6-copper-layer rigid-flex stack-up (FR4 core + prepreg in the rigid zones, polyimide/coverlay in the flex zones):

| Layer | Function |
|-------|----------|
| 1 | Component / Signal / Controlled impedance (top) |
| 2 | GND |
| 3 | Signal |
| 4 | GND |
| 5 | Signal / Controlled impedance |
| 6 | Power / Components (bottom) |

### Signal integrity
- 50 Ω single-ended routing for the BT656 video bus, SPI flash, and low-speed DMD command lines, within the specified max trace lengths, via counts, and skew.
- 100 Ω differential LVDS pairs (processor → projector) with matched length and skew.
- 43 Ω series resistors placed within 5 mm of the driver on the low-speed DMD lines.

### Power integrity
- Decoupling capacitor networks placed close to the processor and projector power pins.
- Short switching-node routing for the PMIC's three DC-DC converters, with widened coil traces.

### Thermal
- Thermal vias (300 µm hole / 600 µm pad) under the PMIC exposed pad, sized to keep the junction-to-PCB-bottom drop within the 22 °C limit for its 1.6 W dissipation.
- Copper inlays under each RGB LED with a local heatsink through a thermal-interface material, to handle 3.3 W per LED.

### Placement
Fixed-position parts (connectors X1/X2, DMD2020, laser diodes LD1–LD3) were placed at their given coordinates, with the processor and PMIC positioned to respect the high-speed length limits and keep LED and PMIC power lines short.

### Manufacturing outputs
Extended Gerbers, a drill file, a documentation layer marking the rigid/flex and copper-inlay areas, a pick-and-place file, a test-point coordinate list, and a BOM.

## Repository Structure

```
final_project      KiCad project (schematic + PCB layout)
symbol             Custom schematic symbols (TIE2020 library)
footprint          Custom footprints
GerberFiles        Fabrication Gerbers
DrillFiles         Drill files
Mechanical Data    Mechanical / outline reference data
PDFs               Gerber files in pdf format
```

## Tools

- **KiCad 9.0** — schematic capture and PCB layout
- Design rules and stack-up per the TIE 2020 contest specification (rigid-flex, controlled impedance, IPC-2152 for power-line sizing)

## Author

**Cristian Oprean**
*Based on the TIE 2020 – Online Edition contest subject (TIE & Cisco).*
