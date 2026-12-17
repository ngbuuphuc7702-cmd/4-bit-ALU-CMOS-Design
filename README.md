# 4-bit ALU CMOS Design

A hierarchical, MIPS-style 4-bit arithmetic logic unit (ALU) designed at the CMOS circuit level in Cadence Virtuoso. This repository contains the original OpenAccess design library, supporting logic cells, schematics, symbols, physical layouts, testbench schematics, and a captured transient simulation result.

## Design highlights

- Four reusable 1-bit ALU stages connected through a ripple-carry structure.
- Two-bit operation selection and separate operand inversion/negation controls.
- Four-bit result bus, Zero flag, and signed arithmetic Overflow flag.
- Hierarchical implementation using logic gates, a full adder, and a 2:1 multiplexer.
- Circuit-level transient simulation and physical layout in Cadence Virtuoso.

## 1. ALU architecture

The top-level cell, `ALU_4bit_MIPS`, instantiates four 1-bit ALU stages. The carry chain connects adjacent stages. A four-input NOR function detects a zero result, and XOR-based logic implements overflow detection and supports the set path visible in the schematic.

![4-bit ALU hierarchical schematic](images/alu_4bit_schematic.png)

### Interface

| Signal | Direction | Width | Description |
| --- | --- | ---: | --- |
| `A<3:0>` | Input | 4 | First operand |
| `B<3:0>` | Input | 4 | Second operand |
| `OP<1:0>` | Input | 2 | Operation selection |
| `Ainvert` | Input | 1 | Operand A inversion control |
| `Bnegate` | Input | 1 | Operand B negation control |
| `Y<3:0>` | Output | 4 | ALU result |
| `Overflow` | Output | 1 | Signed arithmetic overflow indicator |
| `Zero` | Output | 1 | Indicates an all-zero result |
| `VDD` | Supply | 1 | Positive power supply |
| `GND` | Supply | 1 | Ground |

![4-bit ALU symbol and interface](images/alu_4bit_symbol.png)

The symbol exposes the complete top-level interface for hierarchical integration and testbench development. The operation encoding and truth table are not asserted here without a separate functional verification report.

## 2. Simulation testbench

The `ALU_4bit_sim` schematic includes operand sources, pulse stimuli for the control inputs, a nominal 1 V supply, and the ALU instance. The testbench drives selected operation and inversion configurations while observing the result bus and status flags.

![4-bit ALU transient simulation testbench](images/alu_4bit_testbench.png)

## 3. Physical layout

The physical design is stored in the `layout` view of the top-level ALU cell. The layout screenshot shows the circuit implementation and interconnect routing. Layout views are also provided for the reusable building blocks.

![4-bit ALU physical layout](images/alu_4bit_layout.png)

## 4. Transient simulation results

The supplied waveform captures the ALU response to varying `Ainvert`, `Bnegate`, and `OP` signals. It displays all four result bits, the Overflow flag, and the Zero flag, over a time window of approximately 120 ns.

![Transient waveform with control inputs and ALU outputs](images/alu_4bit_waveform.png)

This waveform documents selected simulated behavior. It is not an exhaustive self-checking verification result or proof of sign-off.

## 5. Design library

| Cell | Role |
| --- | --- |
| `ALU_4bit_MIPS` | Top-level four-bit ALU |
| `ALU_1bit_MIPS` | Reusable one-bit ALU stage |
| `Full_Adder` | Arithmetic building block |
| `Mux_2to1` | Two-input multiplexer |
| `AND`, `OR`, `XOR` | Logic gate cells |
| `NAND`, `NOR`, `NOR4`, `Inverter` | Supporting logic |
| `ALU_1bit_sim`, `ALU_4bit_sim`, `ALU_sim` | Simulation testbench schematics |

## 6. Tools and opening the design

- Cadence Virtuoso with compatible OpenAccess support
- Cadence Spectre and Analog Design Environment (ADE)
- An authorized, compatible technology library and device models. The supplied one-bit testbench state references GPDK090 v4.6.

To inspect or reproduce the design in a compatible Cadence environment:

1. Download or clone this repository.
2. Register `design/Project_ALU_4bit` in your working Cadence library definition file (`cds.lib`), using the original library name `Project_ALU_4bit`.
3. Make the required technology library and device-model files available locally. Update model file paths in ADE for your own installation.
4. Open `ALU_4bit_MIPS` in Library Manager and inspect its schematic, symbol, and layout views.
5. Open `ALU_4bit_sim` for the four-bit testbench and configure a transient analysis. The one-bit testbench includes a saved Spectre state; the archive does not contain an equivalent saved state for the four-bit testbench.

The database contains original cell names and metadata. It is not a standalone HDL project or a portable simulator installation. Reopening and rerunning the design require compatible commercial tools and PDK access, and have not been independently tested as part of repository packaging.

## 7. Verification and current status

| Deliverable | Evidence / status |
| --- | --- |
| Schematic and symbol | Included as native files and screenshots |
| CMOS physical layout | Included as native files and screenshot |
| Transient simulation | Captured waveform included |
| Extracted view | `av_extracted` exists in the original library and is preserved |
| DRC and LVS | No sign-off reports supplied; pass status unconfirmed |
| Post-layout simulation | Not established by the supplied waveform or extracted view alone |
| Exhaustive verification / coverage | Not documented |

Future work: document the operation truth table, add a self-checking reference model and corner-case tests, include DRC/LVS reports, and compare schematic and extracted simulations for timing and power characterization.

## 8. Repository structure

```text
4-bit-ALU-CMOS-Design/
├── design/
│   └── Project_ALU_4bit/       # Native Cadence design library
│       ├── ALU_1bit_MIPS/
│       ├── ALU_4bit_MIPS/
│       ├── ALU_1bit_sim/
│       ├── ALU_4bit_sim/
│       ├── ALU_sim/
│       └── ...                # Reusable logic cells and library metadata
├── images/
│   ├── alu_4bit_schematic.png
│   ├── alu_4bit_symbol.png
│   ├── alu_4bit_testbench.png
│   ├── alu_4bit_layout.png
│   └── alu_4bit_waveform.png
├── docs/
│   └── packaging-notes.md
├── .gitignore
└── README.md
```

## 9. Repository notes

The original active design files and five screenshots are preserved byte-for-byte. Temporary scratch cells, stale lock files, and redundant OpenAccess backup files have been omitted from the Git-ready copy; see [packaging notes](docs/packaging-notes.md).

The original design archive should be retained separately as a backup. No software or PDK redistribution rights are implied. Original configuration files may contain environment-specific paths; review the design and technology-library sharing permissions before making the repository public. No open-source license has been selected.
