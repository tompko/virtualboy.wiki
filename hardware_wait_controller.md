### 0x02000024 - Wait Control Register (R/W)
```
Bits 7-2   Not used
Bit  1     Cartridge Expansion Waits
Bit  0     Cartridge ROM Waits
```
Both bits of this register have the same configuration values:

```
• 0 - 2 waits
• 1 - 1 wait
```

The internal wait controller will generate bus waits for hardware components. Cartridge waits can be configured if high-speed cartridge hardware is available. Commercial games set Cartridge ROM Waits to 1 wait, and no commercial game uses the Cartridge Expansion addresses.