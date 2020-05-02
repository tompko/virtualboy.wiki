The initial state of the Virtual Boy system upon system reset/power-on is as follows.

## Memory

All memory in the Virtual Boy, including WRAM, VIP memory and VSU memory, are undefined at system startup. The values in memory contain junk, and programs should not expect them to contain any particular value.

## CPU Registers

The CPU registers are initialized to the following values:
```r1-r31  Undefined
PC      0xFFFFFFF0
PSW     0x00008000
EIPC    Undefined
EIPSW   Undefined
FEPC    Undefined
FEPSW   Undefined
ECR     0x0000FFF0
```
When PSW is initialized, the NP flag is set. This must be reset manually using the LDSR instruction. Otherwise, any exceptions or interrupts that occur will result in an immediate deadlock.

The exception code and initial address in PC point to the Reset interrupt handler. Do not use the RETI instruction to return from the Reset interrupt.

## VIP

The states of the VIP control registers and their associated functionality on system reset are as follows. Any bits marked as "not used" are treated as 0 in this list:
```0x0005F800 - Interrupt Pending       Undefined
0x0005F802 - Interrupt Enable        0x0000
0x0005F820 - Display Status          See below
0x0005F824 - LED Brightness 1        Undefined
0x0005F826 - LED Brightness 2        Undefined
0x0005F828 - LED Brightness 3        Undefined
0x0005F82A - LED Brightness Idle     Undefined
0x0005F82E - Frame Repeat            Undefined
0x0005F840 - Drawing Status          See below
0x0005F848 - OBJ Group 0 Pointer     Undefined
0x0005F84A - OBJ Group 1 Pointer     Undefined
0x0005F84C - OBJ Group 2 Pointer     Undefined
0x0005F84E - OBJ Group 3 Pointer     Undefined
0x0005F860 - BG Palette 0            Undefined
0x0005F862 - BG Palette 1            Undefined
0x0005F864 - BG Palette 2            Undefined
0x0005F866 - BG Palette 3            Undefined
0x0005F868 - OBJ Palette 0           Undefined
0x0005F86A - OBJ Palette 1           Undefined
0x0005F86C - OBJ Palette 2           Undefined
0x0005F86E - OBJ Palette 3           Undefined
0x0005F870 - Clear Color             Undefined
```
Some bits in Display Status are undefined on system reset. The guaranteed values are as follows:
```0 - Display Sync Signals Enabled
0 - VIP Memory is Refreshing
0 - Display Procedure Beginning
Some bits in Drawing Status are undefined as well. The guaranteed values are as follows:
0 - Drawing is Enabled
```

## VSU

Editor's Note: Is any aspect of the VSU initialized? The sound channels all appear to be stopped, but the Nintendo boilerplate assembly sets Sound Disable before initializing static memory.

## Hardware Control Registers

The states of the Hardware Control Registers and their associated functionality on system reset are as follows. Any bits marked as "not used" are treated as 0 in this list:
```0x02000000 - Link Control Register             0x03
0x02000004 - Auxiliary Link Register           0x9F
0x02000008 - Link Transmit Data                0x00
0x0200000C - Link Receive Data                 0x00
0x02000010 - Game Pad Input Low                0x00
0x02000014 - Game Pad Input High               0x00
0x02000018 - Timer Counter/Reload Low          See below
0x0200001C - Timer Counter/Reload High         See below
0x02000020 - Timer Control Register            0x04
0x02000024 - Wait Control Register             0x00
0x02000028 - Game Pad Input Control Register   0x04
```
The initial count value of the timer is `0xFFFF`, but its initial reload value is `0x0000`.