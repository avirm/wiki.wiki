Output files produced by the DPGA are binary. They are structured as follows. All 32 bits words are interpreted as uint32.

    o Header:               32 bits -> Size         // can be used to retrieve the number of samples 
                            32 bits -> NumFrame     // number of fifos (or frames, as there's a one to one correspondance between frames and fifos) per event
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