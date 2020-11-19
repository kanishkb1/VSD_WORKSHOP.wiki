# Day-1 Content Notes
## Concept: Introduction to QFN-48 Package, chips, pads, core, die, and IPs (Video-1)
* Talking about chip design, not about embedded design
* Before this seminar, we are calling this a chip, but now we will call it a “PACKAGE”.
* Package: QFN-48.
* Full-form: Quad Flat No-Leads.
* Size: 7 mm *7 mm
* Chip is basically present at the center of the package and all connections are connected to it.
* PADS- something which helps to send a signal inside the chip.
* CORE- place where all the digital logics are placed.
* DIE-basically the entire area of the chip and manufactured on silicon-based paper.
* Foundry IP’s- mobile design, chip design is dependent on the Foundry IP’s. It is basically a big factory where chips got manufactured.
* IP- Intellectual Property.
* Macros- something which is pure digital logic.

## Concept: Let’s talk to computers**
## Pre-requisites and RISC-V, picorv-32 and picoSoC review**

* RISC-V: the open-source microprocessor instruction set
* Comes in different “flavors”
* RV32 has 32 instructions set.
* Various suffixes can be help for extensions- Basic  Integer Instruction Set (-I), Hardware multiplier and divider (-M) and Compressed Instruction 16-bit (-C)
* Picorv32- designed by Clifford Wolf (Vienna, Austria)
* Key Features of Picorv32- small size, high clock speed, Optional IRQ support, optional co-processor interface.
* Key technical features of PicoRV32 – barrel shifter, IRQ handler, compressed ISA standard, Hardware multiplier, Hardware divider.
* Raven SoC and Raven Full chip review
* PicoSoC key difference- External SRAM (not in SoC), Internal register file, I/O memory map internal to SoC.
* Additional Components added- IRQ Routing, GPIO configutration and routing.
* SoC- synthesizable logic part.
* Raven chip components added- External RAM (from foundry memory controller), Crystal oscillator, Independent SPI at 3.3 V, Voltage regulator.

## Concept: Get familiar with open-source EDA tools
## Introduction to IC design components and open-source EDA tools
* First step involved in Logic Synthesis.
* It is the synthesis of logic gates (netlist).
* Tool used for logic synthesis- Yosys Open Synthesis Suite.
* Floorplanning, Placement, CTS- Graywolf (another tool )
* Routing- Qrouter (tool)
* Static Timing Analysis- we have to perform at every cycle of chip design.
* Magic tool used for layout viewer. 
* Necessary EDA tools for IC design
* **Virtual Box** (only for windows user)
* **Ngspice**- general purpose circuit simulation program for non-linear and linear analyses.
* **Magic**- VLSI layout editor, extraction and DRC tool
* **Opentimer**-open-source high-performance tool.
*** eSim**- Complex circuit design, SPICE simulation, analysis and PCB design.
* **Qflow**- Toolchain(like Yosys, Gray-wolf) for complete RTL2GDS flow

