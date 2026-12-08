---
title: Power Budget
---

## Overview
The power budget was created to estimate the total power, current of the subsystem, and verify that the selected power supply and voltage regulator can safely support the design. The power budget considers the electrical components used throughout the subsystem, including the PIC18F57Q43 Curiosity Nano, TAL221 load cell, AD623 instrumentation amplifier, and an indicator LED.

The requirements of each component were evaluated using information from their datasheets. These values were used to estimate the total current and power required by the subsystem during operation. Developing the power budget helped verify that the selected 9 V power supply and 5 V voltage regulator provide sufficient power. It also provides a reference that can be updated as the hardware design continues to develop.


![budget1](SS1){style width:"350" height:"300;"}

![budget2](SS2){style width:"350" height:"300;"}



## Conclusions
The estimated power requirements of the subsystem were compared with the capabilities of the selected power supply and voltage regulator. The results of the power budget show whether the available power is sufficient to operate the Curiosity Nano, load cell, instrumentation amplifier, LED, and supporting circuitry simultaneously.

The power budget also helped identify the amount of available capacity between the expected subsystem demand and the maximum capability of the power system. This is important because the design should not operate continuously at the maximum rating of the power supply or regulator. It helped confirm the suitability of the selected power architecture and provides a useful reference as the subsystem progresses from prototyping to the final PCB.

## How the Power Budget Was Used

**Method.** I listed every part that draws current from the 5 V rail, found its supply current in its datasheet (typical and maximum), and added them to get the total board current. Because the L7805CV is a linear regulator, the current drawn from the 9 V adapter is the 5 V load plus the regulator's own quiescent current (about 8 mA), so I calculated both the load and the adapter side. Power in watts is each current times its rail voltage.

| Load (5 V rail) | Typical current | Budgeted maximum |
|---|---|---|
| PIC18F57Q43 Curiosity Nano (MCU) | [15 mA] | [20 mA] |
| TAL221 load cell bridge (5 V excitation) | [5–14 mA, from the bridge resistance] | [14 mA] |
| MCP6004 (four op amps, about 0.1 mA each) | [0.4 mA] | [0.6 mA] |
| Debug LED D1 through R5 (1 kΩ) | [3 mA] | [3 mA] |
| Test-point resistor R3 (1 kΩ to TP2) | [5 mA] | [5 mA] |
| Tare button pull-up R4 (10 kΩ, when pressed) | [0.5 mA] | [0.5 mA] |
| **Total on the 5 V rail** | **[about 30–38 mA]** | **[about 43 mA]** |
| L7805CV quiescent current | [8 mA] | [8 mA] |
| **Total drawn from the 9 V adapter** | **[about 38–46 mA, 0.35–0.41 W]** | **[about 51 mA, 0.46 W]** |

**Regulator heat.** The L7805CV dissipates (9 V − 5 V) × load current plus 9 V × its quiescent current, which is about [0.22 W] at the maximum load. With a TO-220 thermal resistance of about 50 °C/W, that is a rise of about [11 °C], so no heatsink is needed.

**Conclusions.**
1. The board draws about [50 mA] at worst, which is under [4%] of the L7805CV's 1.5 A rating and under [7%] of the 800 mA WSU090-0800 adapter. That is far more than the required 25% margin.
2. The 500 mA fuse F1 is about ten times the maximum load, so it protects against faults without nuisance trips.
3. The largest loads are the Curiosity Nano and the load cell bridge. R3 wastes about 5 mA just for a test point, so I could raise it to 10 kΩ to save that current.
4. The budget shows the 9 V supply has plenty of headroom above the roughly 7 V the L7805CV needs, so the regulator stays in regulation under all expected conditions.
5. The estimates exclude the Nano's USB debugger, which is powered from the USB cable and not from this rail.

## Resouces

The power budget as a PDF download is available [*here*](PowerBudgetNatalia.xps), and a Microsoft Excel Sheet [*here*](PowerBudgetNatalia.xps).

