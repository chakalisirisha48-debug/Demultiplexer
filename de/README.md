# 1-to-4 Demultiplexer Design Using Verilog HDL

## Overview

This project implements a 1-to-4 Demultiplexer using Verilog HDL.
A Demultiplexer (DEMUX) is a combinational circuit that transfers
a single input signal to one of multiple output lines based on the
selection inputs.

## Objective

To design and verify a 1-to-4 Demultiplexer using Verilog HDL and
validate its functionality through simulation.

## Features

- 1 input line
- 4 output lines
- 2 select lines
- Combinational logic implementation
- Verilog HDL coding
- Testbench verification
- Simulation waveform analysis

## Working Principle

A 1-to-4 Demultiplexer has:

Input:
- Data input (D)

Select lines:
- S1
- S0

Outputs:
- Y0
- Y1
- Y2
- Y3

The input data is routed to one selected output depending on the
select line combination.

### Truth Table

| S1 | S0 | Output |
|----|----|--------|
| 0  | 0  | Y0 = D |
| 0  | 1  | Y1 = D |
| 1  | 0  | Y2 = D |
| 1  | 1  | Y3 = D |

All other outputs remain 0.

## Tools Used

- Verilog HDL
- Icarus Verilog
- GTKWave
- ModelSim/QuestaSim (optional)

## Project Structure
