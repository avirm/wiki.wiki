This page describes how to run the new DAQ software. Instructions below correspond to version 00-00-01 of DAQ-CPU-VME.

**On CPU cards**

    cd /home/DAQ-CPU-VME/DAQ-CPU-VME-00-00-01/DAQexec
    source setup.sh
    ./acqui_flush inputs/input_12Cards.dat

**On PC**
    
    cd /home/lestand/Acquisition/ACQ-PC
    ./visualisation2 data_test/prefix

**Comments** 
- Only the software on the CPU card changed with respect to the previous version (the software on the PC is unchanged).
- The acqui_flush executable now takes as input a text file (rather than the threshold).
- This input text file contains values of important parameters (threshold and many others). Take a look at it to see its syntax and the meaning of the parameters.
- **Eventually, users should be able to run this software and adapt it to their needs only by changing the input file, not the source code. If you see that some configuration is missing in the input file, please don't go inside the code to change it but tell me (busato@in2p3.fr) what it is and I'll produce a new version of the software. The ultimate goal is really to be able to do everything from the input file.** 
