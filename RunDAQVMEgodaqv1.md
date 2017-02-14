This page describes how to run the DPGA DAQ software. It corresponds to version 1.0 of godaq.

**Turning on LV/HV**
--------------------

**Method 1 (make sure the usb cable going from clravirmpc06 to V1718 is connected):**

    cd Acquisition/hv
    ./script_ht_on_12-lignes (leds sur cartes HT doivent devenir rouge)

**Method 2 (make sure HV laptop is connected to ethernet switch and V1718):**

  ***On HV laptop***

    cd /home/daq2/Project/Dcs
    build/bin/ht-caen --serveur 9760

  Coefficient files are here:

    /home/daq2/Project/Dcs/Coeff

  ***On clravirmpc06***

    cd /home/daq/Project/FirmwareTests/Dcs/QtDpgaDcs/build
    ./QtDpgaDcs 

  The HV orders are provided via this xml file:

    /home/daq/Project/FirmwareTests/Dcs/ConfigDcs/HvOrder.xml

**Method 3 (make sure HV laptop is connected to ethernet switch and V1718):**

    ssh daq2@192.168.100.9  (HV laptop)
    cd hv
    ./script_ht_on_12-lignes (leds sur cartes HT doivent devenir rouge)


**For production**
--------------------

   ***On CPU card***

    cd DPGA/DAQ-VME-dev/CPU
    source setup.sh
    ./acqui_flush inputs/input_12Cards.dat

   ***On PC***
    
    cd godaq/vX.Y
    ./godaq (./godaq -h for help) [ /!\ "./" devant godaq /!\ ]

**Run Advice 10/2016 ** 
./godaq -ref "" -ped  ~/godaq/vX.Y/calib/pedestals.csv -tdo ~/godaq/vX.Y/calib/timeDepOffsets.csv

**For development**
--------------------

   ***On CPU card***

    cd DPGA/DAQ-VME-dev/CPU
    source setup.sh
    ./acqui_flush inputs/input_12Cards.dat

   ***On PC***
    
    cd /home/lestand/gowork/src/gitlab.in2p3.fr/avirm/analysis-go/dpga/godaq
    mk install
    godaq (godaq -h for help)

**Run Advice 10/2016 ** 
godaq -test -ref "" -ampdistr -ped  ~/godaq/v2.4/calib/pedestals.csv -tdo ~/godaq/v2.4/calib/timeDepOffsets.csv

**12/2016**
godaq -ref -ped ~/godaq/v2.4/calib/pedestals.csv -tdo ~/godaq/v2.4/calib/timeDepOffsets.csv 


**Running DAQ on test bench laptop**
------------------------------------

Instructions are the same as above. 

Test bench laptop config should be:
  - ip = 192.168.100.10 (if not set, do ifconfig enp0s31f6 192.168.100.10 under a root session)

If you want to restore default laptop config, ip should be set to 134.158.126.36 on enp0s31f6


**Turn off DPGA**
-----------------
    
    sshCPU
    halt
    ssh -X lestand@clravirmpc06
    cd Acquisition/hv
    ./script_ht_off

Then wait that all leds on CPU card shining, then switch off everything.


**Options godaq ou ./godaq**
-----------------


| Name                 | Command  (-x )    | Description      |     Type   |By default|
| :-------------------:|:-----------------:|:----------:|:----------------:|:----------------:|
|  hdrType             | rw.HeaderCAL      |     |                  ||
| cpuprof            | cpuprof| Name of file for CPU profiling|String||
| noEvents       |n|    Number of events     |     Uint             |100000|
||||||
| outfileName | o | Name of the output file. | String | runXXX.bin (where XXX is the run number)|
|outfileName Development |test|Add "_test" of the name of output file | |if specified  runXXX_test.bin      
|ip|ip|IP address|  String |  192.168.100.11|
| port| p| Port number | String| 1024|
|monFreq| mf| Monitring frequency | Unit | 100|
| monLight |monlight |If set, the program performs a light monitoring, removing some plots |Bool | 
| evtFreq | ef| Event printing frequency |Unit|100 |  
| st |st |If set, server start time is used rather than client's one | Bool | false |   
|debug| d| If set, debugging informations are printed|Bool|false|
|webad|webad|server address:port |String|:5555|        
|bro|bro|If set, webbrowser is open (if not, it's up to the user to open it with the right address)|Bool|false|
|sleep|s|If set, sleep a bit between events| Bool | false|
|sigthres| sigthres |Value above which a pulse is considered to have signal | Uint | 800|   
|notree |     notree |  If set, no root tree is produced | Bool | false|
|test | test | If set, update runs_test.csv rather than the \"official\" runs.csv file and name by default the output binary file using the following scheme: runXXX_test.bin | Bool | |     
|refplots|ref| Name of the file containing reference plots. If empty, no reference plots are overlayed||os.Getenv("GOPATH")+"/src/gitlab.in2p3.fr/avirm/analysis-go/dpga/dqref/dq-run37020evtsPedReference.gob| 
|hvMonDegrad|hvmondeg |HV monitoring frequency degradation factor |Unit|100|
|comment|c| Comment to be put in runs csv file | String | None|
|distr|distr| Possible values: charge (default), ampl, energy |String | charge|      
|ped|ped|Name of the csv file containing pedestal constants. If not set, pedestal corrections are not applied.|String ||
|tdo| tdo| Name of the csv file containing time dependent offsets. If not set, time dependent offsets are not applied. Relevant only when ped!=\ | String | ""|        
|en|en |Name of the csv file containing energy calibration constants. If not set, energy calibration is not applied | String ||

**Parameters CPU card**
-----------------

| Name                 |  Description      |    Special |
| :-------------------:|:----------:|:----------------:|
|NoEvents value| if set to any positive integer, the program stops when the corresponding number of events has been reached  | if set to -1, the program __never__ stops  |
|Threshold value |  | 100: piedestal run  800: run with source
|TriggerEq value: | Select the trigger pulse acquisition |
|||

- NoEvents value


- Threshold value:
     * 100: piedestal run
     * 800: run with source
 
- TriggerEq value: 
     * 0x0: left vs right
     * 0x1: line vs line
     * 0x2: line vs 3 lines
     * 0x3: pulser
     * 0x4: -> n'existe plus
     * 0x5: line vs line avec coinc 1 coups horloge + latch (entre 4.16 ns et 8.32 ns)
     * 0x6: line vs line avec coinc 2 coups horloge + latch (entre 8.32 ns et 12.48 ns)
     * 0x7: line vs line avec coinc 3 coups horloge + latch (entre 12.48 ns et 16.64 ns)
     * 0x8: line vs line avec coinc 4 coups horloge + latch (entre 16.64 ns et 20.80 ns)
     * 0x9: line vs line avec coinc 5 coups horloge + latch (entre 20.80 ns et 24.96 ns)
     * 0xa: line vs line avec coinc 6 coups horloge + latch (entre 24.96 ns et 29.12 ns)
     * 0xb: line vs line avec coinc 7 coups horloge + latch (entre 29.12 ns et 33.28 ns)

- TriggerDelay value:
     * 0x0: no delay 
     * 0x1: 20 ns
     * 0x2: 40 ns
     * 0x3: 60 ns
     
- TrigSigShapingLowThres and TrigSigShapingHighThresvalue:
       Default values are 0x10003 and 0x00010 for the low and high thresholds respectively.
       The first 8 bits (03 and 10) correspond to the width
       The last 8 bits (10 and 00) correspond to the delay
       The width and delay decimal values are the number of periods of a 240 MHz clock 
       (e.g. a decimal value of 0 for the width corresponds to a width of 4.16 ns, a decimal 
       value of 1 to 8.32ns, a decimal value of 2 to 12.48 ns, a decimal value of 3 to 16.64 ns, etc.)

- ChannelsUsedForTrigger value: 1 bit per channel
   
   Examples:
     * 0x000001: channel 1 
     * 0xff: mezzanine 1
     * 0xffff: mezzanines 1 and 2 
     * 0xffffff: mezzanines 1, 2 and 3
    
   Note that it's possible to use channels for trigger that are not stored

 o DataToRead value: should be a 3-digits hexadecimal number (12 bits), 
                     each bit gives the value for a fifo
   
   |   |   | 19| 17| 15| 13| 11| 9 | 7 | 5 | 3 | 1 |
   |   |   | 18| 16| 14| 12| 10| 8 | 6 | 4 | 2 | 0 |
   -------------------------------------------------
   |bit|bit|bit|bit|bit|bit|bit|bit|bit|bit|bit|bit|
   ________________ _______________ ________________
           |               |               |
         digit3          digit2          digit1

   Examples : 
     * 0x001: only fifo 1 will be stored
     * 0x3FF: all fifos will be stored


###########################################################     

#+Header Old
#+Debug
+EvtFreq 100
+NoEvents -1
+Threshold 800
+NoASMCards 12
+NoSamples 1000
#+DataToRead 0x001
+DataToRead 0x3FF
+TriggerEq 0x1
+TriggerDelay 0x3
+ChannelsUsedForTrigger 0xffffff
# 15E corresponds to an ADC count of ~1600
#+LowHighThreshold 0x015E0020
# 1B1 corresponds to an ADC count of ~1100
+LowHighThreshold 0x01B10020
# 1D2 corresponds to an ADC count of ~900 
#+LowHighThreshold 0x01D20020

+TrigSigShapingHighThres 0x00010
+TrigSigShapingLowThres 0x10003

# Fifos
+FifoNoExtraWords 7

# Socket
+SocketIPserv 192.168.100.11
+SocketPort 1024

# Addresses
+BlondAddress 0x1F0000
+ASMAddresses 0x100000,0x110000,0x120000,0x130000,0x140000,0x150000,0x160000,0x170000,0x180000,0x190000,0x1A0000,0x1B0000

# Blt sizes
+BltSizeFifoU32 0x400
+BltSizeBoardU32 0x3000 
+BltSizeBoardU8 0xC000

# No max poll
+NoMaxPoll 4








