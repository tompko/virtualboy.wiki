Cartridges on Virtual Boy contain memory circuits for both ROM and WRAM, which get mapped directly onto the system bus. The ROM data contains information pertinent to running the program as well as some additional information about the game provided by Nintendo.

## Cartridge Memory

The CPU address space allows for up to 16 MB of both ROM and RAM on the cartridge, for a maximum total of 32 MB of memory. Additionally, address space is allocated for another 16 MB of cartridge expansion memory, though it was never used in any commercial game.

ROM images must be at the very least no fewer than 1024 bytes in size, and the number of bytes must be an integral power of 2. The implication is that in the binary representation of the number of bytes in the image, only one bit will be set and the rest will be zero. The addresses in the ROM memory range are masked with (rom_size - 1), effectively mirroring/duplicating the contents of ROM across the entire 16 MB memory range. The same occurs for cartridge RAM.

Editor's Note: There is no information in the ROM image describing the capacity of the RAM chip, though it is assumed the mirroring works the same way. Emulators should support however much RAM games attempt to access, at least until a de facto ROM file format standard with a header can be drafted up.

RAM on Virtual Boy cartridges (if present) may be battery backed (SRAM).

## ROM Format

Virtual Boy ROM images are directly used by the CPU as per the V810 family specification. After all ROM mirroring and system address masking occurs, the effective ROM data starting at address 0xFFFFFDE0 contains significant information. In other words, the significant data inside a ROM file is located at (rom_size - 544).

### Virtual Boy ROM Header
```  0xFFFFFDE0-0xFFFFFDF3   Game Title, Shift-JIS
  0xFFFFFDF4-0xFFFFFDF8   (Reserved, zero)
  0xFFFFFDF9-0xFFFFFDFA   Maker code, ASCII
  0xFFFFFDFB-0xFFFFFDFE   Game code, ASCII
  0xFFFFFDFF              Game version, 1.<value>
```

### V810 Family Exception/Interrupt Handlers
```  0xFFFFFE00-0xFFFFFE0F   Program code of Game Pad interrupt handler
  0xFFFFFE10-0xFFFFFE1F   Program code of Timer Zero interrupt handler
  0xFFFFFE20-0xFFFFFE2F   Program code of Cartridge interrupt handler
  0xFFFFFE30-0xFFFFFE3F   Program code of Link interrupt handler
  0xFFFFFE40-0xFFFFFE4F   Program code of VIP interrupt handler
  0xFFFFFE50-0xFFFFFF5F   (Not used)
  0xFFFFFF60-0xFFFFFF7F   Program code of floating-point exception handler
  0xFFFFFF80-0xFFFFFF8F   Program code of zero division exception handler
  0xFFFFFF90-0xFFFFFF9F   Program code of invalid opcode exception handler
  0xFFFFFFA0-0xFFFFFFAF   Program code of handler for lower 16 TRAP vectors
  0xFFFFFFB0-0xFFFFFFBF   Program code of handler for upper 16 TRAP vectors
  0xFFFFFFC0-0xFFFFFFCF   Program code of address trap handler
  0xFFFFFFD0-0xFFFFFFEF   Program code of duplexed exception/MNI handler
  0xFFFFFFF0-0xFFFFFFFF   Program code of reset interrupt handler
```

For more information on the exception and interrupt handlers, refer to the CPU Exceptions & Interrupts section.

As the CPU's program counter is initialized to 0xFFFFFFF0 on system reset, the entry point in a Virtual Boy ROM file is effectively the sixteenth-to-last byte in the file.