# RISC-V Processor Design in Logisim

## Overview

This project explores the design and implementation of a RISC-V processor using Logisim Evolution. The project progresses from a multi-cycle processor architecture to a pipelined design and finally integrates a dynamic branch prediction subsystem for improved performance.

## Features

### Multi-Cycle RISC-V Processor

* 4-stage multi-cycle processor implementation
* Instruction Fetch (IF)
* Instruction Decode (ID)
* Execute (EX)
* Memory and Writeback support
* Complete control-path implementation

### Pipelined Processor

* Two-stage pipelined architecture
* Overlapping instruction execution
* Hazard handling mechanisms
* Forwarding support for improved throughput

### Dynamic Branch Predictor

* 64-entry Branch History Table (BHT)
* 2-bit saturating counters
* Branch prediction and update logic
* Branch misprediction recovery
* Performance monitoring support

## Repository Structure

```text
.
├── circuits/
│   ├── Multi_Cycle_Processor.circ
│   ├── Pipelined_Riscv_Processor.circ
│   └── Branch_Prediction.circ
│
└── README.md
```

## Requirements

To run and inspect the processor designs, install:

* Logisim Evolution

The circuit files included in this repository use the `.circ` format and can be opened directly using Logisim Evolution.

## Running the Project

1. Install Logisim Evolution.
2. Clone this repository:

```bash
git clone https://github.com/YatharthShah2006/riscv-processor.git
```

3. Open any of the `.circ` files from the `circuits/` directory using Logisim Evolution.
4. Simulate and test the processor designs using the built-in simulation tools.

## Files

| File                               | Description                         |
| ---------------------------------- | ----------------------------------- |
| Multi_Cycle_Processor.circ         | Multi-cycle RISC-V processor        |
| Pipelined_Riscv_Processor.circ     | Pipelined RISC-V processor          |
| Branch_Prediction.circ             | Dynamic branch prediction subsystem |

## Concepts Implemented

* RISC-V Processor Design
* Multi-Cycle Architecture
* Instruction Pipelining
* Hazard Detection
* Forwarding
* Branch Prediction
* Computer Architecture
* Digital Logic Design

## Future Improvements

* Full 5-stage pipeline implementation
* Cache memory integration
* Advanced branch prediction techniques
* Performance benchmarking framework

## Author

Yatharth Shah