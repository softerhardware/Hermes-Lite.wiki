# Hermes Lite Superband Ver 1.2 Build Instructions

The boards are available from Oshpark under my callsign - https://oshpark.com/profiles/AC9HY

The BOM is on my github fork under the Softrock branch - https://github.com/AC9HY/Hermes-Lite/tree/Softrock/frontend/basic%20superband%20pa

The bom name is bom-superband v1.2.xls. The file named Band Configuration V1.2.xls contains the per band inductor winding instructions as well as the per band capacitor values. 

I tried to be consistent in numbering of the per band values assuming they will be grouped as 160,80/75; 60/40,30/20 and 17/15,12/10. This makes it easier to install on the board. However, there is no reason you cannot make a 30/20, 17/15, for instance, you will just have to translate the filter positions accordingly. 

## Place Top of Board SMT components

Place R2 - 270 ohm, R3,R13 - 4.99k ohm and R8 - 10k ohm resistors. 

Place D1 - Yellow LED. Orient the part such that the bar on silkscreen is on the same side as the green dots on the component. They are hard to see but they are really there! This LED will lite when Band pair 1 is selected.

Place D2 - Red LED using same orientation directions. This is the PTT LED.

Place D3 - Green LED using same orientation directions. This is the 12V power LED.

Place 1uf capacitors C17 and C28.

Place U1, the LD2951 regulator. Note orientation for pin 1 nearest the L10 writing on the silk screen. 

Place U2, the LTV827 Opto-isolator. Note that the small o on the silkscreen is pin 1. 

## Place Bottom of Board SMT components

Place 0.1uF capacitors C1,C2,C3,C4,C12,C15,C16,C19,C20,C26,C29,C30,C31. 

Place R1 - 270, R4 - 0, R5 - 6.8, R6 - 10k, R7 - 270, R9 - 4.99k, R11 - 0, R14 - 4.99k

Do not place R10 or R12. DNI denotes Do Not Install. These are placeholders for an attenuator if needed later. 

Place FB1, the ferite bead.

Place C7 - 47uf Tantalum, C22 - 10uF Tantalum with bar oriented to plus sign on silkscreen.

Place C21 - 4700pf capacitor.

Place C18 and C24 - 150pf capacitor. 

Place C23 - 270pf capacitor.

Place C5, C6, C8, C9, C10, C11, C13, C14 according to the selected bands per the chart in the Band Configuration spreadsheet. For stacked values, solder one of the capacitors first, then position the second one on top, and touch each side with the soldering iron, spreading the solder up to the second capacitor.

## Wind Transformers and Install

Wind T1 using a BN-61-2402 with 4 turns bifilar #32 wire. separate the primary from the secondary and use an ohm meter to determine primary from secondary. Place the primary in holes 1 and 2 and the secondary in holes 3 and 4. Hole one is the square one and hole 2 is clockwise from hole 1 looking from the top. Hole 2 is next to the BNC connector position. 

Wind T2 with 4 turns of #32 wire for the primary, and 6 turns bifilar for the secondaries. Separate them out in 3 pair groups, with primary as one, one of the secondaries in the middle and the other secondary on the other side. Place the transformer in the T2 position with the primary in hole 1 and 2. Hole 1 is the square hole and hole 2 is to the left (see picture below). Place the secondary pairs in corresponding next holes. See the Basic Frontend build instructions for more details. 

Wind T3 with 6 turns of #32 wire for the primary, and 4 turns bifilar for the secondaries. Separate them out in 3 pair groups, with primary as one pair, one of the secondaries in the middle pair and the other secondary on the other side. Place the transformer in the T3 position with the primary in hole 1 and 2, the secondaries in corresponding next holes. See the Basic Frontend build instructions for more details.  

## Place Top of Board Thru Hole Components

Install K1 and K2. Orient such that the bar on the relay is on the same side as the square hole. 

Install P2, P3 and P4. 



## Wind Toroids and Install

## Filter configuration in PowerSDR

Filters are selected using the J16 screen in PowerSDR. You have to place a 1 in the 5 column to turn on band 1.  Thus, here is the screen with all of the bands configured. 

<<< insert J16 image here. 

## Filter configuration in QtRadio
