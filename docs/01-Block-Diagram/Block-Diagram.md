---
title: Individual Block Diagram
tags:
- block-diagram
- weight-sensing
---
 
## Overview
This block diagram is for the weight sensing board for Team 102's Project Aurora. The board detects when a dose is lifted out of the cup using a 100 g load cell and detects when the doseage has been dispensed. It has a 100g load cell that reports status to the hub (Reminder & Alerts) board over an 8-pin ribbon cable.
 
* Power source: a 9 V barrel jack (Same Sky PJ-102AH) regulated down to 5 V by an L7805CV. The 5 V feeds the power input of the PIC18F57Q43 Curiosity Nano, which produces the 3.3 V logic supply.
* Sensor: an HT Sensor Technology TAL221 100 g load cell, read through an instrumentation amplifier built from a Microchip MCP6004 op-amp and an RC low-pass filter into the ADC on RA0.
* Other input: a tare / calibrate button on RB0.
* Team connections: one ribbon cable (J1 to the hub's J1) carrying five digital signals, one analog signal, ground and one spare pin. See the pin tables below.
 
## Block Diagram
 
![Weight sensing block diagram, Team 102 Project Aurora](BlockDiagramNataliaCastilloDiaz.drawio.png)
 
Arrows point toward the receiving block. The gray connector pin is spare. Click the image to enlarge it.
 
## Parts
 
| Block | Manufacturer | Part number | Supply |
|---|---|---|---|
| Barrel jack | Same Sky | PJ-102AH | 9 V |
| 5 V regulator | STMicroelectronics | L7805CV | 9 V in, 5 V out |
| 100 g load cell | HT Sensor Technology | TAL221 | 3.3 V |
| Instrumentation amplifier | Microchip | MCP6004 (quad op-amp) | 3.3 V |
| RC low-pass filter | Passive | R and C values to be chosen | n/a |
| Tare / calibrate button | To be chosen | To be chosen | n/a |
| Microcontroller board | Microchip | PIC18F57Q43 Curiosity Nano (DM164150) | 5 V in, 3.3 V logic |
 
## Power
 
| Supply | Regulated | Maximum current |
|---|---|---|
| 9 V | No | Set by the wall adapter |
| 5 V | Yes (L7805CV) | 1.5 A |
| 3.3 V | Yes (Curiosity Nano) | See the Curiosity Nano user guide |
 
## Sensor Signal Chain
 
| Connection | Type | Range | Pins |
|---|---|---|---|
| Load cell to instrumentation amplifier | Analog | 0 to 10 mV | 2 |
| Instrumentation amplifier to RC low-pass filter | Analog | 0 to 3.3 V | 1 |
| RC low-pass filter to ADC (RA0) | Analog | 0 to 3.3 V | 1 |
| Tare / calibrate button to RB0 | Digital | n/a | 1 |
 
## Microcontroller Pins
 
| Peripheral | Pin | Signal | Direction |
|---|---|---|---|
| ADC | RA0 | Filtered load cell signal | In |
| DI | RB0 | Tare / calibrate button | In |
| DI | RD0 | DOSE_READY | In |
| DO | RD1 | DOSE_REMOVED | Out |
| DO | RD2 | WEIGHT_FAULT | Out |
| DI | RD3 | TARE_REQ | In |
| DO | RB5 | HEARTBEAT_A | Out |
| DAC | RA2 | WEIGHT_LEVEL (0 to 3.3 V = 0 to 100 g) | Out |
 
## Ribbon Cable: Weight J1 to Hub J1
All board-to-board signals are 3.3 V logic and active HIGH. Pins 1 to 6 are digital (pin 3 is spare), pin 7 is ground, and pin 8 is analog.
 
| Pin | Signal | From | Weight board pin | Meaning |
|---|---|---|---|---|
| 1 | DOSE_READY | Hub | RD0 | Dose is due |
| 2 | DOSE_REMOVED | Weight | RD1 | Dose lifted out |
| 3 | Spare | n/a | n/a | Not used |
| 4 | TARE_REQ | Hub | RD3 | Re-zero scale |
| 5 | HEARTBEAT_A | Weight | RB5 | 1 Hz "alive" |
| 6 | WEIGHT_FAULT | Weight | RD2 | Bad reading |
| 7 | GND | n/a | GND | Ground |
| 8 | WEIGHT_LEVEL | Weight | RA2 | 0 to 3.3 V = 0 to 100 g |
