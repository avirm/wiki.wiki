Output files produced by the DPGA are binary. They are structured as follows. All 32 bits words are interpreted as uint32.

    o Header:               32 bits -> History            // History word
                            32 bits -> RunNumber          // Run number
                            32 bits -> Freefield          // Free field
                            32 bits -> StartTime          // start of run time
                            32 bits -> StopTime           // end of run time
                            32 bits -> NoEvents           // number of events in the file
                            32 bits -> NoASMCards         // number of ASM cards (12)
                            32 bits -> NoSamples          // number of samples
                            32 bits -> DataToRead         // data read
                            32 bits -> TriggerEq          // trigger equation
                            32 bits -> TriggerDelay       // trigger delay
                            32 bits -> ChanUsedForTrigger // channels used for trigger
                            32 bits -> Threshold          // threshold above which fifo data are sent to socket and received on DAQ PC
                            32 bits -> LowHighThres       // low and high trigger thresholds
                            32 bits -> TrigSigShapingHigh // trigger signal shaping for high threshold
                            32 bits -> TrigSigShapingLow  // trigger signal shaping for low threshold
    o Frame 1:              32 bits -> ID
       - Block: * Header:   32 bits -> Evt
                            32 bits -> ID           // fifo id
                            32 bits -> OxCAFEDECA   // control word
                * Data:     32 bits -> 0x???0???     -|
                                .                     |
                                .                     |- 999 times
                                .                     |
                            32 bits -> 0x???0???     -|
                * SRout:    32 bits -> srout (hexa)
                * Counters: 32 bits -> counter 0     -|
                                .                     |
                                .                     |- 17 counters
                                .                     |
                            32 bits -> counter 16    -|
                * Trailer:  32 bits -> 0xBADCAFEi   // control word
    o Frame 2:              32 bits -> ID
       - Block: * Header:   32 bits -> Evt
                            32 bits -> ID           // fifo id
                            32 bits -> OxCAFEDECA   // control word
                * Data:     32 bits -> 0x???0???     -|
                                .                     |
                                .                     |- 999 times
                                .                     |
                            32 bits -> 0x???0???     -|
                * SRout:    32 bits -> srout (hexa)
                * Counters: 32 bits -> counter 0     -|
                                .                     |
                                .                     |- 17 counters
                                .                     |
                            32 bits -> counter 16    -|
                * Trailer:  32 bits -> 0xBADCAFEi   // control word
       .
       .
       .

The total size of the header is: 16*32 bits = 512 bits

The total size of a frame is: 1022*32 bits = 32704 bits

The total size of a full event (all 120 fifos): 120*32704 bits = 3924480 bits

The rate of full events acquired without source and trigger=leftVsright is about 20 Hz. This corresponds to a data rate of 3924480 * 20 = 78489600 bits/second =~ 80 Mbits/s