# Data Representation

TryHackMe, Pre Security > Software Basics

## Situation

This room covers how computers store numbers and colors.

## Task

Learn decimal, binary, hex and octal, and how RGB color is represented in bits and hex.

## Action

- Colors are built from red, green and blue. With two states each (on/off) there are 2×2×2 = 8 base colors, each a 3-bit code (111 = white, 000 = black, 100 = red).
- With 256 levels (1 byte) per channel there are 16,777,216 colors, the standard 24-bit color space.
- Every 4 bits is one hex digit (0-F), so a 24-bit color is 6 hex digits instead of 24 binary digits.
- Applied decimal positional notation (powers of 10) to binary (powers of 2), converting numbers by hand (1001 = 9, 1111 = 15).
- Extended it to hex (powers of 16) and octal (powers of 8, less common today).

## Result

I understand why hex is the natural shorthand for binary data. This comes up constantly in security work: memory dumps, network captures and encoding.
