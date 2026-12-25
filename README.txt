Ping-pong controller | Revision 2 schematic
Extract the entire folder and open ping-pong-pcb.kicad_pro in KiCad 10.
This is a schematic-only revision. The old PCB has different UART routing and is excluded.

J6, J7 and J9 removed. Unused pins marked NC. R4 stays on CLK.
J4 pitch and J5 yaw use horizontal 2.54 mm headers. Pin order remains GND, servo supply, signal.
J11 IR uses a horizontal 2.54 mm header. Pins 1 GND, 2 +3.3 V, 3 GPIO13.
Verify sensor supply, signal level, output bias and cable order before layout.
J8 stepper uses a provisional side-entry JST XH S4B-XH-A, 2.50 mm.
Pins 1 A2, 2 A1, 3 B1, 4 B2. Confirm mating plug and current rating.
J1-J3 ESC connectors remain vertical. Power and UART circuits are unchanged.
UART uses GPIO5 TX via R1 and GPIO17 RX. Verify the prototype jumper before routing.
The local Modules libraries preserve the custom module pad patterns from the original board.
U1 is labelled for the Freenove 40-pin module. J2-1 models the onboard 3.3 V source.
J2-16 and J2-17 are passive contacts on that rail. Verify module orientation before assembly.

KiCad 10.0.8 ERC found zero errors and 14 existing Device library differences.
The netlist comparison verified connectivity between all 145 retained pins.
This revision does not validate regulator thermal performance, fuse fit or motor current.
