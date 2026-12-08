# Hack Assembly Programming — Nand2Tetris

Implementation of two Hack assembly programs for **Project 4: Machine Language Programming** in the Nand2Tetris curriculum. The project explores register-level arithmetic, conditional branching, loops and memory-mapped input/output on the 16-bit Hack computer.

## Programs

| File | Purpose |
| --- | --- |
| `Mult.asm` | Multiply two non-negative integers through repeated addition. |
| `Fill.asm` | Respond to keyboard input by filling or clearing screen memory. |

## Integer Multiplication — `Mult.asm`

The program initializes the result to zero, checks whether either operand is zero, and uses a decrementing counter to repeatedly add the second operand to the result. The final product remains in `R2` while execution stays in a termination loop.

| Register | Role |
| --- | --- |
| `R0` | First operand |
| `R1` | Second operand |
| `R2` | Product |
| `R3` | Loop counter |

Example inputs and expected outputs under the assignment's non-negative operand and product-below-32768 constraints:

| R0 | R1 | Expected R2 |
| ---: | ---: | ---: |
| 0 | 5 | 0 |
| 3 | 4 | 12 |
| 5 | 6 | 30 |
| 10 | 10 | 100 |

## Keyboard-Controlled Screen — `Fill.asm`

The program is designed to continuously monitor the keyboard register and traverse the screen's memory words using a counter. Its intended behavior is to blacken the screen when a key is pressed and clear it when no key is pressed.

| Memory reference | Address | Purpose |
| --- | ---: | --- |
| `SCREEN` | 16384 | Beginning of screen memory |
| Screen memory end | 24575 | Final screen word |
| `KBD` | 24576 | Keyboard input register |

The 512 × 256 pixel Hack display occupies 8192 consecutive 16-bit memory words. Writing `-1` sets all sixteen pixels in a word to black; writing `0` clears them.

The screen routine uses symbolic labels (`INIT`, `LOOP`, `BLACK`, `WHITE`), an index variable and conditional jumps to select the appropriate pixel value.

## Technical Concepts

- Hack A-instructions and C-instructions
- Register-based arithmetic and repeated addition
- Conditional and unconditional branching
- Loop counters and symbolic memory references
- Direct RAM access and memory-mapped I/O
- Keyboard polling and binary screen representation
- Hardware–software interaction

## Project Structure

```text
ASM-nand2tetris-Project/
├── Fill.asm
├── Mult.asm
├── Screenshot (540).png
├── Screenshot (559).png
└── README.md
```

## Execution Screenshots

![Project screenshot 540](Screenshot%20%28540%29.png)

![Project screenshot 559](Screenshot%20%28559%29.png)

## Running the Programs

1. Obtain the software tools from the [official Nand2Tetris website](https://www.nand2tetris.org/software).
2. Open the CPU Emulator and load `Mult.asm` or `Fill.asm` directly, or assemble the source into a `.hack` file first.
3. For multiplication, initialize `RAM[0]` and `RAM[1]`, run the program and inspect `RAM[2]`.
4. For screen filling, run the program and observe the display while pressing and releasing a key in the emulator's keyboard input area.

## Acknowledgments

Developed as part of the Nand2Tetris curriculum and *The Elements of Computing Systems* by Noam Nisan and Shimon Schocken. Original reference materials remain the property of their respective owners.

**Topics:** `nand2tetris`, `hack-assembly`, `assembly`, `computer-architecture`, `machine-language`, `low-level-programming`, `memory-mapped-io`, `registers`, `systems-programming`

## Author

**Saloni Nathani**

- [GitHub](https://github.com/saloni-1919)
- [LinkedIn](https://www.linkedin.com/in/saloninathani)
- [Portfolio](https://saloni-1919.github.io/saloni-portfolio/)
