# Dual-Mode Secure-Boot StarCore (SBSC)

A 16-bit processor in Verilog that can run encrypted programs. It decrypts each instruction as it is fetched, so the program in memory stays unreadable, and it does this without using an extra clock cycle.

Built as a group project for EEE4120F (High Performance Embedded Systems) at the University of Cape Town, 2026. It extends StarCore-1, the baseline processor used in the course.

## The problem

Many embedded devices keep their program in a separate memory chip. Anyone with physical access can read that chip, then copy or change the program. Decrypting it in software is slow, because every instruction needs several more instructions to process it.

This project moves the decryption into the processor's instruction-fetch hardware instead.

## How it works

```mermaid
flowchart LR
    PC[Program counter] --> IM[Instruction memory]
    IM -->|raw instruction| MUX{Select}
    IM --> XOR[XOR with 0xA5A5] -->|decrypted| MUX
    SM[secure_mode register] --> MUX
    MUX --> CU[Control unit and datapath]
    CU -->|store to 0xFFF0| SM
```

- **Normal mode** (`secure_mode = 0`): instructions go straight through, so existing StarCore-1 programs still work.
- **Secure mode** (`secure_mode = 1`): each instruction is XORed with a fixed 16-bit key before it is decoded.
- **Switching modes:** a program changes mode by storing a value to address `0xFFF0`. This uses an ordinary store instruction, so the instruction set didn't have to change.

The XOR and the selector are combinational logic, meaning they have no clocked steps. The processor still completes one instruction per clock cycle in both modes.

## Results

We tested both modes with a plaintext and an encrypted version of the same program:

| Scenario | `secure_mode` | Program | Expected | Result |
| --- | :---: | --- | --- | --- |
| 1. Normal | 0 | Plaintext | Runs correctly | All tests pass |
| 2. Tamper | 0 | Encrypted | Doesn't run | Fails as intended |
| 3. Mismatch | 1 | Plaintext | Doesn't run | Fails as intended |
| 4. Secure | 1 | Encrypted | Runs correctly | All tests pass |

Scenario 4 finishes with the same register values as scenario 1, so the encrypted program behaves exactly like the original. In scenarios 2 and 3 the instructions are scrambled and all the registers stay at zero.

**Normal mode with a plaintext program**

![Waveform of a plaintext program in normal mode](docs/normal-mode-waveform.png)

**Secure mode with an encrypted program**

![Waveform of an encrypted program in secure mode](docs/secure-mode-waveform.png)

In secure mode, `raw_instruction` is the encrypted value from memory and `out_instruction` is what the processor runs. For example, `A1A5` becomes `0400`.

### Hardware cost

These are estimates for an Artix-7 FPGA. The design was simulated but not synthesised.

| Resource | Estimated extra cost |
| --- | --- |
| Lookup tables | 16 |
| Flip-flops | 1 |
| Block RAM | None |
| Maximum clock speed | 2 to 3% lower |

## Run it

You need [Icarus Verilog](https://steveicarus.github.io/iverilog/) and `make`. [GTKWave](https://gtkwave.sourceforge.net/) is optional, for viewing waveforms.

On Ubuntu or WSL:

```bash
sudo apt install iverilog make gtkwave
git clone https://github.com/Rtr5880/starcore-secure-boot.git
cd starcore-secure-boot
make all
```

| Command | What it does |
| --- | --- |
| `make all` | Runs every testbench |
| `make integration` | Runs a program on the full processor |
| `make alu`, `gpr`, `imem`, `dmem`, `aluctrl` or `ctrl` | Tests one module |
| `make waves` | Opens the last full-processor waveform |
| `make clean` | Deletes the build and waveform files |

### Try the other scenarios

Edit these two lines in `src/Parameter.v`:

```verilog
`define SECURE_MODE    1'b1               // 0 = normal, 1 = secure
`define RUN_PROG_FILE  `SECURE_PROG_FILE  // or `PROG_FILE for plaintext
```

Then rebuild:

```bash
make clean
make integration
```

## Processor design

StarCore-1 is a single-cycle processor with eight 16-bit registers and separate memories for instructions and data.

| Opcode | Instruction | Action |
| --- | --- | --- |
| `0000` | LD | Load from memory |
| `0001` | ST | Store to memory |
| `0010` | ADD | Add |
| `0011` | SUB | Subtract |
| `0100` | INV | Invert all bits |
| `0101` | SHL | Shift left |
| `0110` | SHR | Shift right |
| `0111` | AND | Bitwise AND |
| `1000` | OR | Bitwise OR |
| `1001` | SLT | Set to 1 if less than |
| `1011` | BEQ | Branch if equal |
| `1100` | BNE | Branch if not equal |
| `1101` | JMP | Jump |

## Testing

Each module has its own testbench, and one more tests the full processor. All 144 checks pass in normal mode.

| Testbench | Checks |
| --- | ---: |
| ALU | 27 |
| Register file | 13 |
| Instruction memory | 15 |
| Data memory | 26 |
| ALU control | 42 |
| Control unit | 15 |
| Full processor | 6 |

## Layout

```text
src/    Processor modules
tb/     Testbenches
test/   Plaintext and encrypted programs, and starting data
docs/   Waveform images
```

The security changes are in three files: `InstructionMemory.v` does the decryption, `Datapath.v` holds the mode register, and `Parameter.v` sets the starting mode and program.

## Limitations and next steps

- **The encryption is only a demonstration.** XOR with a fixed key is easy to break. A real device would need a stronger cipher and a different key for each chip.
- **Mode switching needs its own test.** The four scenarios set the mode at start-up, and none of the test programs switch it while running.
- **It hasn't been tested on hardware.** Running it on an FPGA would replace the cost estimates with real measurements.

## Team

Simphiwe Kubheka, Selaelo Setwaba and Mokhele Malepe.

Original group repository: [HPES_Project_2026](https://github.com/givenkhathidejnr-hue/HPES_Project_2026). The baseline StarCore-1 framework comes from the EEE4120F Practical 4 course material.
