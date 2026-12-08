# Hardware V2.0

## Overview

If I was to make a Version 2.0 of my hardware, there are a few things that I would change based on what I learned from building and testing the PCB. The current design works and has the main things that were required, such as the PIC18F57Q43 Curiosity Nano Development Board, power circuit, UART connections, and the weight sensor. However, after working with the actual PCB, I noticed some things that could of been designed better and would make the board easier to use and troubleshoot.


## Power Supply Improvements

One thing I would improve for Version 2.0 is the power supply section. The current design has the voltage regulator, fuse, reverse polarity protection, bypass capacitors, and the LED that shows when the board has power. These components worked for the design, but the power section could still be improved.

One change I would make is adding more filtering capacitors around the voltage regulator. This could help keep the voltage more stable and help with electrical noise. I would also look at making some of the power traces wider, especially the traces that are carrying the main input power. This would give the current a better path through the board and could help prevent problems with the power.

## Test Points

Another thing I would change is the test points. I added test points to my original design, but after actually testing the PCB I realized how important it is to have test points in good locations. It can be difficult to measure a voltage or signal when the only place to measure it is directly from a small pin.

For Version 2.0, I would add and clearly label test points for the input voltage, regulated voltage, ground, UART TX, UART RX, and the weight sensor signal. I would also add test points for any other signals that could be important when trying to find a problem.

Having these test points would make troubleshooting the board alot easier because I could use a multimeter or oscilloscope without having to touch the probe directly to small pins on the components.

## PIC Curiosity Nano Connections

I would also improve the connections around the PIC18F57Q43 Curiosity Nano. One improvement would be making the labels for the pins easier to understand on the PCB. This is especially important for communication pins like UART TX and RX.

I would make sure TX and RX are clearly labeled so it is easier to know where the upstream and downstream connections need to go. This would help prevent accidentally connecting the communication lines wrong.

I would also keep some of the unused PIC pins connected to extra headers. Having extra pins available would make it easier to add something to the PCB later without having to completely redesign the board.

## Weight Sensor Subsystem

The weight sensor is another area that I would improve in Version 2.0. I would make the connections for the weight sensor more clear on both the schematic and PCB so it is easier to tell where everything needs to be connected.

I would also try to keep the weight sensor signal traces away from power traces and other signals that could cause electrical noise. Since the weight sensor is trying to detect changes in weight, noise in the signal could cause the readings to not be as accurate or stable.

If I was having problems with the readings, I would also look into adding more filtering to the weight sensor circuit. This could help make the signal more stable before it gets read by the PIC.

## PCB Layout

The PCB layout is probably another thing I would change if I made another version. The current layout works, but after putting everything together I think some of the components could be organized better.

For Version 2.0, I would try to group components together based on what they do. For example, the voltage regulator, fuse, power LED, and other power components could be placed closer together near the power input. The weight sensor components could also be placed closer to the weight sensor connector.

I would also improve the silkscreen labels on the PCB. I would clearly label the connectors, test points, power, ground, TX, RX, and other important connections. This would make it easier to understand the PCB without having to constantly look back at the schematic.

I would also give some components more space if possible. Having a little more room between certain components could make soldering and troubleshooting easier. I would also check that my footprints and my drill holes are correct.
