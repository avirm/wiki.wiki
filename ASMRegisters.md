Address    | Description   | Relevant VmeMap member function     |  Value
|----------|:-------------:|:------------:|:------------:|
0x1A4      |  number of samples   | **Write** (Read is passive)
0x00C      |  firmware version    | **Read** (passive) to know which version is used
0x02C      |  master reset (initializes all registers to their default values)        | **Read** (active)
0x124      |  channels to read     | **Write**  |  (u32)0x001 to read first 2 channels, (u32)0x3FF to read 20 channels   
0x0C4      |  offset value in FPGA for mezzanine 1     | **Write**  | (u32)0x220 (master reset gives this value as default)
0x0C8      |  offset value in FPGA for mezzanine 2     | **Write**  | (u32)0x220 (master reset gives this value as default)
0x0CC      |  offset value in FPGA for mezzanine 3     | **Write**  | (u32)0x220 (master reset gives this value as default)
0x0C0      |  offset values in DAC in the three mezzanines | **Read** (active) 
0x030      |  offset value in FPGA for channel 0 & 1 | **Write**  | (u32)0x2800280
0x034      |  offset value in FPGA for channel 2 & 3 | **Write**  | (u32)0x2800280
0x038      |  offset value in FPGA for channel 4 & 5 | **Write**  | (u32)0x2800280
0x03C      |  offset value in FPGA for channel 6 & 7 | **Write**  | (u32)0x2800280
0x040      |  offset value in FPGA for channel 8 & 9 | **Write**  | (u32)0x2800280
0x044      |  offset value in FPGA for channel 10 & 11 | **Write**  | (u32)0x2800280
0x048      |  offset value in FPGA for channel 12 & 13 | **Write**  | (u32)0x2800280
0x04C      |  offset value in FPGA for channel 14 & 15 | **Write**  | (u32)0x2800280
0x050      |  offset value in FPGA for channel 16 & 17 | **Write**  | (u32)0x2800280
0x054      |  offset value in FPGA for channel 18 & 19 | **Write**  | (u32)0x2800280
0x058      |  offset value in FPGA for channel 20 & 21 | **Write**  | (u32)0x2800280
0x05C      |  offset value in FPGA for channel 22 & 23 | **Write**  | (u32)0x2800280
0x0E0      |  offset values in DAC for channels 7...0 | **Read** (active)
0x0E4      |  offset values in DAC for channels 15...8 | **Read** (active)
0x0E8      |  offset values in DAC for channels 23...16 | **Read** (active)
0x060      |  threshold (low and high) in FPGA for channel 0    | **Write**   | (u32)0x015E0020 (15E is the low threshold and 020 the high threshold. These are DAC values in hexadecimal (e.g. 15E corresponds to a decimal value of 350). The correspondance between DAC and ADC values is given by: ADC = -6 * DAC + 3700, where ADC and DAC are both decimal values)
0x064      |  threshold (low and high) in FPGA for channel 1    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x068      |  threshold (low and high) in FPGA for channel 2    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x06C      |  threshold (low and high) in FPGA for channel 3    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description) 
0x070      |  threshold (low and high) in FPGA for channel 4    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x074      |  threshold (low and high) in FPGA for channel 5    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x078      |  threshold (low and high) in FPGA for channel 6    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x07C      |  threshold (low and high) in FPGA for channel 7    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x080      |  threshold (low and high) in FPGA for channel 8    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x084      |  threshold (low and high) in FPGA for channel 9    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x088      |  threshold (low and high) in FPGA for channel 10    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x08C      |  threshold (low and high) in FPGA for channel 11    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x090      |  threshold (low and high) in FPGA for channel 12    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x094      |  threshold (low and high) in FPGA for channel 13    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x098      |  threshold (low and high) in FPGA for channel 14    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x09C      |  threshold (low and high) in FPGA for channel 15    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x0A0      |  threshold (low and high) in FPGA for channel 16    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x0A4      |  threshold (low and high) in FPGA for channel 17    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x0A8      |  threshold (low and high) in FPGA for channel 18    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x0AC      |  threshold (low and high) in FPGA for channel 19    | **Write**   | (u32)0x015E0020 (see above, register 0x060, for description)
0x0B0      |  threshold (low and high) in FPGA for channel 20    | **Write**   | (u32)0x01590080 (see above, register 0x060, for description)
0x0B4      |  threshold (low and high) in FPGA for channel 21    | **Write**   | (u32)0x01590080 (see above, register 0x060, for description)
0x0B8      |  threshold (low and high) in FPGA for channel 22    | **Write**   | (u32)0x01590080 (see above, register 0x060, for description)
0x0BC      |  threshold (low and high) in FPGA for channel 23    | **Write**   | (u32)0x01590080 (see above, register 0x060, for description)
0x0D0      |  threshold (low and high) in DAC for channels 7...0   | **Read** (active)   
0x0D4      |  threshold (low and high) in DAC for channels 15...8  | **Read** (active)   
0x0D8      |  threshold (low and high) in DAC for channels 23...16 | **Read** (active)   
0x1B4      |  trigger signal shaping (high threshold)   |  **Write**  |  (u32)0x00010 (width: first 8 bits, delay: last 8 bits). The width and delay decimal values are the number of periods of a 240 MHz clock (e.g. a decimal value of 0 for the width corresponds to a width of 4.16 ns, a decimal value of 1 to 8.32ns, a decimal value of 2 to 12.48 ns, a decimal value of 3 to 16.64 ns, etc.)
0x1B8      |  trigger signal shaping (low threshold)    |  **Write**  |  (u32)0x10003 (width: first 8 bits, delay: last 8 bits). The width and delay decimal values are the number of periods of a 240 MHz clock (e.g. a decimal value of 0 for the width corresponds to a width of 4.16 ns, a decimal value of 1 to 8.32ns, a decimal value of 2 to 12.48 ns, a decimal value of 3 to 16.64 ns, etc.)
0x1BC      |  selection of channels used for trigger    |  **Write**  |  1 bit per channel. Examples: (u32)0xff -> mezzanine 1, (u32)0xffff -> mezzanine 1&2, (u32)0xffffff -> mezzanine 1&2&3
0x224      |  init DRS (must be followed by config DRS with 0x228)  |  **Read** (active) |
0x228      |  config DRS (must be done right after init DRS with 0x224)   |  **Read** (active) |
0x0F0      |  init PLL jitter (same as for BLOND)   |  **Read** (active) |
0x1D0      |  not relevant anymore | not relevant anymore
0x120      |  not relevant anymore | not relevant anymore
0x18c      |  don't know, ask Magali | **Read** (apparently passive) | fifo ok

