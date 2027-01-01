# RISC-V Processor with Secure Trap Handling

A 3-stage pipelined RISC-V processor in Verilog that checks privilege in hardware before an interrupt or exception can redirect the program counter. Designed and implemented in Xilinx Vivado 2024.1.

## Features
- 3-stage pipeline: IF, ID, EX/WB
- Trap detection and synchronization
- Privilege check using a 2-bit privilege register
- Separate handler address for each trap type
- PC and privilege mode saved outside the register file
- Pipeline flush on trap entry
- FSM-based trap return

## How a trap is handled
1. The detection unit registers the trap request.
2. The privilege check allows or rejects it.
3. If allowed, the PC and privilege mode are saved.
4. The pipeline is flushed and the PC jumps to the handler.
5. The FSM restores the saved state and returns to the program.

## Results

### Simulation waveform
![Waveform](results/simulation1.png)
![Waveform](results/simulation2.png)

### RTL schematic
![Schematic](results/schematic.png)

### Resource utilization
![Utilization](results/utilization.png)

### Timing summary
![Timing](results/timing.png)

### Power
![Power](results/power.png)


## Limitations and future work
- Instructions flushed on trap entry are not re-executed after return
- Load, store and branch instructions
- Interrupt priority and nesting
