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

## Wind Transformers and Install

## Place Top of Board Thru Hole Components

## Wind Toroids and Install

## Filter configuration in PowerSDR

Filters are selected using the J16 screen in PowerSDR. You have to place a 1 in the 5 column to turn on band 1.  Thus, here is the screen with all of the bands configured. 

<<< insert J16 image here. 

## Filter configuration in QtRadio
