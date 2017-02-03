Address    | Description   | Relevant VmeMap member function     |  Value
|----------|:-------------:|:------------:|:------------:|
0x00C      |  firmware version  | **Read** (passive)
0x034      |  trigger inhibit    |  **Write**       | (u32)0x0: no trigger signal sent to ASMs, (u32)0xFFFFFFFF: desactivate inhibit (trigger signals sent to ASMs)  
0x02C      |  master reset (initializes all registers to their default values)     | **Read** (active)
0x0F0      |  init pll jitter     |  **Read** (active)
0x070      |  trigger equation type | **Write**   | 0x0: left/right, 0x1: line/line, 0x2: line/3lines , 0x3: pulser
0x074      |  analog trigger delay  | **Write**   | (u32) 0x1: 20 ns, (u32) 0x2: 40 ns, (u32) 0x3: 60 ns 
0x010      |  TO DO   |  **Read** (active)  | Manual signal ending busy (the signal is sent manually when DAQ (ReadBlt) is finished rather than automatically by the ASMs because each ASM sends its end-of-busy signal when the word 1007 is read while we're reading up to 1024, so the busy might be freed to early, before all fifos have been "depilees")
0x020      |  partial reset of memories (not counters)   |  **Read** (active) 
0x038      |  Magali doesn't remember (might be irrelevant)   |  **Write**     |  (u32) 0x2