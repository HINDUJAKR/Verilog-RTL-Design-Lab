
# Verilog RTL Design Lab

![Verilog HDL](https://img.shields.io/badge/Verilog_HDL-C8E6C9?style=flat)
![VLSI](https://img.shields.io/badge/VLSI-C8E6C9?style=flat)
![RTL Design](https://img.shields.io/badge/RTL_Design-C8E6C9?style=flat)
![Digital Electronics](https://img.shields.io/badge/Digital_Electronics-C8E6C9?style=flat)
![Computer Arithmetic](https://img.shields.io/badge/Computer_Arithmetic-C8E6C9?style=flat)
![Functional Simulation](https://img.shields.io/badge/Functional_Simulation-C8E6C9?style=flat)
![Vivado](https://img.shields.io/badge/Xilinx_Vivado-C8E6C9?style=flat)

## Project Overview

A structured collection of digital logic circuits and 
Register Transfer Level (RTL) implementations developed 
using Verilog HDL.

This repository covers fundamental digital electronics, 
combinational logic, sequential logic, computer arithmetic, 
data processing and digital circuit architectures.

The concepts were refreshed and implemented during my 
VLSI summer internship at the National Institute of 
Technology, Tiruchirappalli.

## Repository Highlights

| Parameter | Details |
|---|---|
| Hardware Description Language | Verilog HDL |
| Verilog Source Files | 27 |
| Circuit Categories | 8 |
| Design Domains | Combinational and Sequential Logic |
| Arithmetic Architectures | Adders, Multipliers and ALU |
| EDA Tool | Xilinx Vivado |
| Simulation | Behavioural Simulation |

## Project Objectives

- Strengthen digital electronics and VLSI fundamentals.
- Develop practical Verilog RTL coding skills.
- Implement combinational and sequential circuits.
- Explore different adder and multiplier architectures.
- Understand digital data processing and storage.
- Develop functional simulation and debugging skills.
- Establish a foundation for Design Verification.

## Implemented Circuits

### 1. Basic Digital Logic

| Circuit | Description | Source Code |
|---|---|---|
| Basic Logic Gates | Fundamental Boolean logic operations | [View RTL](basic_gates.v) |

### 2. Multiplexers and Demultiplexers

| Circuit | Description | Source Code |
|---|---|---|
| 4:1 Multiplexer | Selects one of four inputs | [View RTL](mux_4to1.v) |
| 8:1 Multiplexer | Selects one of eight inputs | [View RTL](mux_8to1.v) |
| 8:1 MUX using 4:1 MUX | Hierarchical multiplexer implementation | [View RTL](8to1_mux_using4to1.v) |
| NAND-based Multiplexer | Multiplexer using NAND logic | [View RTL](mux_nand.v) |
| 1:4 Demultiplexer | Routes an input to a selected output | [View RTL](demux_1to4.v) |

### 3. Decoder Architectures

| Circuit | Description | Source Code |
|---|---|---|
| 3:8 Decoder | Three-input to eight-output decoding | [View RTL](3to8_decoder.v) |
| NAND-based Decoder | Decoder using NAND logic | [View RTL](decoder_nand.v) |
| 3:8 Decoder using 2:4 Decoders | Hierarchical decoder implementation | [View RTL](module%20decoder3to8_using2to4.v) |

### 4. Adder Architectures

| Circuit | Description | Source Code |
|---|---|---|
| Carry Lookahead Adder | Carry generation using propagate and generate logic | [View RTL](carry_lookahead.v) |
| Carry Save Adder | Multi-operand addition using separate sum and carry outputs | [View RTL](carry_save.v) |
| Carry Select Adder | Precomputes results for possible carry inputs | [View RTL](carry_select.v) |
| Carry Skip Adder | Uses carry bypass logic | [View RTL](carry_skip.v) |

### 5. Multiplier Architectures

| Circuit | Description | Source Code |
|---|---|---|
| Array Multiplier | Regular partial-product multiplication architecture | [View RTL](array_multiplier.v) |
| Dadda Multiplier | Partial-product reduction using Dadda architecture | [View RTL](dadda_multiplier.v) |
| Vedic Multiplier | Multiplication based on Vedic arithmetic | [View RTL](vedic_multiplier.v) |
| Wallace Tree Multiplier | Tree-based partial-product reduction | [View RTL](wallace_tree_multiplier.v) |

### 6. Counter Architectures

| Circuit | Description | Source Code |
|---|---|---|
| Up Counter | Incrementing count sequence | [View RTL](up_counter.v) |
| Down Counter | Decrementing count sequence | [View RTL](down_counter.v) |
| Mod-3 Counter | Modulo-3 counting operation | [View RTL](mod3_counter.v) |
| Random-N Counter | Custom counter implementation | [View RTL](random_n_counter.v) |

### 7. Registers and Shift Operations

| Circuit | Description | Source Code |
|---|---|---|
| PIPO Register | Parallel-in parallel-out register | [View RTL](pipo.v) |
| PISO Register | Parallel-in serial-out register | [View RTL](piso.v) |
| Left Shift | Left-shift data operation | [View RTL](shift_left.v) |
| Right Shift | Right-shift data operation | [View RTL](shift_right.v) |
| Rotate Right | Circular right-shift operation | [View RTL](rotate_right.v) |
| Universal Shift Register | Multiple register operation modes | [View RTL](universal_shift_register.v) |

### 8. Additional Digital Circuits

| Circuit | Description | Source Code |
|---|---|---|
| Single Operand ALU | Single-operand arithmetic and logical processing | [View RTL](single_operand_ALU.v) |
| PRBS Generator | Pseudo-random binary sequence generation | [View RTL](prbs_generator.v) |

## Technical Classification

```mermaid
flowchart TD
    A[Verilog RTL Design Lab] --> B[Combinational Logic]
    A --> C[Sequential Logic]
    A --> D[Computer Arithmetic]

    B --> E[Logic Gates]
    B --> F[Multiplexers and Demultiplexers]
    B --> G[Decoders]

    C --> H[Counters]
    C --> I[Registers]
    C --> J[PRBS Generator]

    D --> K[Adder Architectures]
    D --> L[Multiplier Architectures]
    D --> M[ALU]

    classDef green fill:#C8E6C9,color:#222222,stroke:#81A784
    class A,B,C,D,E,F,G,H,I,J,K,L,M green
```

## RTL Design and Verification Workflow

```mermaid
flowchart TD
    A[Circuit Specifications] --> B[Digital Logic Design]
    B --> C[Verilog RTL Implementation]
    C --> D[Testbench Development]
    D --> E[Behavioural Simulation]
    E --> F[Waveform Analysis]
    F --> G[Functional Validation]

    classDef green fill:#C8E6C9,color:#222222,stroke:#81A784
    class A,B,C,D,E,F,G green
```

## Functional Verification Approach

The digital circuits can be evaluated through behavioural 
simulation using suitable Verilog testbenches.

The verification approach includes:

- Applying different input combinations.
- Observing expected circuit functionality.
- Evaluating arithmetic and logical outputs.
- Checking clock-dependent behaviour.
- Analyzing counter and register operations.
- Observing simulation waveforms.
- Identifying and debugging functional mismatches.

## Simulation Procedure

1. Open Xilinx Vivado.
2. Create a new RTL project.
3. Select the required Verilog source file from this repository.
4. Add the selected file as a design source.
5. Create or add a suitable Verilog testbench.
6. Run behavioural simulation.
7. Observe and analyze the output waveforms.

## Tools and Technologies

- Verilog HDL
- Xilinx Vivado
- Vivado Simulator (XSim)
- Digital Electronics
- RTL Design
- Computer Arithmetic
- Functional Simulation
- GitHub

## Technical Skills Demonstrated

### Digital Design

- Boolean logic implementation
- Combinational circuit design
- Sequential circuit design
- Multiplexer and decoder architectures
- Counter and register design

### Computer Arithmetic

- Carry Lookahead architecture
- Carry Save architecture
- Carry Select architecture
- Carry Skip architecture
- Array multiplication
- Dadda multiplication
- Vedic multiplication
- Wallace Tree multiplication
- Arithmetic Logic Unit design

### RTL and Verification

- Verilog HDL coding
- Digital circuit implementation
- Hierarchical design concepts
- Functional simulation
- Waveform analysis
- RTL debugging

## Relevance to Design Verification

This repository establishes a foundation for hardware 
Design Verification by developing an understanding of 
digital circuit functionality, RTL behaviour, arithmetic 
architectures and sequential logic.

These concepts are essential for testbench development, 
stimulus generation, expected-output validation and 
functional debugging.

## Future Enhancements

- Dedicated self-checking testbenches.
- Automated test vector generation.
- Corner-case verification.
- Python-based regression testing.
- Comparative timing, area and power analysis.
- SystemVerilog-based verification.
- Functional coverage and assertions.
- UVM-based verification environments.

## Related Projects

| Project | Repository |
|---|---|
| 5-Module CPU Architecture | [View Project](https://github.com/HINDUJAKR/5-Module_CPU_Architecture) |
| Dual Operand ALU | [View Project](https://github.com/HINDUJAKR/Dual_operand_ALU) |
| RTL FPGA Verification Framework | [View Project](https://github.com/HINDUJAKR/RTL_FPGA_Verification_Framework) |

## Project Context

**VLSI Summer Internship**

National Institute of Technology, Tiruchirappalli

May - June 2026

## Author

**Hinduja KR**

Electronics and Communication Engineering

[LinkedIn](https://www.linkedin.com/in/hinduja-kr/) |
[Portfolio](https://hindujakr.netlify.app/)
