<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,14,18,20,24&height=280&section=header&text=Sai%20Koushik%20Donthu&fontSize=70&fontColor=fff&animation=fadeIn&fontAlignY=38&desc=ASIC%20%7C%20VLSI%20%7C%20Digital%20Design%20%7C%20Verification%20Engineer&descAlignY=55&descSize=22)

[![Email](https://img.shields.io/badge/Email-donthu.sai23%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:donthu.sai23@gmail.com)
[![Phone](https://img.shields.io/badge/Phone-%2B1%20(602)%20566--4088-25D366?style=for-the-badge&logo=phone&logoColor=white)](tel:+16025664088)
![Location](https://img.shields.io/badge/Location-United%20States-4285F4?style=for-the-badge&logo=google-maps&logoColor=white)

</div>

---

## 🎯 About Me

Master's student in Computer Science with a Bachelor's in Electronics and Communication Engineering specializing in **ASIC and VLSI**. Skilled in Verilog/System Verilog, Synopsys and Cadence design flows, and digital design methodologies from RTL to gate-level implementation. Experienced in RTL coding, synthesis, timing analysis, and debugging with strong problem-solving skills. Passionate about building reliable and high-performance integrated circuits for next-generation technologies.

<div align="center">

### 🏗️ Architecture Expertise

</div>

```mermaid
mindmap
  root((ASIC/VLSI<br/>Expertise))
    Design
      RTL Coding
      Verilog
      SystemVerilog
      Synthesis
      Timing Analysis
    Verification
      UVM
      DDR5 Verification
      Testbench Development
      Regression Debugging
    Physical Design
      Layout Generation
      DRC/LVS
      PEX
      GDSII
    Tools
      Synopsys VCS
      Verdi
      Magic VLSI
      Xschem
      ngspice
      KLayout
```

---

## 💼 Professional Journey

```mermaid
timeline
    title Career Timeline
    section 2019-2021
        Jul 2019 : Testing Engineer
                 : Sasmos HET Technologies
                 : Defense & Aerospace Projects
    section 2021-2022
        May 2021 : Catalog Associate
                 : Amazon
                 : Graphics SOC Integration
    section 2022-2023
        2022 : Design & Verification Engineer
             : Tech Mahindra Cerium
             : Client Intel
             : DDR5 Memory Controller
    section 2026-Present
        Apr 2026 : VLSI Design Intern
                 : Quantum GenInc
                 : CMOS IC Design Flow
                 : 130nm Technology
```

<div align="center">

### 🔬 Current Focus: CMOS Inverter Design (130nm Technology)

</div>

**Quantum GenInc** - VLSI Design Intern *(Apr 2026 – Present)*

Participating in an industry-oriented VLSI design internship focused on the complete CMOS IC design flow, progressing from schematic capture to GDSII generation using a 130nm Process Design Kit (PDK).

**Key Responsibilities:**
- Designing transistor-level CMOS inverter schematics using **Xschem** and validating functionality through **ngspice** DC and transient simulations
- Performing circuit characterization by analyzing Voltage Transfer Characteristics (VTC), propagation delay, rise/fall time, switching threshold, and fan-out effects
- Optimizing PMOS/NMOS transistor sizing to study driving strength, noise margins, and power-delay trade-offs
- Learning physical design methodologies including layout generation, Design Rule Check (DRC), Layout Versus Schematic (LVS), parasitic extraction (PEX), post-layout simulation, and GDSII generation
- Working in a Linux-based environment using open-source EDA tools including Xschem, ngspice, Magic VLSI, and KLayout while following industry-standard IC design and verification workflows

---

<div align="center">

## 🛠️ Technical Arsenal

</div>

### Hardware Description Languages

![Verilog](https://img.shields.io/badge/Verilog-Expert-00599C?style=for-the-badge&logo=v&logoColor=white)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-Expert-00599C?style=for-the-badge&logo=v&logoColor=white)
![Python](https://img.shields.io/badge/Python-Advanced-3776AB?style=for-the-badge&logo=python&logoColor=white)

### Design & Verification

<table align="center">
<tr>
<td align="center" width="50%">

**Design Flow**
- RTL Coding & Synthesis
- Timing Analysis & Optimization
- FPGA Prototyping
- Hardware Validation
- Circuit Characterization

</td>
<td align="center" width="50%">

**Verification**
- UVM Methodology
- Testbench Development
- DDR Memory Controller Verification
- Regression Analysis
- Waveform Debugging

</td>
</tr>
</table>

### Physical Design & Layout

- Layout Generation & Optimization
- Design Rule Check (DRC)
- Layout Versus Schematic (LVS)
- Parasitic Extraction (PEX)
- Post-layout Simulation
- GDSII Generation

### EDA Tools & Frameworks

<div align="center">

| **Category** | **Tools** |
|:---:|:---|
| **Simulation** | Synopsys VCS, Model Sim, ngspice |
| **Debug** | Verdi |
| **Layout** | Magic VLSI, KLayout, Xschem |
| **FPGA** | Xilinx FPGA |
| **Verification** | UVM Framework |

</div>

---

<div align="center">

## 🚀 Featured Projects

</div>

### 🔷 AXI4-Lite Crossbar Interconnect

**Parameterized AXI4-Lite crossbar with a layered UVM-style verification environment**

<div align="center">

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-89455-00599C?style=flat-square)
![Python](https://img.shields.io/badge/Python-44849-3776AB?style=flat-square)
![Stars](https://img.shields.io/github/stars/Saikoushik1423/axi4-uvm-interconnect?style=flat-square)

</div>

A configurable AXI4-Lite crossbar (default 2 masters × 3 slaves, re-elaborated as 3×4) built around a two-pass round-robin arbiter, base/mask address decode, and an internal DECERR responder for unmapped addresses. Because AXI4-Lite carries no transaction IDs, per-master order queues and per-slave owner queues enforce in-order responses; deadlock freedom follows from a global arrival-time ordering argument documented in the repo.

**Key Features:**
- 10/10 tests passing on both 2×3 and 3×4 elaborations
- 100% functional coverage — 42/42 bins (2×3), 52/52 bins (3×4)
- 2,040 scoreboard checks across the regression
- Injected routing bug caught by 7/10 tests: 420 routing, 179 response, 73 data errors

**Technologies:** `SystemVerilog` `UVM` `Cocotb` `Verilog` `AXI4-Lite` `Verification` `Coverage`

[View Project →](https://github.com/Saikoushik1423/axi4-uvm-interconnect)

---

### 🔷 UVM Register Abstraction Layer

**APB3 CSR block with full register abstraction layer**

<div align="center">

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-41497-00599C?style=flat-square)
![Python](https://img.shields.io/badge/Python-29621-3776AB?style=flat-square)
![Stars](https://img.shields.io/github/stars/Saikoushik1423/uvm-register-abstraction-layer?style=flat-square)

</div>

APB3-mapped CSR block covering RW/RO/W1C/RC/RAZ-WI with a full register abstraction layer: front-door and back-door access, reset checks on both, and a mirror that catches a back-door poke.

**Key Features:**
- 8 registers with comprehensive access policies
- Front-door and back-door verification
- Symbolic-value integrity proofs
- 369 field comparisons, 0 mismatches

**Technologies:** `SystemVerilog` `Python` `UVM` `Verification` `APB` `CSR` `RAL` `Cocotb`

[View Project →](https://github.com/Saikoushik1423/uvm-register-abstraction-layer)

---

### 🔷 DDR3 Controller Verification

**DDR3-style memory controller with assertion-based timing checking**

<div align="center">

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-42676-00599C?style=flat-square)
![Python](https://img.shields.io/badge/Python-32906-3776AB?style=flat-square)
![Stars](https://img.shields.io/github/stars/Saikoushik1423/ddr-controller-verification?style=flat-square)

</div>

DDR3-style memory controller (8 banks, bank-parallel scheduler, auto-refresh) with assertion-based timing checking: **0 violations** across 12 JEDEC parameters, each with a measured margin.

**Verification Results:**
- **12 JEDEC timing parameters** verified
- **261 read-data comparisons** against golden memory
- **427 writes** successfully applied
- **100% functional coverage** (83/83 bins)
- **0 timing violations** across all tests

**Technologies:** `SystemVerilog` `Cocotb` `DDR3` `DRAM` `SVA` `Assertions` `Verilator`

[View Project →](https://github.com/Saikoushik1423/ddr-controller-verification)

---

### 🔷 Asynchronous FIFO with CDC

**Gray-pointer async FIFO with metastability model**

<div align="center">

![Python](https://img.shields.io/badge/Python-24223-3776AB?style=flat-square)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-8730-00599C?style=flat-square)
![Stars](https://img.shields.io/github/stars/Saikoushik1423/async-fifo-cdc?style=flat-square)

</div>

Gray-pointer asynchronous FIFO with two-flop synchronizers, verified against unrelated clocks and a behavioral metastability model that the binary-pointer version fails.

**CDC Verification:**
- **513 sampled values**, all drawn from real source values
- **511 pointer transitions**, max bits changed = 1
- **609 words** verified across 11 scenarios
- **5 clock ratios** tested (0.13× to 7.67×)

**Technologies:** `Verilog` `Cocotb` `CDC` `Clock Domain Crossing` `Gray Code` `Metastability`

[View Project →](https://github.com/Saikoushik1423/async-fifo-cdc)

---

### 🔷 Formal Verification with SVA

**Formal proof of arbiter, FIFO, and AXI4-Lite slave**

<div align="center">

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-22138-00599C?style=flat-square)
![Python](https://img.shields.io/badge/Python-6187-3776AB?style=flat-square)
![Stars](https://img.shields.io/github/stars/Saikoushik1423/formal-verification-sva?style=flat-square)

</div>

Formal proof with SymbiYosys: **25 assertions proved unbounded**, **13/13 covers reached**, and a broken arbiter that passes every safety property.

**Formal Results:**
- **11/11 formal tasks** gave required results
- **25 assertions + 13 cover statements**
- All proofs **unbounded** (k-induction ×2, PDR/IC3 ×1)
- **100% non-vacuity** verification

**Technologies:** `SystemVerilog` `SVA` `Formal Verification` `SymbiYosys` `Yosys` `K-Induction`

[View Project →](https://github.com/Saikoushik1423/formal-verification-sva)

---

### 🔷 Reusable SPI Verification IP

**Configurable SPI VIP proven across 2 DUTs**

<div align="center">

![Python](https://img.shields.io/badge/Python-44116-3776AB?style=flat-square)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-23017-00599C?style=flat-square)
![Stars](https://img.shields.io/github/stars/Saikoushik1423/reusable-protocol-vip?style=flat-square)

</div>

A reusable SPI Verification IP with documented API - driver, monitor, protocol checker, scoreboard, coverage - proven reusable across two unrelated DUTs and seven configurations by source fingerprint.

**VIP Features:**
- **7 configurations** exercised
- **2 structurally unrelated DUTs**
- **100% coverage** (33/33 bins)
- **9 protocol rules** validated
- **SHA-256 fingerprint** proves zero modification

**Technologies:** `Python` `SystemVerilog` `Cocotb` `UVM` `SPI` `Protocol` `Verification IP`

[View Project →](https://github.com/Saikoushik1423/reusable-protocol-vip)

---

### 🔷 FPGA Memory Interface Prototype

**Block-RAM subsystem through open-source iCE40 flow**

<div align="center">

![Verilog](https://img.shields.io/badge/Verilog-882676-00599C?style=flat-square)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-24844-00599C?style=flat-square)
![Stars](https://img.shields.io/github/stars/Saikoushik1423/fpga-memory-interface-prototype?style=flat-square)

</div>

Block-RAM memory subsystem through the open-source iCE40 flow (Yosys, nextpnr, icetime, icepack) on two devices, with the same tests passing on RTL and on the mapped netlist.

**Implementation Results:**
- **Fmax 129.58 MHz** (HX8K) vs 12 MHz target (**10.8× margin**)
- **Fmax 45.74 MHz** (UP5K) (**3.8× margin**)
- **8 × SB_RAM40_4K** block RAMs inferred
- **486/7680 LC (6.3%)** utilization
- **7/7 tests PASS** on both RTL and gate-level netlist

**Technologies:** `Verilog` `FPGA` `Yosys` `nextpnr` `iCE40` `Synthesis` `Place-and-Route`

[View Project →](https://github.com/Saikoushik1423/fpga-memory-interface-prototype)

---

### 🔷 SRAM MBIST Controller

**32×8 SRAM with MBIST running MATS+ and March C-**

<div align="center">

![SystemVerilog](https://img.shields.io/badge/SystemVerilog-21617-00599C?style=flat-square)
![Python](https://img.shields.io/badge/Python-17931-3776AB?style=flat-square)
![Stars](https://img.shields.io/github/stars/Saikoushik1423/sram-mbist-controller?style=flat-square)

</div>

32×8 SRAM with an MBIST controller running MATS+ and March C- against six runtime-injected fault models - including a coupling fault that **MATS+ misses** and **March C- catches**.

**MBIST Results:**
- **6 fault models** injected at runtime
- **MATS+ 545 cycles**, March C- 1121 cycles
- **Ratio 2.06** matches 5N vs 10N complexity
- **Coupling fault**: MATS+ MISSED, March C- DETECTED
- **100% coverage** (15/15 bins)

**Technologies:** `SystemVerilog` `Cocotb` `MBIST` `DFT` `March Test` `Fault Injection`

[View Project →](https://github.com/Saikoushik1423/sram-mbist-controller)

---

### 🔷 Standard Cell Characterization

**INV/NAND2/NOR2/DFF characterized on sky130 into Liberty timing models**

<div align="center">

![Python](https://img.shields.io/badge/Python-32051-3776AB?style=flat-square)
![Makefile](https://img.shields.io/badge/Makefile-833-427819?style=flat-square)
![Stars](https://img.shields.io/github/stars/Saikoushik1423/standard-cell-characterization?style=flat-square)

</div>

Characterization of a small cell library — INV, NAND2, NOR2 and a positive-edge DFF — into a **Liberty (.lib) file per PVT corner** that a synthesis or STA tool can read directly. Delay and transition are swept across four input slews and four output loads at three corners, varying process *and* voltage *and* temperature together.

**Key Features:**
- 288 measured SPICE points, 21/21 validation checks passing
- 3 `.lib` files, 24 NLDM tables each, all 4×4 and brace-balanced
- DFF setup 12.5 / 15.0 / 25.0 ps and hold −12.5 / −10.0 / 0.0 ps across ff/tt/ss
- Inverter noise margins positive at all corners; butterfly SNM 0.593 – 0.753 V

**Technologies:** `Python` `ngspice` `sky130` `Liberty` `NLDM` `STA` `Characterization`

[View Project →](https://github.com/Saikoushik1423/standard-cell-characterization)

---

### 🔷 CMOS Inverter — sky130 Full Custom Flow

**Schematic → simulation → layout → DRC → LVS on the SkyWater 130 nm PDK**

<div align="center">

![Python](https://img.shields.io/badge/Python-24333-3776AB?style=flat-square)
![Shell](https://img.shields.io/badge/Shell-3837-89E051?style=flat-square)
![Stars](https://img.shields.io/github/stars/Saikoushik1423/cmos-inverter-sky130-flow?style=flat-square)

</div>

A complete full-custom flow for a CMOS inverter on sky130A, taken from schematic through SPICE characterization to a GDS layout signed off against the PDK's **own** `sky130A_mr.drc` and `sky130.lvs` rule decks — not a hand-written subset — so "DRC clean" and "LVS match" mean what they mean in industry.

**Key Features:**
- DRC: **0 violations** against the official sky130A deck
- LVS: **"Congratulations! Netlists match."** — 2/2 devices, 4/4 nets, 4/4 pins
- 5 PVT corners, switching threshold VM 0.699 – 1.028 V, noise margins positive throughout
- Negative controls prove the checks work: DRC flags an illegal layout, LVS flags a shorted output

**Technologies:** `sky130` `ngspice` `KLayout` `DRC` `LVS` `Python` `Physical Design`

[View Project →](https://github.com/Saikoushik1423/cmos-inverter-sky130-flow)

---
