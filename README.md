# Single-Cycle MIPS Processor: Gate-Level Design in TkGate

![Course](https://img.shields.io/badge/Course-Computer%20Structure-blue)
![Tool](https://img.shields.io/badge/Tool-TkGate%201.8.7-orange)
![ISA](https://img.shields.io/badge/ISA-MIPS32%20subset-green)
![University](https://img.shields.io/badge/URV-2023%2F24-lightgrey)

A complete **single-cycle MIPS32 processor** (CPI = 1), built from logic gates, multiplexers, registers and memories in the **TkGate** digital circuit simulator. Both units are designed from scratch on top of a partial lab template:
- the **datapath** (processing unit);
- the hardwired **control unit**.

The processor was then extended with **two custom instructions** that are not in the MIPS ISA.

> **Course:** *Estructura de Computadors* (Computer Structure), Universitat Rovira i Virgili (URV), Tarragona. Academic year 2023/24.
>
> **Authors:** Rafael Pino Rodríguez and Arnau Faura Ciré (pair project).

---

## Table of contents
1. [Architecture](#architecture)
2. [Instruction set](#instruction-set)
3. [Custom instructions](#custom-instructions)
4. [Development process](#development-process)
5. [Verification](#verification)
6. [Repository structure](#repository-structure)
7. [How to open and simulate](#how-to-open-and-simulate)
8. [Lessons learned and next steps](#lessons-learned-and-next-steps)

---

## Architecture

The design follows the classic Hennessy and Patterson single-cycle organisation.

```
            ┌───────┐   ┌──────────────┐   ┌───────┐   ┌───────┐
  PC ──────►│ FETCH ├──►│     READ     ├──►│  EXE  ├──►│  MEM  ├──► Write-back
  ▲         │ (ROM) │   │ RegFile 32x32│   │  ALU  │   │ (RAM) │        │
  │         └───────┘   │ SignExtend   │   └───────┘   └───────┘        │
  │                     └──────────────┘                                │
  └──── PC+4 / branch target (beq) / jump target (j) ◄──────────────────┘
                         ▲
              ┌──────────┴──────────┐
              │ Control Unit (UC) + │
              │     ALU Control     │
              └─────────────────────┘
```

| Module | Description |
|---|---|
| `FETCH` | Program counter register, instruction ROM, and PC + 4 adder. |
| `READ` | 32×32-bit register file and a 16→32-bit **sign extender**, which replicates bit 15 for two's complement. |
| `EXE` / `ALU` | 32-bit ALU with `add`, `sub`, `and`, `or` and `slt`. The operation is selected through an 8-input multiplexer. |
| `ALUControl` | Combinational logic that turns `ALUOp` and `funct` into the ALU operation code. |
| `MEM` | Data RAM with a **bidirectional data port**. A tri-state buffer, enabled by `MemWrite · clk`, avoids bus contention. `WE` and `OE` are derived from `MemWrite` and `MemRead`. |
| Branch and jump logic | Branch target adder for `beq`, the branch multiplexer (controlled by `Branch` and the ALU zero flag), and the jump multiplexer. For `j`, the target concatenates the upper 6 bits of `PCNext` with the 26-bit immediate. |
| `UC` (control unit) | Hardwired decoder. Each opcode (R-type, `lw`, `sw`, `beq`, `j`) is detected by a 6-input AND gate, and OR gates combine them into the control signals `RegDst`, `ALUSrc`, `MemtoReg`, `RegWrite`, `MemRead`, `MemWrite`, `Branch`, `Jump` and `ALUOp[1:0]`. |

## Instruction set

| Type | Instructions |
|---|---|
| R-type | `add`, `sub`, `and`, `or`, `slt` |
| Memory | `lw`, `sw` |
| Control flow | `beq`, `j` |

## Custom instructions

### `xor $a, $b, $c`: three-register XOR (R-format)
- Implements `$a = $b XOR $c`.
- Adds a dedicated XOR unit alongside the ALU, an output multiplexer and a new control signal, **`XORCntr`**.
- Control signals: `RegDst=1, ALUSrc=0, RegWrite=1, MemtoReg=0, MemRead=0, MemWrite=0, Branch=0, XORCntr=1`.

### `zaddm $a, label($b)`: conditional add from memory
- Semantics: `if ($a != 0) $a = $a + Mem[$b + label]`.
- Hardware added:
  - an extra adder (`$a + ReadData`);
  - a multiplexer in front of the register file's *write data* input;
  - a new **`Adiferent0`** module that checks `$a ≠ 0`;
  - a multiplexer that replaces `RegWrite` with the result of `Adiferent0` when the new **`ZADDM`** control signal is active.

## Development process

The processor was built and tested incrementally, one TkGate file per milestone:

| Step | File | Milestone |
|---|---|---|
| F1_1 | `circuits/phase1/TAREAF1_1.v` | Fetch stage (PC, ROM, PC + 4) |
| F1_2 | `circuits/phase1/TAREAF1_2.v` | Register file read and sign extension |
| F1_3 | `circuits/phase1/TAREAF1_3.v` | ALU / execute stage |
| F1_4 | `circuits/phase1/TAREAF1_4.v` | Branch (`beq`) and jump (`j`) logic |
| F1_5 | `circuits/phase1/TAREAF1_5.v` | Data memory (`lw` / `sw`) |
| F1_6 | `circuits/phase1/TAREAF1_6.v` | Full datapath integration |
| F1_7 | `circuits/phase1/TAREAF1_7.v` | Control unit and ALU control |
| F1_8 | `circuits/phase1/TAREAF1_8.v` | Complete processor with LED panels and scope probes for cycle-by-cycle debugging |
| F2_1 | `circuits/phase2/TAREAF2_1.v` | Extension: `xor` |
| F2_2 | `circuits/phase2/TAREAF2_2.v` | Extension: `zaddm` |

## Verification
- Every milestone was simulated **cycle by cycle**, using TkGate's LED displays and logic-analyser probes.
- `programs/mult.mem`: the reference multiplication program provided by the course.
- `programs/multPROPI.asm` / `.mem`: **our own** multiplication program, written to also exercise `or`, `sub` and `j`.
- `programs/provaXOR.mem` and `programs/provaZADDM.mem`: test programs for the two custom instructions.

**Bug found during verification.** The assembler we used encoded `j` incorrectly:
- the upper bits came out as `0x081…` instead of `0x080…` (the `j` opcode is `000010`);
- the jump target address was also wrong.

We traced the problem in the simulator and hand-encoded the instruction in hexadecimal.

## Repository structure
```
.
├── circuits/
│   ├── phase1/     # Incremental build of the base processor (F1_1 … F1_8)
│   └── phase2/     # Processor with the custom xor / zaddm instructions
├── programs/       # Test programs (.asm source and .mem memory images)
└── docs/
    └── report_es.pdf   # Full design report (Spanish)
```

> **About the `.v` files:** they are **TkGate schematic files**. TkGate saves schematics in a structural Verilog-based netlist with layout annotations. The design was drawn graphically at gate and component level. It is not behavioural RTL written by hand.

## How to open and simulate
1. Install **TkGate 1.8.7**.
2. Open any file from `circuits/`, for example `circuits/phase1/TAREAF1_8.v`.
3. Load a program from `programs/` into the instruction and data memories.
4. Start the simulation and step through it clock by clock, watching the LED panels and probes.

## Lessons learned and next steps
- Working at gate level shows exactly how the datapath and the control signals interact. Every instruction is a particular pattern of multiplexer selects and enables.
- Extending an ISA means touching the datapath, the control unit and the encoding at the same time.
- **Next step:** re-implement this processor in hand-written **SystemVerilog RTL**, and then evolve it into a **5-stage pipelined** core with forwarding and hazard detection.
