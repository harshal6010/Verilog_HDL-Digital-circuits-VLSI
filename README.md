#Verilog_HDL-Digital-circuits-VLSI
##Verilog designs, testbenches, RTL schematics, waveforms, and circuit reference sheets for basic combinational and sequential digital circuits.

## Overview

This repository brings together Verilog HDL implementations and testbenches for fundamental combinational and sequential digital logic circuits, organized into individual project folders for clean version control and simulation review. Each circuit folder is structured to hold the Verilog design source, testbench, RTL schematic, simulation waveform, and a single-page visual reference sheet containing the circuit logic diagram, truth table, Boolean expression, and a concise two-line working description.

## Included Modules -

#Combinational Circuits -
4:1 Multiplexer (`41Multiplexer_vlsi`): Selects one of four data inputs using two select lines via a gate-level sum-of-products expression.
Full Adder Using Two Half Adders (`FullAdd2HalfAdd_vlsi`): Cascaded half-adder stages with carry-out logic to sum three single-bit inputs.
4-Bit ALU (`4bALU_vlsi`): Multi-operation arithmetic and bitwise logic unit selected by a 3-bit control input, with a 5-bit output to preserve carry-out on addition.
Binary-to-Gray Converter (`BGconv_vlsi`): Bitwise XOR combinational network converting 4-bit binary codes into Gray code.


#Sequential Circuits -
JK & T Flip-Flops (`JKff_vlsi`): Clocked flip-flop models with asynchronous active-high reset covering hold, set, reset, and toggle behavior
3-Bit Asynchronous Counter (`3bAsyncCoun_vlsi`): Ripple counter stages triggered sequentially on falling edges to illustrate inter-stage propagation delay
3-Bit Synchronous Up Counter (`3bSynUPCoun_vlsi`): Clock-synchronous up counter incrementing from `000` to `111` on each rising clock edge
3-Bit Synchronous Down Counter (`3bSynDNCoun_vlsi`): Clock-synchronous down counter initialized to `111` on reset and decrementing down to `000`
Johnson Counter (`JohnRCounter_vlsi`): 4-bit twisted ring counter feeding inverted LSB back into the MSB across an 8-state cycle
Ring Counter (`RingCounter_vlsi`): 4-bit rotating shift counter seeded with `4'b0001` on reset to circulate a single logic high bit
4-Bit SISO Shift Register (`SISOsRegister_vlsi`):** Serial-in, serial-out shift register shifting data one bit per clock cycle from input to serial output





## Folder Structure

Each project resides in its own dedicated directory at the repository root (such as `41Multiplexer_vlsi`, `FullAdd2HalfAdd_vlsi`, `4bALU_vlsi`, `BGconv_vlsi`, `JKff_vlsi`, `3bAsyncCoun_vlsi`, `3bSynUPCoun_vlsi`, `3bSynDNCoun_vlsi`, `JohnRCounter_vlsi`, `RingCounter_vlsi`, and `SISOsRegister_vlsi`).
Inside each folder, keep the design file (`.v`), testbench file (`.v`), exported RTL schematic, simulation waveform image, and circuit summary sheet together so any module can be inspected or simulated standalone.

## Simulation & Verification

Tools: Designed for standard Verilog simulation and synthesis flows such as QuartusPrime & ModelSim Softwares.
