This page contains things we learned about the LAPD while exploring it and its data:

- The resistance of the "HV divider" board (down the amplifier) has number 4990 on it.

- Rise time (which was actually a fall time as pulses were negative when performing these measurements):
 
       When measured on an oscilloscope (the Lecroy with 1GHz bandwidth) with the "GANIL block", the pulse rise time is: 

       * about 4 ns (20% ->80%) on average on LEMO output of "HV divider" board (LEMO output provides signal directly out of the PMT, no processing/amplification is performed)

       * about 8 ns (20% ->80%) on average after amplifier located on "HV divider" board (here, the signal is measured at the output of the "HV divider" board on the differential connectors, BUT measurement is performed in single mode, that is only one of the two differential pin is read by the scope). The corresponding 10%->90% rise time is about 12 ns on average.

       This last measurement (8ns for 20% ->80% and 12 ns for 10%->90%) is to be compared to what is obtained after digitization in the ASM (i.e. in the binary files produced by the DAQ) which is:

       * about 9 ns for 20% ->80% on average
       * about 14 ns for 10%->90% on average

       Conclusion: the amplifier on the "HV divider" board is causing some bandwidth degradation (rise time increases from 4 ns to 8 ns due to this amplifier). The ASM is also maybe introducing a small bandwidth degradation, however it seems much smaller than the one from the amplifier on the HV divider board. 