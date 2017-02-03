- __Instructions to run the DPGA + DAQ software and options__ 
  - [:ghost: **Current version**](RunDAQVMEgodaqv1). 
  - [Older version](RunDAQVMENewMethod). 
  - [Even older version](RunDAQSoftwareOldMethod)

- __Documentation & technical information__ 

 - ASM and BLOND registers are described here:

     - [ASM registers](ASMRegisters)
     - [BLOND registers](BLONDRegisters)

 - DPGA file format:  [:ghost: __new__](DPGAFileFormatCAL2), [old](DPGAFileFormatCAL), [really old](DPGAFileFormat)

- __Treatment of trigger signals__ 

  - ___Default firmware___ :

       - 1. For each channel, a trigger signal is produced if the analog amplitude is above the low threshold and below the high threshold of the comparator (a pulse passes the trigger if the following equation is satisfied: above low thres && !above high thres).

       - 2. In order to allow the above equation to be computed, the low threshold signal is delayed.

       - 3. For each channel, the trigger signal is given by the low threshold analog signal latched by a 240 MHz (4.16 ns) clock. Each trigger signal is exactly 20 ns wide.

       - 4. The above clock is proper to each ASM card. The 12 clocks (one for each ASM) are not synchronized. 

       - 5. The latched trigger signal then leaves the ASM cards towards the Thor card. 

       - 6. In the Thor card, the latched trigger signal coming from all ASM cards are latched again by an other 240 MHz clock and their widths are set to 20 ns by default (this can be changed using the "TriggerEq" register). 

       - 7. The coincidence AND is finally performed using as input the 20 ns doubly latched trigger signal inside the Thor card. 

 - ___Updated firmware from Magali, only in cache for the moment___ : 
 
      - 1, 2, 3, 4 and 5 are exactly the same as above.
      -  6. In the Thor card, the latched trigger signal coming from all ASM cards are made wider thanks to another 240 MHz clock to a width equal to 16*4.16 ns + max 4.16 ns (jitter) = 65.56 ns + max 4.16 ns. The rising edge of the resulting logical pulse is synchronized with the original logical pulse coming from the ASM.
      - 7. This big pulse is then duplicated and delay by n*4.16 ns where n is an integer going from 1 to 7 and the two big pulses are subtracted. This way, pulses of width n*4.16 ns + max 4.16 ns are produced.
      - 8. Pulses arising from the subtraction performed in step 7 are then put into the coincidence AND equation
