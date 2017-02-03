**Organization of DAQ PC:**

The DAQ PC is: clravirmdaq01.in2p3.fr

In order to login use: login=daq and pwd=qad2016

Alternatively, you can use: login=root and passwd=Sertyhn2015

The software tests are in: /home/daq/Project/FirmwareTests

Datas are in: /datas

**Running DAQ**

Step 1 :

    cd /home/daq/Project/FirmwareTests/ServeurUdp/udpserver/build/
    bin/udpreceiver --addr 192.168.2.1:60000 --thread 12 --reuseport 1 --run run0078 --timepause 500 --nbevt 600000 --thrpause 1000000

Step 2 :

    cd /home/daq/Project/FirmwareTests/Dcs/QtDpgaDcs/build-QtDpgaDcs-Desktop_Qt_5_7_0_GCC_64bit-Debug
    ./QtDpgaDcs
     -> General -> Daq run
     -> Start

**Binary file format:**

There are 4115 16-bits words per frame or half-DRS. There are thus 8230 octets per frame.

    // Each line is a 16 bits word
    // Remarque, parfois, pour une raison inconnue, la trame contient 8 octets de plus. Bien faire gaffe a ca donc, et se recaller sur mots controle.
    // What is below corresponds to 1 frame (1 frame = 1/2 DRS). This structure is therefore repeated 6 times per ASM card

    0x1230 (16 bits)                            |
    no trame AMC (16 premiers bits)           |-> sent by AMC
    no trame AMC (16 derniers bits)           |

    // From now on, these words are sent by ASM
    bit parite (nombre pair de 1) |  FrontEnd id (numero carte asm)  | entete carte=0xfe (constante pour dire que c'est le debut de la trame de donnees)
    mode trigger
    Trigger
    ASM frame counter (mis par ASM)
        ''
	''
	''
    cafe
    deca
    counter 
    counter
    counter
    counter
    timestampAsm (en tout 64 bits)
    timestampAsm
    timestampAsm
    timestampAsm
    timestampTrigThorASM
    timestampTrigThorASM
    timestampTrigThorASM
    timestampTrigThorASM
    thorTT
    pattern (en tout 48 bits)
    pattern
    pattern
    Bobo
    ThorTrigTimeStamp
    ThorTrigTimeStamp
    ThorTrigTimeStamp
    CptTriggerThor
    CptTriggerThor
    CptTriggerASM
    CptTriggerASM    
    nb samples
    parity | channel (0 -> 23) | 0xfd (structure par canal) (4 fois)
      ....
      ....
    1022 samples  (4 fois) (note: the last 11 samples out of these 1022 should be considered junk)
      ....
      ...
    9876 (CRC)
    parity | Front end id (Carte ASM)    | 0xfb

![IMG_20161026_140837](/uploads/f831e7e60c496b6827d61e856222ad9c/IMG_20161026_140837.jpg)

**Miscellaneous informations:**

- IP AMC : 192.168.2.50
- Digitization time of one DRS = 50 microseconds (about 20 kHz) (sample digitization frequency is about 20 MHz, so digitization of all samples of one channel takes 1/20e6*1024 = 50 microseconds (note that all channels in one DRS are digitized in parallel, there are 8 ADCs in the chip, one per DRS channel))
- Transfer time of 1024 samples from ASM to AMC = 6.6 ns (about 150 MHz)
- Transfer time of one DRS (8 channels) at 3 Gb/s from ASM to AMC is roughly 50 microseconds
- Pedestals are taken from a clock running at 3.9 kHz