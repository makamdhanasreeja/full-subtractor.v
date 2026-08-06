# Full Subtractor using Verilog

## Overview

A Full Subtractor is a combinational logic circuit that subtracts three input bits:

- A (Minuend)
- B (Subtrahend)
- Bin (Borrow Input)

It produces two outputs:

- Difference (Diff)
- Borrow Out (Bout)

## Truth Table

| A | B | Bin | Diff | Bout |
|---|---|-----|------|------|
|0|0|0|0|0|
|0|0|1|1|1|
|0|1|0|1|1|
|0|1|1|0|1|
|1|0|0|1|0|
|1|0|1|0|0|
|1|1|0|0|0|
|1|1|1|1|1|

## Boolean Expressions

Difference:
```
Diff = A ^ B ^ Bin
```

Borrow Out:
```
Bout = (~A & B) | (~A & Bin) | (B & Bin)
```

## Files

- `full_subtractor.v` → Verilog design
- `full_subtractor_tb.v` → Testbench
- `waveform.png` → Simulation waveform

## Simulation Tools

- Icarus Verilog
- GTKWave

### Compile

```bash
iverilog -o fs full_subtractor.v full_subtractor_tb.v
```

### Run

```bash
vvp fs
```

### Open Waveform

```bash
gtkwave full_subtractor.vcd
```

## Expected Output

All eight input combinations are tested and verified successfully.

## Author

Your Name
