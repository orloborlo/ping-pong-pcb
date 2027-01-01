PING PONG  /  REV 2.3 ROUTED PCB AND SCHEMATIC  /  KiCad 10
Extract in a separate folder and open ping-pong-pcb.kicad_pro.
Keep the local libraries and library tables with the project.
The top view is a bare board preview. Two copper layers, top components only.
Retained USB access, edge connectors, antenna keepout and mounting locations.
Check generic J1/J4 right-angle header dimensions and orientation with the
actual plugs and verify the module pin mapping and USB clearance before build.
Review the prototype UART rework and firmware motor-current setting before use.

Board dimensions in mm
100 x 60 outline, 1.6 nominal thickness. Four 3.20 non-plated mounting holes.
Hole centres from upper left, X right, Y down
(4,4)   (96,4)   (96,56)   (5,43.5)

Geometry                         Design rule     Layout minimum
Copper gap, different nets       0.20            0.2286
Copper to board edge             0.50            0.5005
Hole to unrelated copper         0.25            0.2505
Hole edge to hole edge           0.25            0.6698
Through drill                    0.30            0.35 via, 0.80 component
Narrowest track                                  0.25

Layout gaps are KiCad DRC readings from tightened checks on a separate
copy with the existing filled copper. These are nominal CAD dimensions.
Via diameter 0.75, drill 0.35. No blind vias or microvias.
The attached DRC report uses project settings with zone refill and schematic
parity enabled. It lists disabled checks. No production tolerances assumed.

Power sheet
F1 feeds D6 (SMBJ15CA bidirectional TVS to GND) and Q1 drain. Q1 source
feeds Vdrive. IRF4905 tab is live on the fused input. Keep it isolated.
D7 clamps gate to source, cathode on source. R22 pulls gate to GND.
Place D6 near J10/F1 with a short ground return. Protection applies to the
12 V input only. USB power and external signal backfeed are unchanged.
C11 220 uF 25 V at U2 VM. C13 and C14 220 uF 10 V on pitch and yaw.
Fit all three, pin 1 positive. Confirm can diameter, height, lead pitch,
ESR and ripple rating. C12, C15 and C16 remain optional.

Root sheet
R13..R15 100 ohm series on left, right and bottom ESC signals respectively.
R18..R20 10 kohm to ground on the ESC side. R16/R17 100 ohm series on
pitch/yaw. Place series resistors close to U1. Connector pinouts unchanged.

ESP32 sheet
J11 pin 3 to R21 1 kohm then GPIO13. C17 4.7 nF from GPIO13 to ground.
Place C17 near U1. Assumes 3.3 V driven output. For open collector verify
pull-up and rise time. Measure the shortest valid pulse and noise at GPIO13.

Review before build
F1 rating remains unspecified. Select for measured inrush, operating loads,
wire and trace capacity and fault clearing. Verify surge clamp voltage against
all rail limits including C11, Q1 temperature and regulator behavior under load.
Values are design starting points. Hardware behavior has not been tested.
KiCad ERC passed with project settings. Cached LED and capacitor symbols
were refreshed. Checked 160 original and 29 added pins against intended changes.
