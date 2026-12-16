# OpenLane-Based Physical Design Using SKY130



This project documents the RTL-to-GDSII physical design implementation of the PicoRV32A RISC-V processor using the OpenLane physical design flow and the SKY130A Process Design Kit (PDK).

The project explores the transformation of a digital RTL design into a physical integrated circuit layout using open-source EDA tools.

The implementation covers synthesis, floorplanning, placement, clock tree synthesis, routing, timing analysis, physical verification, and final GDSII generation.

## 2. Objectives

- Understand the complete RTL-to-GDSII physical design flow.
- Perform RTL synthesis using the OpenLane flow.
- Understand floorplanning, placement and clock distribution.
- Perform routing and parasitic extraction.
- Analyze timing characteristics using OpenSTA.
- Perform physical verification using Magic and other supported tools.
- Generate and inspect the final GDSII layout.

## 3. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| OpenLane v0.21 | RTL-to-GDSII flow |
| SKY130A PDK | 130 nm process technology |
| sky130_fd_sc_hd | High-density standard-cell library |
| Yosys | Logic synthesis |
| OpenROAD | Physical design implementation |
| OpenSTA | Static timing analysis |
| Magic VLSI | Layout inspection and DRC |
| KLayout | Layout visualization |
| Ngspice | SPICE simulation |
| Netgen | LVS verification |

## 4. RTL-to-GDSII Flow

The implementation follows these stages:

RTL Design
↓
Synthesis
↓
Floorplanning
↓
Placement
↓
Clock Tree Synthesis (CTS)
↓
Routing
↓
SPEF Extraction
↓
Static Timing Analysis
↓
Physical Verification
↓
Final GDSII Generation

## 5. Project Documentation

The following folders contain the documentation and screenshots for individual implementation stages.

| Stage | Documentation |
|---|---|
| CMOS Fabrication | [CMOS Fabrication Process](<CMOS fabrication process/>) |
| Synthesis | [Synthesis](Synthesis/) |
| Floorplanning | [Floorplanning](Floorplanning/) |
| Placement | [Placement](Placement/) |
| Pre-CTS | [Pre-CTS](Pre_CTS/) |
| Clock Tree Synthesis | [CTS](<clock tree synthesis/>) |
| Post-CTS | [Post-CTS](<clock tree synthesis and psot cts/>) |
| SPEF Extraction | [SPEF Extraction](<SPEF extraction/>) |
| Routing | [Routing](routing/) |
| Physical Verification | [Physical Verification](pv/) |
| Magic DRC | [Magic DRC](DRC_magic/) |
| Final Results | [Final](final/) |
| Conclusion | [Conclusion](conclusion/) |

## 6. Timing Analysis

Timing analysis was performed to understand the timing behavior of the design.

The timing evaluation includes:

- Setup timing analysis.
- Hold timing analysis.
- Worst Negative Slack (WNS).
- Total Negative Slack (TNS).
- Input and output transition times.
- High-to-low propagation delay (tPHL).
- Low-to-high propagation delay (tPLH).

Detailed calculations and timing reports are documented separately.

## 7. Physical Verification

Physical verification includes checking the generated layout for design-rule violations and electrical connectivity issues.

The verification work includes:

- Design Rule Check (DRC) using Magic.
- Layout Versus Schematic (LVS) using Netgen.
- Antenna-rule verification.

Final verification results are documented in the physical verification section.

## 8. Final GDSII Generation

The final physical layout was generated using the OpenLane flow and inspected using Magic VLSI.

- Design: PicoRV32A
- Technology: SKY130A
- Output format: GDSII
- Layout file: picorv32a.gds

## 9. Results and Observations

The project demonstrates the implementation of the PicoRV32A processor through the major stages of the RTL-to-GDSII physical design flow.

Detailed area, timing, routing and verification results are maintained in the corresponding project documentation.

## 10. Key Learnings

- Understanding the complete RTL-to-GDSII flow.
- Working with the SKY130A technology and standard-cell library.
- Understanding floorplanning and placement.
- Learning clock tree synthesis and routing.
- Performing timing analysis using OpenSTA.
- Inspecting physical layouts using Magic and KLayout.
- Understanding DRC, LVS and parasitic extraction.

## 11. References

- OpenLane: https://github.com/The-OpenROAD-Project/OpenLane
- SKY130 PDK: https://github.com/google/skywater-pdk
- Magic VLSI: http://opencircuitdesign.com/magic/
- OpenROAD: https://github.com/The-OpenROAD-Project/OpenROAD
