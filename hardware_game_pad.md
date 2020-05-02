The Virtual Boy has an 8-direction, 6-buton game pad that also supplies power to the system. It was manufactured with a battery pack that accepted 6 AA batteries, and an A/C Adapter was also manufactured and sold separately.

### 0x02000028 - Game Pad Input Control Register (R/W, with exceptions)
```
Bit 7   R/W   Game Pad Interrupt Disable
Bit 6   ---   Not used
Bit 5   R/W   Latch Game Pad Signal
Bit 4   R/W   Software Input Clock Signal
Bit 3   ---   Not used
Bit 2    W    Initiate Hardware Read
Bit 1    R    Hardware Input in Progress
Bit 0   R/W   Abort Hardware Read
```
Setting Game Pad Interrupt Disable to 1 will prevent Game Pad interrupt from being raised. It must also be set in the interrupt handler to acknowledge the interrupt. Game Pad interrupts have an exception code of `0xFE00` and branch CPU execution to address `0xFFFFFE00`.

The Latch Game Pad Signal primes the game pad for software input reads. This bit must be set to 1 before any input is read by software, and set to 0 during software or hardware input reads.

Software Input Clock Signal sends read signals to the game pad. The bits actually sent to the game pad are the opposite of the bits written to this register:

```
0 - Sends a 1 to the game pad
1 - Sends a 0 to the game pad
```

To perform a software read, bits need to be sent to the game pad in the order of 0 followed by 1. This needs to occur 16 times: one for each bit in the Game Pad Input registers (for a total of 32 writes). The first bit sent to the game pad must be a 0, and must be sent after the Latch Game Pad signal. If the Game Pad Input registers are read before all 16 bits of input have been processed, the data will be junk and may not reflect the actual state of the game pad buttons.

Initiate Hardware Read will perform the latch and clock operations automatically by the hardware. A single input read will be performed. The rate at which the hardware reads game pad input is slower than can be done with a software read. However, if enabled, a Game Pad interrupt can be raised. If enabled, a Game Pad interrupt will be raised if any bit in the Game Pad Input registers is read as a 1, with the exception of the following:

```
• A button
• B button
• The "always 1" bit from the standard controller
```

If all other bits are 0, a Game Pad interrupt will not be raised. Setting Initiate Hardware Read to 0 has no effect; it is only used to initiate the hardware game pad input read process.

Hardware Input in Progress will be set to 1 while a hardware read is being performed, and 0 when no hardware game pad input read is in progress. If the Game Pad Input registers are read while this bit is set, the data will be junk and may not reflect the actual state of the game pad buttons.

Abort Hardware Read will abort any hardware game pad input reading currently in progress, and no interrupt will be raised. If Initiate Hardware Read is specified in the same write as Abort Hardware Read, no hardware game pad input read will occur.

### 0x02000010 - Game Pad Input Low (R)
```
Bit 7   Right D-Pad Right
Bit 6   Right D-Pad Up
Bit 5   L Button
Bit 4   R Button
Bit 3   B Button
Bit 2   A Button
Bit 1   Always 1
Bit 0   Low Battery
```

### 0x02000014 - Game Pad Input High (R)
```
Bit 7   Right D-Pad Down
Bit 6   Right D-Pad Left
Bit 5   Select Button
Bit 4   Start Button
Bit 3   Left D-Pad Up
Bit 2   Left D-Pad Down
Bit 1   Left D-Pad Left
Bit 0   Left D-Pad Right
```
The game pad will transmit input status to these two registers during a game pad input read. When a button is pressed (or the battery voltage is low), the corresponding bit will be 1. Otherwise, the bit will be 0.

Neither of these registers should be accessed before all 16 bits of input have been read from the game pad.