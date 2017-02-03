Address    | Description   | Relevant VmeMap member function     |  Value
|----------|:-------------:|:------------:|:------------:|
0x070      |  trigger equation type | **Write**   | 0: OR of 24 channels, 1: OR of 4 channels, 2: above cluster high threshold only (for setting threshold, change 0x130 of ASM)
0x074      |  analog trigger delay  | **Write**   | see Magali for def

The following must be checked with Magali

Address    | Description   | Relevant VmeMap member function     |  Value
|----------|:-------------:|:------------:|:------------:|
0x00C      |  firmware version  | **Read** (passive)
0x034      |  trigger inhibit    |  **Write**       | (u32)0x0: no trigger signal sent to ASMs, (u32)0xFFFFFFFF: desactivate inhibit (trigger signals sent to ASMs)  
0x02C      |  master reset (initializes all registers to their default values)     | **Read** (active)
0x0F0      |  init pll jitter     |  **Read** (active)
0x010      |  TO DO   |  **Read** (active) 
0x020      |  partial reset of memories (not counters)   |  **Read** (active) 
0x038      |  Magali doesn't remember (might be irrelevant)   |  **Write**     |  (u32) 0x2