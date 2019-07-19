# General Information

In all Old World PowerPC Mac ROMs, the first three megabytes are 68k code, while the last megabyte is PowerPC code. Code begins executing at 0xFFF00100 upon starting up the computer.

# Notable Hex Addresses

* 0x300080 - ConfigInfo Offset (0x30D000 usually, but it's 0x30C000 on older ROMs)

# Trivia

As a buffer between the 68k and PPC code portions, the letters "kc" are repeated until it reaches the PowerPC code section. This is referencing firmware/software engineer Kurt Clark.