# XOR Gate in Verilog

## Overview

This project implements a 2-input XOR (Exclusive OR) gate using Verilog HDL and verifies its functionality using a testbench.

The output is HIGH only when the two inputs are different.

## Truth Table

| A | B | Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

## Files

- `xor_gate.v` – RTL design
- `tb_xor_gate.v` – Testbench

## How to Run

```bash
iverilog -o sim xor_gate.v tb_xor_gate.v
vvp sim
gtkwave xor_gate.vcd
```

## Tools Used

- Verilog HDL
- Icarus Verilog
- GTKWave
- VS Code
- Ubuntu (WSL)

## Simulation Waveform

![XOR Gate Waveform](images/xor_gate_waveform.png)

## Author

Agam Sharma