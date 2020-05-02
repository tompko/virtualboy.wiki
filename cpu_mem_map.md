The CPU memory bus of the Virtual Boy is 27 bits wide and is divided into 8, 16 MB segments. The upper 5 bits are masked out and produce mirrors of the entire memory map according to the lower 27 bits.

## CPU Memory Map
```0x00000000-0x00FFFFFF   VIP Memory and Control Registers
0x01000000-0x01FFFFFF   VSU Control Registers
0x02000000-0x02FFFFFF   Hardware Control Registers
0x03000000-0x03FFFFFF   Not Used
0x04000000-0x04FFFFFF   Cartridge Expansion
0x05000000-0x05FFFFFF   System WRAM
0x06000000-0x06FFFFFF   Cartridge RAM
0x07000000-0x07FFFFFF   Cartridge ROM
0x08000000-0xFFFFFFFF   Mirroring of CPU Memory Map
```

## Cartridge Expansion

No commercial cartridges use this area. For all intents and purposes, it is a general-purpose address range that passes through the cartridge.

An interrupt exists that can be raised by the expansion area. Cartridge interrupts have an exception code of 0xFE20 and branch CPU execution to address 0xFFFFFE20.

## System WRAM

The Virtual Boy has 64 KB of system RAM mapped to 0x05000000-0x0500FFFF. This is the scratch memory for programs running on the CPU. The upper 8 bits are masked out to produce mirrors of the entire RAM space according to the lower 16 bits.

## Cartridge RAM and Cartridge ROM

Cartridges can contain RAM chips of their own, and always contain ROM chips. Cartridge RAM and ROM sizes must be some exponent of 2 bytes in size (but need not be the same size), up to 16 MB each. Any bits above the range of the chips are masked out and produce mirrors of the entire address space according to the lower bits.