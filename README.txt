PING PONG   /   REV 2.2   /   12 V
Extract the entire folder separately and open ping-pong-pcb.kicad_pro in KiCad 10.
Keep Modules.pretty, Modules.kicad_sym and both library tables with the project.
PCB-top.png shows the bare board. See Rev2.2-Schematic.pdf and Parts.csv for assembly.
This is a routed prototype for review. No hardware or thermal testing has been performed.

MECHANICAL
100 x 60 mm, two copper layers, top-side assembly. Keep the antenna area clear.
M3 mounting holes, 3.2 mm NPTH. Centres in mm from top left, X right and Y down
(4,4)  (96,4)  (96,56)  (5,43.5). The lower left hole is offset for IR clearance.
Check actual module, USB cable, fastener, plug and connector clearances on a 1:1 print.

CABLE EDGE   /   TOP VIEW   /   USB TOWARD YOU
Left to right
J11   IR counter    3 signal GPIO13 | 2 3.3 V | 1 ground
U1    ESP32 USB
J1    ESC           Left GPIO23 | Right GPIO22 | Bottom GPIO21
J4    Servo         Pitch GPIO19 | Yaw GPIO18
J8    Stepper       A2 | A1 | B1 | B2     JST XH 2.50 mm
J10   Supply        1 positive 12 V | 2 ground    5 mm pitch

J1 combines the former J1/J2/J3. J4 combines J4/J5.
Both use generic 2.54 mm pitch right-angle headers with three rows.
Each column takes one plug. Ground is closest to the edge, signal farthest away.
J1 ground 1/4/7, unconnected 2/5/8, signal 3/6/9.
J4 ground 1/4, separate regulated outputs 2/5, signal 3/6.
Check the actual header drawings for 1 mm drill compatibility, row order, bend,
body depth and simultaneous plug fit before ordering. Verify cable polarity.

OPTIONAL FILTER CAPACITORS   /   LEAVE EMPTY BY DEFAULT
C11 fused 12 V, 8 mm diameter, 3.5 mm pitch.
C12 logic 5 V, C13 pitch, C14 yaw, C15 U5 input after D3, C16 3.3 V.
C12 through C16 use 6.3 mm diameter, 2.5 mm pitch. Pin 1 positive, pin 2 ground.
Select capacitance and voltage ratings for each rail before populating.

BEFORE BUILD AND POWER-UP
Select F1 rating and verify the 1812 fuse, copper and connector current capacities
against combined loads and startup current. Check LM350 and L7805 dissipation
at peak and sustained loads. No dedicated heat sink space has been reserved.
Verify TMC2209 orientation (EN upper right), UART wiring against the prototype
rework, and firmware GPIO mapping. Review the 2600 mA RMS firmware request
and 0.11 ohm sense resistor setting against the actual module and motor.
Firmware is unchanged and is outside this package.

CHECKS
Rev2.2-DRC.rpt includes schematic parity. Rev2.2-ERC.rpt records 20 existing
capacitor and LED symbol library warnings. See both reports for excluded checks.
