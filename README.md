# Dual-Mode Secure-Boot StarCore (SBSC)

A 16-bit single-cycle processor in Verilog that can run encrypted programs. It extends the baseline StarCore-1 with an XOR decryption stage in the instruction-fetch path, so encrypted instructions are decrypted before decoding without adding a clock cycle.

Built as a group project for EEE4120F (High Performance Embedded Systems) at the University of Cape Town, 2026.

## How it works

```
PC -> InstructionMemory -> [XOR 0xA5A5 -> mux] -> ControlUnit / Datapath
                                          ^
                                     secure_mode
```

- **Normal mode** (`secure_mode = 0`): instructions pass straight through.
- **Secure mode** (`secure_mode = 1`): each instruction is XORed with a fixed 16-bit key first.
- **Switching modes:** the datapath updates `secure_mode` when a store targets address `0xFFF0`.

![Waveform of an encrypted program running in secure mode](docs/secure-mode-waveform.png)

## Results

| Scenario | `secure_mode` | Program | Result |
| --- | :---: | --- | --- |
| 1. Normal | 0 | Plaintext | All tests pass |
| 2. Tamper | 0 | Encrypted | Fails, as intended |
| 3. Mismatch | 1 | Plaintext | Fails, as intended |
| 4. Secure | 1 | Encrypted | All tests pass, same final registers as scenario 1 |

## Run it

You need [Icarus Verilog](https://steveicarus.github.io/iverilog/) and `make`. GTKWave is optional, for viewing waveforms.

```bash
make all          # every testbench
make integration  # full processor only
make waves        # open the last waveform
```

To run another scenario, edit these two lines in `src/Parameter.v`, then run `make clean` and `make integration`:

```verilog
`define SECURE_MODE    1'b1               // 0 = normal, 1 = secure
`define RUN_PROG_FILE  `SECURE_PROG_FILE  // or `PROG_FILE for plaintext
```

## Layout

| Path | Contents |
| --- | --- |
| `src/` | Processor modules. Decryption is in `InstructionMemory.v`, the mode register in `Datapath.v` |
| `tb/` | A testbench for each module, plus the full processor |
| `test/` | Plaintext and encrypted programs, and initial data memory |

## Limitations

- XOR with a fixed key demonstrates the architecture. It is not secure encryption.
- The scenarios set the mode at start-up. No test program switches it at runtime.
- A store to `0xFFF0` also writes to data memory, because the write guard in `Datapath.v` (`real_mem_write`) is not connected to the memory.

## Team

Simphiwe Kubheka, Selaelo Setwaba and Mokhele Malepe.

Original group repository: [HPES_Project_2026](https://github.com/givenkhathidejnr-hue/HPES_Project_2026). The baseline StarCore-1 framework comes from the EEE4120F Practical 4 course material.
