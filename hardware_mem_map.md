All hardware control registers are 8 bits wide and should be accessed by byte.

_Editor's Note: Is the hardware control memory range mirrored at all?_

## Hardware Control Memory Map
```0x02000000 - Link Control Register
0x02000004 - Auxiliary Link Register
0x02000008 - Link Transmit Data
0x0200000C - Link Receive Data
0x02000010 - Game Pad Input Low
0x02000014 - Game Pad Input High
0x02000018 - Timer Counter/Reload Low
0x0200001C - Timer Counter/Reload High
0x02000020 - Timer Control Register
0x02000024 - Wait Control Register
0x02000028 - Game Pad Input Control Register
```

Addresses from `0x02000000` through `0x02FFFFFF` other than the ones listed above do not have any behavior associated with them.